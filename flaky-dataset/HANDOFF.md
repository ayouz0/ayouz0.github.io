# Handoff: flaky vs. real test failure dataset

## What the user asked for
- A simple app with a frontend and backend, plus a very large number of tests. Half the failures should be flaky and half real.
- The output is **clean labelled data** for training a model that classifies test output as flaky or a real failure.
- **Only the data.** Do not build or train a model, and do not install scikit-learn. The user was explicit about this.
- TypeScript, chosen as "the most popular one".
- Model input: **several runs** of the same test, not a single failure.
- Target model, which the user will handle: a small text classifier.
- No "passing test" class. Labels are only `flaky` and `real`.
- Flakiness types: timing, race conditions, test order, network, randomness, time/date.
- It is a personal project for a resume.

## Already checked: existing datasets
- Kaggle has nothing usable. `ramprasadatluri/cicd-flaky-test-pipeline-telemetry` has build metadata but no test output, and looks simulated. In `arnabdasjoy/flakycat-data`, the files opened were test source code, not output.
- Zenodo record 10531160 ("230,439 Test Failures Later", arXiv 2401.15788) is close, but Java only and heavily duplicated: about 763 distinct flaky failures against about 52,000 real ones. Its files were not inspected because Zenodo returned 403.
- The user decided to build their own.

## State of the repo
Done. Typecheck passes. Create, read, update, vote, delete and stats were smoke-tested over HTTP, and Vite served the frontend and proxied the API. The UI has not been opened in a browser.
- `src/store.ts`: task store with variable simulated disk latency (`DISK_MS`). `vote` and `addTag` do read-wait-write, so concurrent calls can race. Events are delivered in the background.
- `src/auth.ts`: token expiry rounded to whole seconds, clock-aligned rate limiter, `age()`. Not wired into the server; it exists to be tested.
- `src/server.ts`, `src/main.ts`: HTTP API on port 3000 (`npm run api`).
- `web/api.ts`, `web/ui.ts`, `index.html`: frontend (`npm run web`, proxies `/api`).
- `vite.config.ts`: Vitest with a 400 ms timeout and shuffled test order, both deliberate.

Dataset done: `tests/` (96 tests), `dataset/bugs.ts` (90 bugs), `dataset/collect.ts`, `dataset/build.ts`.
1,840 runs collected; `data/{train,val,test}.jsonl` hold 1,320 balanced samples; method and counts in `data/README.md`.
Raw reports (`data/raw/`, 50 MB) are gitignored; `npm run build-dataset` rebuilds the splits from them.

## Design (Claude's proposal; only the several-runs input and the flakiness types came from the user)
**Tests:** about 100, roughly even across the six types, each passing about 35-85% of the time on healthy code. Use real mechanisms, not `if (Math.random() < 0.5) throw`:
- Timing: a fixed sleep that is sometimes shorter than the background work.
- Race: concurrent votes, tags or updates.
- Order: shared state between shuffled tests.
- Network: a local proxy that randomly resets, delays or returns 503. This one is simulated, so say so in the dataset's README.
- Randomness: random fixtures with ties or collisions.
- Time: second boundaries and clock-aligned windows.

Frontend tests can use jsdom with an in-process fake client backed by `Store`. Node's `fetch` may reject jsdom's `AbortSignal`.

**Bugs:** about 40 single-line source replacements, each applied to its own copy of the app. Assert that each `find` string occurs exactly once. Keep line counts unchanged. Include bugs whose symptoms resemble flakiness: a route that never responds, a dropped socket, a constant 503, a lost event.

**Collection:** run every variant (healthy plus each bug) at least 20 times, as separate Vitest processes with the JSON reporter. Loop over runs on the outside and variants on the inside, so machine load does not line up with the label. Make it resumable.

**Labels, per (test, variant):**
- `flaky`: passes and fails on identical code.
- `real`: 0 passes in 20+ runs on a buggy variant, **and** the test passes at least 35% of the time on healthy code. The chance of mislabelling an unaffected flaky test is then at most 0.65^20, about 0.02%.
- Drop ambiguous cases, such as only 1-2 passes in 20.

**Avoiding shortcuts:**
- "Any pass means flaky" solves the task without a model. Give each sample 3 runs and aim for about half of the flaky samples to show 3 failures. Mark all-fail samples with a `hard` field, and report how well the simple rule scores.
- Balance flaky and real **within each test**, so the test name carries no information.
- Never put the variant or bug name in the model's input text. Keep it as metadata.
- Normalise paths, ports and terminal colour codes.
- Remove exact duplicates, and any identical text that appears under both labels.
- Split train/val/test by test **and** by bug, so neither appears in two splits.

**Output:** JSONL splits with the input text, label, flakiness type, test, variant, `hard`, and the pass/fail counts behind the label. Add a short README with the method, counts and limits. A few thousand varied samples beat millions of duplicates. Some all-fail samples cannot be told apart, so 100% accuracy is not expected.

**Finish with a check** in `build.ts` that asserts class balance, no overlap between splits, no duplicates and no label leaks.

## Environment
- Node 22.18+ is needed, since it runs TypeScript directly. Run `npm ci` first.
- The user has an Azure VM (2 cores, 15 GB RAM, Node 22 installed) set up for the long collection run. Its address and key are deliberately not in this repo. If it is needed, ask the user.
- Cloud sessions can be reclaimed when idle and running commands are not restored. Commit finished data as you go if collecting there.
- The user's home disk has only about 325 MB free, so keep the final dataset small.
