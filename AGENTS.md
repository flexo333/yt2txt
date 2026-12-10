# AGENTS.md

Guidance for AI coding agents working in this repository. `CLAUDE.md` is a symlink to
this file.

**This file states the rules. `docs/DECISIONS.md` says why** — dated entries, one per
non-obvious choice. When a rule here cites a decision, read that entry before arguing
with the rule. Don't copy rationale back into this file; it is loaded into every
session's context and has to stay small.

## What this is

`yt2txt` (yt2txt.willbright.link) — a Vite + React SPA that summarises YouTube videos by
calling a single AWS Lambda backed by Google Gemini. Summaries are persisted in DynamoDB
and listed as history. Tests are Node's built-in runner over a handful of pure-module
smoke tests (`make test`); there is no linter configured.

## Commands

Everything runs via `docker compose` services invoked through the `Makefile` — you don't
need Node or Python locally. `.env` is auto-loaded by `make` and forwarded into the Docker
services.

- `make install` — install frontend npm deps (via the `node` service)
- `make icons` — regenerate `public/icons/*.png` from `scripts/generate-icons.mjs` (only needed if `public/yt2txt.svg` changes)
- `make dev` — Vite dev server on `http://localhost:5173` (needs `VITE_LAMBDA_URL` in `.env` to hit a real Lambda). See the port gotcha below — it does not publish 5173.
- `make build` — Vite production build into `dist/`
- `make test` — `node --test` over the pure-module smoke tests (14 files, 94 tests). Pass **no path arguments**: bare `node --test` walks the tree, matches `*.test.mjs` and skips `node_modules`; naming directories makes the runner try to import them as test modules and fail. The tested modules are deliberately dependency-free (no `handler.js`, no AWS SDK) so they run outside Lambda — keep them that way. Both deploy workflows run `node --test` before deploying.
- `make build-lambda` — install `backend/summarise/node_modules/` under `linux/amd64` so the deps work inside Lambda. `infra-preview` and `infra-up` already depend on this target, so you rarely run it by hand; do run it before packaging the archive any other way.
- `make infra-preview` / `make infra-up` / `make infra-destroy` / `make infra-outputs`
- `make infra-refresh` — resyncs Pulumi state from AWS; use when `api_url` drifts (see below)
- `make logs` — tail the web Lambda (`SINCE=30m`, `FILTER=''`); `make logs-errors` (error lines only, `SINCE=1h`), `make logs-follow` (live stream). All three take `LAMBDA=worker_function_name` for the worker.
- `make deploy` — rebuilds with live `VITE_LAMBDA_URL` **and `VITE_YT2TXT_KEY`** from Pulumi outputs, syncs `dist/` to S3, invalidates CloudFront

There is no `make lint` — don't invent one.

## Auth: every HTTP request carries `x-yt2txt-key`

`handleHttpRequest` rejects any request whose `x-yt2txt-key` header doesn't match the
Lambda's `SHARED_SECRET` env var with a **401** (`handler.js`), whenever that var is
non-empty — which it is in deployed stacks. The wiring:

- Pulumi secret config `yt2txtSharedSecret` → the web function's `SHARED_SECRET` env var,
  re-exported as the stack output `yt2txt_shared_secret`; the header is listed in the
  Function URL's `allow_headers`. Both the config read and the export are optional — unset
  the config and the gate is off everywhere, consistently.
- `make deploy` reads it from `pulumi stack output --show-secrets yt2txt_shared_secret`
  into `VITE_YT2TXT_KEY` at build time; `src/api.js` attaches it to every call.

Consequences: a bare `curl` to the Function URL or `/api/` returns 401 and looks like
broken infra — pass `-H 'x-yt2txt-key: <secret>'`. A `fetch` added outside `src/api.js`
silently 401s, which is half the reason for the "every fetch lives in `src/api.js`" rule.
A plain `make build` without the stack output produces a bundle that cannot talk to the
API. The secret ships inside the client bundle, so it is a bot/scraper gate, not real
authorisation — never print its value (see `docs/superpowers/specs/2026-07-20-function-url-invoke-permission-design.md`).

`POST` bodies over 4096 bytes get a **413** before any parsing.

## Architecture — the map

**Full detail: `docs/ARCHITECTURE.md`.** Read it when you need to find where something
lives or how a layer fits together. What you need resident is the shape plus the rules in
the next section.

Three layers, each with one source of truth:

- **Frontend (`src/`, `index.html`)** — `App.jsx` is the router (no router library:
  `src/useLocation.js` over the History API) and owns cross-route state; routes are
  `src/pages/*.jsx`, shared pieces `src/components/`. **Every fetch lives in `src/api.js`** —
  add new backend calls there, not in components. Traffic splits by verb: GETs to the
  same-origin `/api/` (CloudFront → Function URL; `vite dev` proxies it), POSTs direct to
  `VITE_LAMBDA_URL`, because CloudFront caps an origin response at 30 s and a summarise runs
  for minutes.
- **PWA (`public/manifest.json`, `public/sw.js`, `src/share.js`)** — installable app plus an
  Android share target: `share_target` GETs `/share?url=&text=&title=`, which auto-summarises
  the first YouTube link it finds. `sw.js` is hand-written (no `vite-plugin-pwa`) and never
  touches `/api/*`, cross-origin requests or non-GETs; bump its `VERSION` to invalidate every
  client's cache. Registered in production only. Share Target is Android/ChromeOS/Windows
  only — the desktop path is the bookmarklet on Home.
- **Backend (`backend/summarise/`)** — one code bundle, two Lambdas: `web.js` behind the
  Function URL (300 s, read-mostly IAM, may invoke only the worker) and `worker.js` for the
  three internal job types `__personJob` / `__backfill` / `__resumeJobs` (900 s, full table
  access, self-invoke). `handler.js` is the shared HTTP core, dispatched by method:
  `POST` summarises (or `{ action: "research", person }` queues a person job), `GET` lists the
  last 50, `GET ?video=<id>` fetches one, and `?models=1` / `?people=1` / `?person=NAME` serve
  the dropdown and the People pages. `summarise-core.js`'s `generateSummaryItem()` is the one
  pipeline both the web path and person jobs use — one summary per video, never paid for
  twice. Gemini replies with structured output (`summary-schema.js`), and
  `youtube-url.js` is the repo's only URL canonicaliser.
- **Infra (`infra/pulumi/__main__.py`, Python Pulumi)** — S3 + CloudFront + ACM + Route53 via
  `pulumi_static_site` (pinned `v0.3.0`), with a `/api/*` behavior pointed at the Function
  URL; DynamoDB `yt2txt-summaries` (hash `url`) + the `byCreatedAt` GSI; the two Lambdas over
  one archive; the EventBridge resumer rule; and a `StackReference` to
  `flexo333/flexo333-ingress/prod` for the Route53 zone and OIDC roles. Outputs (`bucket`,
  `distribution_id`, `api_url`, `lambda_function_name`, `worker_function_name`,
  `dynamodb_table`, `yt2txt_shared_secret`) feed the Makefile and GitHub Actions;
  `lambda_function_name` is the web function, so `make logs` needs
  `LAMBDA=worker_function_name` for the worker.

## Things that will bite you

- **Function URL auth caching**: `aws.lambda_.Permission` with `function_url_auth_type="NONE"`
  **must exist before** the `FunctionUrl` is created, or AWS caches a "no public access"
  authz state that survives later policy edits. The `depends_on` in `__main__.py` enforces
  this — don't remove it.
- **`api_url` drift**: if the Function URL is ever recreated out-of-band, Pulumi's `api_url`
  output goes stale and the deployed site points at a dead URL. `make infra-refresh` resyncs.
- **Lambda arch**: `backend/summarise/node_modules/` must be built on `linux/amd64` (the
  `node-lambda` compose service pins the platform). Never `npm install` there from host macOS.
  The AWS SDK is a declared, exactly-pinned dependency there, not the copy the `nodejs24.x`
  runtime bundles — add any new `@aws-sdk/*` client to `package.json` too, or it will
  silently resolve to the runtime's version.
- **CORS**: `allow_origins` on the Function URL is hardcoded to
  `https://yt2txt.willbright.link` and `http://localhost:5173`. Any other origin (preview
  deploys, alternate dev ports) must be added in `__main__.py` and re-applied. It looks
  redundant now GETs are same-origin via `/api/*`, but it must stay: POSTs still go direct
  to the Function URL, because CloudFront caps an origin response at 30 s and a summarise
  runs for minutes.
- **`GEMINI_API_KEY` and `YOUTUBE_API_KEY`** are baked into the Lambda's environment by
  Pulumi at deploy time, read from `os.environ` — both must be present in the shell running
  `make infra-up` (via `.env` → `docker-compose.yml` → the `pulumi` service) and as GitHub
  Actions secrets for CI. `YOUTUBE_API_KEY` is what the People flow needs.
- **Structured output is the contract, not a prompt convention**: every summarise call
  requests `{ title, markdown, speakers[] }` via `responseSchema`. A payload
  `parseSummaryResponse()` can't parse reads as an empty response — retryable, so the model
  chain advances instead of persisting junk. Every layer is best-effort: an empty `speakers`
  list is a valid outcome, not an error. (Why, and what it replaced: DECISIONS 2026-07-31.)
- **`listSummaries()` whitelists fields**: `listRow()` destructures the DynamoDB item, so a
  new attribute is silently dropped from `GET /` until it is added there *and* to
  `summaryPayload()`, which backs the `POST` response paths (fresh, cache hit, the
  ConditionalCheckFailed race loser) and `?video=`.
- **One video, one row — and one canonicaliser**: the table key is `url` and DynamoDB cannot
  change a key schema, so the canonical `https://www.youtube.com/watch?v=<id>` URL *is* the
  key (it bijects with the video id). The `POST` handler rewrites the incoming url before
  the dedupe `GetItem`, the item build and the race-loser re-read. The canonicaliser and id
  extractor exist exactly once, in **`backend/summarise/youtube-url.js`** — **never add a
  second regex that digs an id out of a URL or spells a `watch?v=` link.** That directory is
  the whole Lambda bundle (`_lambda_archive` zips `backend/summarise/` and nothing else), so
  the Lambda cannot import from `src/`, but `src/share.js` and `src/paths.js` import *up*
  into it (Vite resolves it fine, dev server included). The module is dependency-free so it
  runs in the browser bundle, in Lambda, and under bare `node`. (DECISIONS 2026-07-29.)
- **Reads have no `Scan` fallback**: `findByVideoId()` is a bare `GetItem` on the canonical
  URL and history is Query-only on `byCreatedAt`, so every row must sit at its canonical key
  and carry `gsi1pk`/`createdAt`. The POST path guarantees this for new rows; `backfill.js`
  repairs old ones.
- **Allowed-model list is dynamic**: `models.js` (not `handler.js`) derives it from
  `ai.models.list()`, cached 24 h, and the policy lives in the dependency-free
  `models-pure.js` (`isWantedModel`, `filterModels`, `FALLBACK_MODELS`) so it can be
  smoke-tested. `models.js` re-exports all three. The same list backs both `?models=1` and
  `isAllowedModel()`, so the dropdown and the request allow-list cannot drift. **To change
  which models appear, edit `isWantedModel()`** — not a hand-kept list. It is Gemini
  Flash-family only, and the exclusion list (`tts`, `image`, `audio`, `live`, `omni`) matters
  as much as the match: a Flash release ships TTS, image, native-audio and Live variants
  whose ids all contain `flash` but cannot return a text summary, and Gemini **Omni**
  releases are multi-modal generative models that match gemini+flash too. Gemma was dropped
  2026-07-31. The Gemini 4 releases are named for elements (Neon, Hydrogen, Carbon, Argon)
  with no tier word, so none of them matches — see `docs/BACKLOG.md` if that should change.
  `FALLBACK_MODELS` (backend) and `FALLBACK_MODEL_OPTIONS` (`App.jsx`) must stay in step,
  lead with the `-latest` aliases so they cannot go stale, and are only used when the live
  fetch fails. (DECISIONS 2026-11-25.)
- **No API endpoint may ever return 403 or 404**: `/api/*` responses pass through a
  CloudFront distribution whose `spa_mode` remaps 403 and 404 to `/index.html` with a 200 —
  distribution-wide, not scopeable per behavior — so a real 404 reaches the browser as the
  HTML shell. Use 200 + `{ found: false }`, as `?video=` and `?person=` do (`src/api.js`
  turns it back into `null`). 400 and 401 are not remapped. Also: CloudFront does **not**
  strip the `/api` prefix, so the Lambda receives `/api/...`; that is fine because
  `handleHttpRequest` dispatches on method + query string and never reads the path
  (`vite.config.js` likewise proxies `/api` without a rewrite, so dev and prod match).
- **The `/api/*` behavior has to be live *before* a bundle that uses it**: `deploy-site.yml`
  and `deploy-infra.yml` both fire on a push to `main` with no dependency between them, and
  the S3 sync finishes in a couple of minutes while a CloudFront distribution update takes
  far longer. If the new bundle lands first, every GET to `/api/` falls through to the
  *default* behavior → S3 404 → remapped to `/index.html` with a 200 → `res.json()` throws,
  and the main page reads "No summaries yet" until the distribution catches up. The safe
  order for a transition like this: apply the infra first (`make infra-up`), confirm
  `curl -H 'x-yt2txt-key: <key>' https://yt2txt.willbright.link/api/?models=1` returns JSON,
  and only then merge the frontend change.
- **People research uses the synchronous Gemini API, not the Batch API**: the Batch API is
  paid-tier only and the project key is free tier — `ai.batches.create()` fails
  `400 FAILED_PRECONDITION`, so `people.js` deliberately calls `ai.models.generateContent`
  per video. Don't "optimise" it back without first enabling billing. (DECISIONS 2026-05-21.)
- **Video token spend is deliberately throttled**: every `generateContent` call carrying a
  video passes `config: { mediaResolution: "MEDIA_RESOLUTION_LOW" }` (258 → 66 tokens per
  frame) and a `videoMetadata: { fps }` from `fpsForDuration()` in `constants.js` (≤5 min →
  1.0, ≤15 → 0.5, ≤45 → 0.2, else 0.1). Gemini's defaults are 1 fps at full resolution ≈ 300
  tokens/sec, so a 25-min video alone exceeds the 250k free-tier TPM limit.
  `lookupVideoMeta()` in `summarise-core.js` does the duration/metadata lookup for both the
  web path and person jobs, best-effort (any failure, including no `YOUTUBE_API_KEY`, falls
  back to `DEFAULT_FPS`). Don't add either setting to `callMeta` — it's text-only. If
  timestamp links start drifting, **raise** the fps ladder a step rather than dropping it;
  audio is sampled at 1-second granularity regardless of fps. (DECISIONS 2026-07-29.)
- **A stuck person job self-heals**: the `yt2txt-summarise-poll-rule` tick resumes any job
  idle past the 10-min stall threshold. The `researchPerson` busy-guard blocks new runs while
  a person is `queued | running | finalising`; pass `force: true` to override.
- **The manifest is `manifest.json`, not `manifest.webmanifest`**: `make deploy` uses
  `aws s3 sync`, which picks Content-Type from the extension, and `.webmanifest` is not in
  the AWS CLI's mime map. Don't rename it without adding an explicit `--content-type` step.
- **`sw.js` must stay at the site root**: its scope is `/`, which a service worker can only
  claim from the root path. Vite copies `public/` verbatim, so it lands correctly — don't
  move it into `src/` or an assets folder.
- **Client-side routing depends on `spa_mode`**: the routes are `/`, `/history`,
  `/people`, `/share` and `/summary/<videoId>`. Refreshing a non-root path works only
  because `StaticSite(spa_mode=True)` maps CloudFront 403/404 → `index.html`, **and** Vite
  emits absolute asset paths. `/share` additionally relies on that mapping preserving the
  query string. **Never set `base: './'` in the Vite config** — assets would resolve relative
  to the route and break every non-root URL.
- **`handler.js` and `people.js` need `node_modules` to import**: they statically `import`
  `@aws-sdk/*` and `@google/genai`, so bare `node` can only `node --check` them until
  `npm ci` has run in `backend/summarise/`. After that, `web.js` and `worker.js` import
  cleanly (set `DYNAMODB_TABLE` to any value), but calling a handler still reaches real AWS
  and Gemini, so verify full handler behaviour at deploy time. Pure logic belongs in the
  dependency-free `*-pure.js` modules, which `node --test` covers without any install.
- **`make dev` does not publish port 5173**: it runs
  `docker compose run --rm --service-ports node npm run dev -- --host`, but the `node`
  service declares no `ports:` mapping, so `--service-ports` publishes nothing and Vite is
  reachable only on the container's internal network IP — `http://localhost:5173` from the
  host gets connection-refused. To reach it from a host browser, publish explicitly:
  `docker compose run --rm -p 5173:5173 node npm run dev -- --host`.
- **Run `make infra-*` and `make deploy` from `/srv/dev/yt2txt`, not a git worktree**: they
  read `.env` from the current directory for `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`, `PULUMI_ACCESS_TOKEN`,
  `GEMINI_API_KEY` and `YOUTUBE_API_KEY` (the Makefile does `include .env`). `.env` is
  gitignored, so a worktree under `.claude/worktrees/` fails auth, e.g.
  `error: PULUMI_ACCESS_TOKEN must be set for login during non-interactive CLI sessions`.
  Implement and commit in a worktree if you like, but run every infra and deploy target from
  the main repo dir. (`docker compose` itself uses relative mounts, so only the missing
  `.env` breaks worktree deploys.)
- **The CI IAM role scopes permissions by resource-name prefix**: the OIDC roles yt2txt CI
  assumes (`static-site-infra-*`, `deploy_role_arn`) are defined in the ingress stack at
  `/srv/dev/my-blog/infra/pulumi-ingress/__main__.py` (stack `flexo333/flexo333-ingress/prod`,
  applied with `make ingress-up` there). Its policy allows actions only on resources whose
  names start with `yt2txt-` or `flexo333-`, e.g. `events:*` only on rules named that way,
  with one-off `summarise-*` patches for IAM roles and functions. Any new AWS resource whose
  physical name does not match risks AccessDenied in CI applies, and auto-named resources
  inherit the Pulumi resource name — so either name them `yt2txt-...` or set an explicit
  `name=`. This bit the EventBridge resumer rule in July 2026: PR #9's apply failed on
  `events:PutTargets`, fixed by renaming the rule in PR #10.

## CI

- `.github/workflows/deploy-site.yml` — on `main` push touching frontend/backend/infra
  paths: rebuilds with live `VITE_LAMBDA_URL` from `pulumi stack output api_url`, syncs S3,
  invalidates CloudFront. Uses OIDC to assume `deploy_role_arn` from the ingress stack.
- `.github/workflows/deploy-infra.yml` — previews on PR, applies on `main` push. Assumes
  `infra_role_arn`. Needs `GEMINI_API_KEY` and `YOUTUBE_API_KEY` as repo secrets.

## Repo bookkeeping

- When work is completed, move its line from `docs/BACKLOG.md` `## Next` to
  `docs/CHANGELOG.md` `## Unreleased`, rewritten as a user-facing change.
- When a non-obvious technical choice is made (dependency, schema, pattern, or a rejected
  alternative), append an entry to `docs/DECISIONS.md`: date, context, options, choice,
  consequences — under 10 lines. That file, not this one, is where rationale belongs.
- When a new idea or defect surfaces mid-task, append one line to `docs/BACKLOG.md`
  `## Later` and continue the current task; do not act on it.
- When an idea is abandoned, move its line to `docs/BACKLOG.md` `## Won't do` with a
  half-line reason rather than deleting it.

## Working agreements

Will's preferences for how work gets done in this repo, migrated 2026-11-29 from the
MacBook's `~/.claude` project memory.

- **Finish features via a PR, not a direct push to `main`.** `deploy-site.yml` fires on any
  push to `main` touching `index.html`, `src/**`, `public/**`, `package.json`,
  `vite.config.js`, `tailwind.config.js`, `backend/**` or `infra/**`, and deploys straight to
  production (yt2txt.willbright.link). A direct `main` push is a production release. Surface
  that consequence before any `main` push, and let the PR merge be what deploys. Docs-only
  commits do not trigger it.
- **Delegate the implementation to a cheaper model.** For feature work Will wants the
  expensive judgement spent on the design and on reviewing the resulting diff, not on the
  typing. Brainstorm and get design approval as normal, then hand a Sonnet subagent a fully
  specified prompt (exact files, exact function signatures, the verification commands to run,
  and "do not commit or push"). Then read the whole diff yourself before committing: on
  2026-09-01 the subagent's work was sound but shipped a rules-of-hooks violation (a
  `useEffect` below an early `return null`) that only a real review caught.
- **Say "stand down" when you take over a step you handed off.** Will works in his own
  terminal in parallel and will run a command you gave him even after you start running it
  yourself. On 2026-11-25 a handed-off `make infra-up` was taken back without telling him,
  both invocations reached `pulumi up`, and Pulumi's stack lock failed one with
  `[409] Conflict: Another update is currently in progress`. When you take a command back,
  say "don't run X, I'm running it" in the same message that starts it; conversely, after
  handing a command over, don't silently start it. Also: when backgrounding a long command,
  `tee` it rather than piping to `tail` — `tail` buffers, so the output file stays empty and
  all progress visibility is lost.
- **Codex PR review findings are inline diff comments.** This repo has the ChatGPT Codex
  connector (`chatgpt-codex-connector`) reviewing every PR, and its findings land as per-line
  review comments, not issue comments: `gh pr view <n> --comments` shows only an empty
  boilerplate "💡 Codex Review" body. When Will says "check the PR comments", read them with
  `gh api repos/flexo333/yt2txt/pulls/<n>/comments --jq '.[] | "=== \(.path):\(.line // .original_line)\n\(.body)\n"'`.
  Findings carry a P1/P2/P3 badge; treat them as review input, not orders. Observed
  2026-09-01 on PR #21.
