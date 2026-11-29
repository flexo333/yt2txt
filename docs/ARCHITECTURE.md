# Architecture

The long-form layer-by-layer description of yt2txt, split out of `AGENTS.md`
(2026-11-29) to keep that file small enough to sit in every agent session.

Read this when you need to find where something lives or how a layer fits together.
The **rules** — the things that break if you get them wrong — stay in `AGENTS.md`
under "Things that will bite you", and the **why** behind each one is in
`docs/DECISIONS.md`. Three layers, each with one source of truth.

## Frontend (`src/`, `index.html`)

`App.jsx` is the router and owner of cross-route state; routes render from `src/pages/*.jsx`
with shared pieces in `src/components/`. No router library — `src/useLocation.js` over the
History API: `useLocation()` returns a memoised `{ pathname, search }`, and `navigate()` is
a no-op only when **both** already match (the pure comparison is `src/location.js`,
smoke-tested by `location.test.mjs`).

Every fetch lives in `src/api.js` — add new backend calls there, not in components. Traffic
is split by verb: GETs go to the same-origin `/api/` (CloudFront forwards `/api/*` to the
Lambda Function URL; `vite dev` proxies `/api` to `VITE_LAMBDA_URL`), POSTs go direct to
`VITE_LAMBDA_URL`. On mount App `GET`s `/api/` to hydrate history and `/api/?models=1` to
populate the model dropdown; "Generate" `POST`s `{ url, model }`. The dropdown is dynamic —
`FALLBACK_MODEL_OPTIONS` in `App.jsx` renders only if that fetch fails.

`/summary/<videoId>` (`src/pages/Summary.jsx`) embeds the video via
`src/components/VideoPlayer.jsx`: a facade-first `youtube-nocookie.com` iframe (no player,
scripts or cookies until clicked — only the `i.ytimg.com` thumbnail, sent without a
referrer) exposing `seek(seconds)` by ref. `Markdown`'s `onLinkClick` prop intercepts a
same-video timestamp link (`videoIdFrom`/`timestampSeconds`) to call it instead of opening a
new tab. Every other `Markdown` call site (`src/pages/People.jsx`) passes no `onLinkClick`.

## PWA (`public/manifest.json`, `public/sw.js`, `src/share.js`)

Installable app + Android share target.

- `manifest.json` declares `display: standalone`, the icon set, shortcuts, and a
  **`share_target`** posting to `/share` via **GET** (no server round-trip — the SPA reads
  the query string). `launch_handler.client_mode: navigate-existing` reuses an open window.
- `/share?url=&text=&title=` is handled in `App.jsx` and renders `src/pages/Share.jsx`.
  `shareTargetUrl()` scans `url` → `text` → `title` for the first YouTube link (Android apps
  use different fields and often wrap it in prose), then auto-summarises with `SHARE_MODEL`
  (= `models/gemini-flash-latest`) and `navigate(..., { replace: true })`s to the summary so
  Back doesn't re-fire it. Fires once per distinct query string (`shareHandled` ref keyed on
  `search`), so a re-render never re-fires a share but `/share?url=A` → `?url=B` does; a
  superseded in-flight share neither navigates nor overwrites the newer one's state.
- `canonicalYoutubeUrl()` rewrites shorts/live/embed/`m.`/`music.`/`youtu.be` links to
  `https://www.youtube.com/watch?v=<id>` and strips `?si=` tracking. Applied to the share
  flow and the Generate button, but this is **convenience, not enforcement** — the Lambda
  canonicalises identically on every `POST`.
- `src/share.js` is dependency-free and pure, but the parsing itself lives in
  `backend/summarise/youtube-url.js` and is re-exported here. `share.test.mjs` covers the
  share-sheet layer; the URL shapes are pinned once in `youtube-url.test.mjs`.
- `public/sw.js` is hand-written — no `vite-plugin-pwa`, no precache manifest to keep in
  sync. Navigations are network-first with the cached `/` shell as the offline fallback;
  `/assets/*` (content-hashed) is cache-first; same-origin `/api/*` (an early return before
  every caching branch — a cached `?video=` would outlive a Regenerate), cross-origin
  requests and all non-GETs are never intercepted. Bump `VERSION` to invalidate every
  client's cache.
- Registered by `src/registerServiceWorker.js`, **production only** — in `make dev` a
  service worker would sit in front of Vite HMR.
- iOS has no Web Share Target support; the `apple-*` meta tags in `index.html` still give a
  standalone home-screen app there.
- **Share Target is Android/ChromeOS/Windows only** — macOS and Linux expose no share
  mechanism to Chrome, so an installed PWA can never appear in their share menus. The
  desktop path is the bookmarklet in the `<details className="desktop-share">` block on
  Home, which opens the same `/share?url=` route from any browser. Its `javascript:` href is
  applied with `setAttribute` in an effect because React sanitises such URLs out of JSX
  `href`. Nothing about the flow is desktop-specific — a Chrome custom site-search
  (`…/share?url=%s`) works too.

## Backend (`backend/summarise/`)

One code bundle, two Lambdas. `web.js` is the entry behind the Function URL (300 s timeout,
read-mostly IAM, can invoke only the worker); `worker.js` is the entry for the three
internally-invoked job types (`__personJob`, `__backfill`, `__resumeJobs`; 900 s, full table
access incl. `DeleteItem`, self-invoke). Event classification is the pure `dispatch-pure.js`;
every internal invoke goes through `invoke.js`, which targets the worker by
`WORKER_FUNCTION_NAME` (set by Pulumi on the web function) falling back to
`AWS_LAMBDA_FUNCTION_NAME` (the worker naming itself). `handler.js` is the shared HTTP core,
dispatched by method:

- `POST` → canonicalise the incoming url (`canonicalYoutubeUrl()`, which is also the
  validation — no extractable video id, 400), summarise through `summarise-core.js`'s
  `generateSummaryItem()` (the one pipeline this path and person-research jobs share), and
  persist to DynamoDB under that canonical url. Gemini replies with structured output
  (`{ title, markdown, speakers[] }` via `responseSchema`; see `summary-schema.js`). On a
  quota/rate-limit error, or a payload that fails to parse, the summariser falls back
  through the allowed-model list (chosen model + up to 3 more) and records on the item which
  model actually produced the summary. `regenerate: true` in the body (the Summary page's
  Regenerate button) skips the cache-hit return and overwrites the row via
  `putUpgradedSummary()` — `createdAt`/`date` are preserved so history order is undisturbed,
  and the old row is only replaced after a successful generation.
- `POST { action: "research", person }` → kick off an async person-research job
  (`people.js`): write the queued job row, then invoke the worker with `{ __personJob: true }`.
- `GET` → list the last 50 summaries, a backwards `Query` on the `byCreatedAt` GSI. Each
  row's `summary` is a 200-char **plain-text** snippet (`snippet.js`'s `plainSnippet()`,
  never markdown) and `truncated` is hard-true. `createdAt` is not on the wire; nothing in
  `src/` reads it. `url` stays rather than shipping a bare video id — changing it would
  break the format in both directions mid-deploy for a negligible gzip saving. Full markdown
  comes from `?video=`. `web.js` gzips every Function URL response over 1 KB when the client
  offers it (`compress.js`; Function URLs do not compress), with `Vary: Accept-Encoding`.
- `GET ?video=<id>` → one summary (full markdown) by video id: `GetItem` on the canonical
  `watch?v=` URL, which every row is keyed at. Returns **200 + `{ found: false }`** on no
  match, never a 404 (see the 403/404 gotcha). This is what keeps `/summary/<videoId>`
  permalinks working past the newest 50.
- `GET ?models=1` → allowed models as `[{ value, label }]` (Gemini Flash-family only), for the dropdown
- `GET ?people=1` → list tracked people
- `GET ?person=NAME` → job status + per-video summaries + meta-summary (also 200 + `{ found: false }`)

A summary row is `{ url, title, markdown, date, createdAt, model, videoTitle, channelTitle,
channelId, speakers[], promptVersion, gsi1pk }`. `gsi1pk` (the constant `"SUMMARY"`
partition key of the `byCreatedAt` index) and `promptVersion` (the `SYSTEM_PROMPT` revision
that produced the row — `PROMPT_VERSION` in `constants.js`) are internal bookkeeping, so
neither reaches a response. `title` and `speakers` come straight from Gemini's structured
output, not scraped from the markdown; `videoTitle`/`channelTitle` are the authoritative
YouTube ones, fetched by the same `getVideoMetadata()` call that looks up duration for the
fps ladder. The four metadata fields are best-effort — older rows read back as `null`/`[]`,
and rows predating `promptVersion` read back as `undefined`, which `isStaleSummary()`
(`people-pure.js`) treats as stale.

The Lambda uses `@google/genai` with `apiVersion: "v1beta"` and passes the YouTube URL as a
`fileData` part — Gemini fetches the transcript itself. The system prompt lives at the top
of `summarise-core.js`.

**Modules:**

- `youtube-url.js` — the repo's **only** canonicaliser and video-id extractor
  (`canonicalYoutubeUrl`, `canonicalUrlForId`, `videoIdFrom`, `isVideoId`), plus
  `timestampSeconds(url)`, which pulls seconds out of a `?t=`/`?start=` link (`90`, `90s`,
  `1m30s`, `1h2m3s`) so `Summary.jsx` can tell a timestamp link from a plain one.
  Dependency-free; imported by the Lambda *and* the frontend. See "one video, one row".
- `summary-schema.js` — the structured-output contract: `SUMMARY_RESPONSE_SCHEMA` and
  `parseSummaryResponse()`, which returns `null` on anything malformed rather than throwing,
  so a bad payload reads as an empty (retryable) response.
- `tags.js` — pure name normalisation only (`normaliseSpeakers`, `MAX_SPEAKERS`).
- `speaker-section.js` — `sliceForSpeaker()` slices one named speaker's subsection out of a
  summary's `## What each speaker argues` section for person research; `null` on no match
  (solo-speaker videos, or a model that skipped the section) and the caller falls back to
  the whole markdown.
- `models.js` / `models-pure.js` — the allowed-model list; see its gotcha below.
- `compress.js`, `snippet.js`, `dispatch-pure.js`, `invoke.js`, `gemini.js`, `constants.js` — as described above.
- `backfill.js` / `backfill-pure.js` — one-shot idempotent repair of pre-backfill rows
  (canonical key, `byCreatedAt` index key, channel/video titles). Invoke the **worker**
  directly with `{"__backfill": true}` (`"dryRun": true` counts without writing); if it
  returns `done: false`, re-invoke with the returned `nextStartKey` as `startKey`. Result
  counts: `urlMigrated` / `urlMerged` / `urlDeleted` / `nonCanonicalRemaining`, then
  `indexUpdated` / `metaUpdated`. Decision logic is the pure `backfill-pure.js`
  (`needsCanonicalUrl`, `mergeFill`). Already
  run in July 2026 — only needed if a non-conforming row reappears.

**Person research:**

- `youtube.js` — YouTube Data API v3 search + metadata (needs `YOUTUBE_API_KEY`).
- `people-pure.js` — dependency-free timing constants, model-chain building, job-state predicates.
- `people.js` — synchronous, resumable job runner. Searches the last 6 months, then works
  through up to 8 videos one at a time. Per video, `summaryRowForVideo()` reuses a current
  `yt2txt-summaries` row through the shared core if one exists, upgrades a stale one in
  place, or watches the video fresh — one summary per video across both pipelines, never
  paid for twice. "Current" means `promptVersion >= PROMPT_VERSION` (`isStaleSummary()`);
  only person jobs act on staleness, because the web cache-hit path has someone waiting. An
  upgrade (`putUpgradedSummary`) keeps `createdAt`/`date`, so it stays invisible to history
  ordering.
- `runPersonJob` is idempotent and chunked: before each video it checks
  `context.getRemainingTimeInMillis()`, and when time is low it self-invokes a continuation
  (`{ __personJob: true, person }`) and returns — so any number of videos can be processed
  without hitting the 900 s timeout. Three triggers call it: the initial request, its own
  continuations, and the safety-net resumer.
- Status: `queued → running (searching / summarising) → finalising → done | error`.
  Per-video rows carry `status: pending | done | error`.
- Two tables: `yt2txt-people` (hash `person`; job state + `continuationCount` +
  `lastProgressAt` + meta) and `yt2txt-people-videos` (hash `person`, sort `videoId`) whose
  `markdown` column holds this person's slice of the shared summary
  (`sliceForSpeaker(row.markdown, displayName) ?? row.markdown`), not an independent
  summarisation. A `done` row with no matching `yt2txt-summaries` row (researched under the
  pre-merge pipeline) is detected and re-processed once, self-healing.
- **Never pass a function its own name via Pulumi config** — that creates a circular dep.
  The web function gets `WORKER_FUNCTION_NAME` (safe: the worker is defined first); the
  worker's continuations fall back to the runtime-injected `AWS_LAMBDA_FUNCTION_NAME`.
- **Safety-net resumer**: an EventBridge rule (`yt2txt-summarise-poll-rule`, every 5 min)
  invokes the worker with `{__resumeJobs: true}`. `resumeStalledJobs()` scans
  `yt2txt-people` for active jobs whose `lastProgressAt` is older than 10 min and
  self-invokes a continuation, recovering jobs whose Lambda was killed mid-run.
- Researched videos are ordinary `yt2txt-summaries` rows with `speakers[]`, so they appear
  in History too; `People.jsx` video cards link to `/summary/<id>` (`summaryPath()`) rather
  than rendering the person-scoped slice as its own page.

## Infra (`infra/pulumi/__main__.py`, Python Pulumi)

- Static site (S3 + CloudFront + ACM + Route53 record) via the `pulumi_static_site`
  component (pinned `v0.3.0`). Its distribution also carries a `/api/*` behavior
  (GET/HEAD/OPTIONS only) whose origin is the Function URL, passed as `api_origin_domain` —
  so the `StaticSite` call is declared *after* the `FunctionUrl` (declaration order does not
  affect the URN).
- DynamoDB table `yt2txt-summaries` (hash key `url`, PAY_PER_REQUEST) + the `byCreatedAt`
  GSI (`gsi1pk` / `createdAt`, projection ALL) backing the history feed.
- Two Lambdas over one archive, one role each: web (`web.handler`, 300 s, DDB
  `PutItem`/`GetItem`/`Scan`/`Query` only, `lambda:InvokeFunction` scoped to the worker) +
  its **Function URL** (no API Gateway, to avoid the 29 s timeout); worker
  (`worker.handler`, 900 s, full DDB incl. `UpdateItem`/`DeleteItem` — `DeleteItem` exists
  only for the backfill's canonical-key pass — plus self-invoke), targeted by the resumer rule.
- `StackReference("flexo333/flexo333-ingress/prod")` for the shared Route53 `zone_id` and
  the OIDC deploy/infra roles.

Exported outputs (`bucket`, `distribution_id`, `api_url`, `lambda_function_name`,
`worker_function_name`, `dynamodb_table`, `yt2txt_shared_secret`) are consumed by the
Makefile and GitHub Actions. `lambda_function_name` is the URL-bearing web function.

