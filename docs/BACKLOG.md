# Backlog

One line per item, each pointing at the code it came from.

- `## Next` is what gets picked up, worked through the superpowers flow (brainstorm → spec → plan).
- `## Later` is where ideas and defects land when they surface mid-task. Append and move on; don't act on them.
- Finished work leaves this file for `docs/CHANGELOG.md` `## Unreleased`, rewritten as a user-facing change.
- Abandoned work moves to `## Won't do` with a half-line reason, rather than being deleted.

## Next

- Video categories and category browsing: a fixed 15-entry taxonomy in the summarise response schema, category chips on cards, and `/categories` + `/category/<slug>` routes filtering the loaded history — design is settled, next step is the plan (`docs/superpowers/specs/2026-09-02-categories-design.md`)
- A cache hit returns the stored summary whatever model was asked for, labelled with the old model — either say so in the UI or key the cache on `(videoId, model)` (`backend/summarise/handler.js:109`)
- The selected person lives in `useState`, not the URL, so it is the only view in the app you cannot link to or refresh — `/people/<name>` would finish the History-API migration (`src/pages/People.jsx:12`)

## Later

- The AI Studio catalog lists `Gemini 4 Hydrogen` with the same free-tier limits as the Flash tiers (5 RPM / 250K TPM / 20 RPD) while Neon, Carbon and Argon sit at 0/0, which reads like the Gemini 4 tier this key can reach — but the Gemini 4 names carry no tier word, so `isWantedModel()` cannot admit it without naming it explicitly, and its video+`responseSchema` support is unverified (`backend/summarise/models-pure.js`)
- `callMeta` in `people.js` still extracts its meta-summary JSON with a regex — now that every allowed model is Gemini, it could use `responseSchema` like the summarise path (`backend/summarise/people.js:200`)
- Suggest one "catch-up" video per tracked person — the single best thing to watch to absorb their current point of view, instead of reading eight summaries
- People detail polls through two effects sharing one mutable `pollRef`; a single effect keyed on "is the status terminal" would be easier to reason about, and pausing the 3-second poll on a hidden tab is free (`src/pages/People.jsx:35`)
- The 4,096-byte body check runs on the raw string and never consults `isBase64Encoded` — harmless with a JSON content-type today, latent otherwise (`backend/summarise/handler.js:326`)
- `filterModels` sorts reverse-alphabetically by model id, which puts newer models first by coincidence of naming rather than by design — give it an explicit rank, or a comment admitting the accident (`backend/summarise/models.js:44`)
- `SHARED_SECRET` is checked server-side but shipped to the browser as `VITE_YT2TXT_KEY` and baked into the bundle, so it deters drive-by traffic and nothing more — describe it honestly
- pulumi-aws 7.x deprecates what the stack still uses: `hash_key`/`range_key` → `key_schema` on the `summaries` table and its GSI (`infra/pulumi/__main__.py`), and `s3.BucketV2` → `s3.Bucket` inside the `pulumi-static-site` fork. Warnings only today, so they will bite whenever 8.x lands — the table half is ours, the bucket half belongs in `flexo333/pulumi-static-site`
- Route POSTs through `/api/*` too if the CloudFront origin-response timeout is ever raised to 180 s by a quota increase — that would delete the CORS origin list and stop exposing the Function URL directly
- Edge-cache the history list (`s-maxage` + `stale-while-revalidate` on `GET /`), which would make a repeat visit an edge hit instead of a Lambda round trip; needs the `x-yt2txt-key` header in the cache key or moved to a cookie
- Replace the component's `spa_mode` 403/404 custom error responses with a viewer-request rewrite of extensionless paths to `/index.html`, so S3 never 404s and `/api/*` could use real 404 statuses again (`flexo333/pulumi-static-site`)
- Both Lambdas run `nodejs20.x` and both compose services use `node:20-alpine`; Node 20 went end-of-life in April 2026 and AWS retires the Lambda runtime on the same track — move to `nodejs22.x`/`node:22` (or 24) together (`infra/pulumi/__main__.py:210,250`, `docker-compose.yml:3,15`)
- The Lambda imports `@aws-sdk/*` without declaring it, relying on whatever SDK version the runtime bundles — a runtime bump silently changes it; declare it in `backend/summarise/package.json` (`handler.js`, `people.js`, `invoke.js`)
- `PULUMI_YES` is hard-coded to `--yes` (the CI-only version is commented out), so a local `make infra-destroy` tears the stack down with no confirmation (`Makefile:9`)
- The site/infra ordering hazard in CLAUDE.md is documented but not enforced — fold both deploys into one workflow with `needs:` (or trigger the site deploy on `workflow_run` of the infra one) so a bundle can never land ahead of its infra (`.github/workflows/`)
- `FALLBACK_MODEL_OPTIONS` and `PREFERRED_DEFAULT` hand-copy `FALLBACK_MODELS`/`DEFAULT_MODEL`; both source modules are dependency-free, so `App.jsx` can import them the way `share.js` imports `youtube-url.js`, deleting a keep-in-step rule (`src/App.jsx:13,19`)
- The `{ statusCode, headers: JSON_HEADERS, body: JSON.stringify(...) }` shape is spelled out ~20 times, `JSON_HEADERS` is defined three times and the case-insensitive header lookup twice — one pure `http.js` with `json(status, body)` and `header(event, name)` (`handler.js`, `people.js`, `web.js`)
- A malformed JSON POST body throws inside the try and comes back as a 500 rather than a 400; the 405 response also lacks a content-type (`backend/summarise/handler.js:240,294`)
- Four modules each build their own DynamoDB client and read `DYNAMODB_TABLE`; `findByVideoId()` and the summarise dedupe `GetItem` re-implement `getSummaryByUrl()`, and `updatePerson`/`updateVideoRow` share an identical SET-expression builder (`handler.js`, `summarise-core.js`, `people.js`, `backfill.js`)
- The web role still grants `dynamodb:Scan` on `yt2txt-summaries`, justified by a comment about the `history/?video=` Scan fallbacks that no longer exist — only the people table needs it (`infra/pulumi/__main__.py:139`)
- `docs/explainer.html` still describes the `Speakers:` trailer, Gemma in the fallback chain and `speakers.js`, all gone since 2026-07-31
- `getSummary()` and `createSummary()` duplicate the response→history-item mapping, and the item's `summary` field means a snippet on list rows but full markdown on POSTed ones, which is why `History.jsx` re-snippets defensively; `listSummaries`/`listModels`/`listPeople` also skip `res.ok` (`src/api.js`)
- The active job statuses `queued | running | finalising` are listed in three places — export one `ACTIVE_STATUSES` from `people-pure.js` (`people-pure.js:56`, `people.js:120,419`)
- `new GoogleGenAI({ apiKey, apiVersion: "v1beta" })` is constructed in three modules — one factory (`handler.js:70`, `models.js:28`, `people.js:333`)
- `youtube.js` builds `https://youtu.be/<id>` by hand, against the one-canonicaliser rule — use `canonicalUrlForId()` (`backend/summarise/youtube.js:35`)
- CI installs with `npm install`, not `npm ci`, so the lockfile is not enforced; `make deploy` also duplicates the CI S3-sync steps (`.github/workflows/deploy-site.yml:52`, `Makefile`)
- `media-pure.test.mjs` tests `constants.js` (no `media-pure.js` exists) — rename it `constants.test.mjs`
- Trailer-era leftovers: `parseSpeakerList` and the string branch of `normaliseSpeakers` (only arrays arrive now), plus `gemini.js`'s header comment naming `handler.js`/`people.js` as its callers when both now go through `summarise-core.js` (`tags.js:30`, `gemini.js:3`)
- Mid-deploy compatibility hedges for Lambdas older than `?video=` and the plain-text snippet can go now that both have shipped (`src/api.js` `getSummary`, `src/pages/History.jsx`)
- Home and History each render their own summary card; one `SummaryCard` component would end the drift. Also `App.jsx`'s component is still named `BrightBlogApp` (`src/pages/Home.jsx:110`, `src/pages/History.jsx:31`, `src/App.jsx:38`)
- `backfill.js` (286 lines) and the worker's `DeleteItem` grant exist for a one-shot that ran in July 2026 — decide whether it stays as the repair tool CLAUDE.md describes or goes, rather than letting it rot untested (`backend/summarise/backfill.js`)

## Won't do

- Move the person-job continuation loop to Step Functions — it would delete the self-invoke plumbing, continuation budget and stall-detection tick, but it is a genuine rewrite of `people.js`; revisit only if the current machinery starts failing in ways the logs cannot explain
- Channel-name hints in the text-only speaker extractor, a known-person hint during research, and a backfill re-tagging empty historical `speakers[]` — declined in the merge-spec design review (prompt hints only); the extractor itself was deleted with the trailer contract
