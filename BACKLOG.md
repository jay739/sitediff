# Backlog

Work that is understood well enough to start cold. Items are ordered by impact if left undone, not by effort. Each one names the code it touches and what "done" means, so it can be picked up without re-reading the history behind it.

Statuses: open, in progress, blocked, done. Sizes: XS (under an hour), S (an afternoon), M (a day), L (more than a day). Remove `done` items once the release carrying them ships.

GitHub Issues are for things that need outside discussion; this file is the working queue.

## B-1: `[pair] rate_limit` is rejected by the profile loader

- **Status:** open
- **Size:** XS
- **Touches:** `parse_pair` in `sitediff/pair.py` (the `known` set), `tests/test_core.py` (`test_every_documented_key_is_accepted`), `tests/test_run.py`
- **Why it matters:** Commit `05d423a` added a global requests-per-second cap and documents it in `docs/configuration.md`, but `parse_pair` rejects any key missing from its `known` set, and `rate_limit` was never added. Any profile that sets it fails to load with `unknown key(s) in [pair]: ['rate_limit']`. Worse, the `ThrottledError` message tells users to lower `[pair] rate_limit`, so following the tool's own advice breaks the profile. The limiter itself works; it is only reachable from Python, never from a profile, which is why its tests passed.
- **Also:** `test_every_documented_key_is_accepted` checks the opposite direction from its name (every key the parser knows is documented) and skips `[pair]` entirely. Make it check both directions and include the `[pair]`, `[[pair.page]]`, `[pair.discover]` and `[pair.crawl]` keys.
- **Done when:** a profile with `rate_limit = 2.0` loads and `run` paces requests by it; a test loads a profile containing every documented `[pair]` key; the docs test fails if a documented key is rejected or a parsed key is undocumented.

## B-2: Data payloads bypass redaction

- **Status:** open
- **Size:** S
- **Touches:** `extract_html` in `sitediff/extract.py` (where redaction lives today), `_as_page` in `sitediff/cli.py`, `_compare_one` in `sitediff/run.py`, `compare_structured` in `sitediff/engine.py`
- **Why it matters:** `[[redact]]` rules only run inside `extract_html`, so they apply to text (static) captures only. For `hydration` and `json` captures, field values go straight to `compare_structured` and the response metadata is attached to the `Page` unredacted, so a secret in a JSON field or a header reaches the terminal, the HTML report and `runs.db`. `docs/security.md` and the report footer both claim redaction covers content and metadata, so the docs currently promise more than the code does.
- **Done when:** redaction is applied to flattened field values (or the rendered findings) and to metadata on the data path, in both `compare` and `run`; a test captures a JSON payload containing a token and asserts it appears nowhere in the result, the HTML report or the stored detail.

## B-3: An interrupted run saves nothing

- **Status:** open
- **Size:** M
- **Touches:** `execute`, `store_run`, `SCHEMA` in `sitediff/run.py`; `recent_runs` and `cmd_runs` in `sitediff/cli.py`
- **Why it matters:** Every result is held in memory and written in one transaction after the last job. Ctrl-C, a crash or an out-of-memory kill partway through a run of thousands of comparisons loses all of them.
- **Done when:** the `runs` row is inserted first with a status column (`running`, `finished`, `interrupted`), results are written as they arrive (from the `on_result` callback or in small batches), Ctrl-C marks the run `interrupted` and keeps what finished, and `sitediff runs` shows the status. A test interrupts a run partway and finds the completed rows stored.
- **Risk:** keep the schema change backward compatible with existing `runs.db` files (add the column with a default), or old databases stop opening.

## B-4: Browser capture is unreachable

- **Status:** open
- **Size:** L (to wire in properly), XS (to stop promising it)
- **Touches:** `sitediff/browser.py`, `from_browser`, `from_response` and `from_html` in `sitediff/capture.py`, `UnsupportedCaptureError` in `sitediff/errors.py`, `_decide` in `sitediff/probe.py`, `docs/discovery.md`, the `[browser]` profile section
- **Why it matters:** `browser.render` is written but nothing calls `from_browser`; both capture entry points raise `UnsupportedCaptureError` for `browser`, even with the extra installed, and the error tells the user to install an extra they may already have. The `[browser]` profile section is parsed and never read, and `probe` still falls back to recommending `browser`.
- **Risk:** do not wire it in as written. Chromium opens its own connections, so `render` would bypass the egress allowlist and the per-hop redirect checks, which is the tool's central security claim. A working fix needs request interception (`page.route`) applying the same `EgressPolicy` to every request, plus a CI job that runs a real browser. A naive fix is worse than the current bug.
- **Done when:** either (a) browser capture runs end to end through the egress policy, `[browser]` options reach `BrowserOptions`, and CI exercises it against a local page, or (b) as an interim step, the docs, the error message and `probe` stop presenting it as available.

## B-5: The HTML report wipes its word-level highlights

- **Status:** open
- **Size:** S
- **Touches:** `highlight` and `apply` in `sitediff/templates/report.js`; `_segments` in `sitediff/report.py`
- **Why it matters:** On load, `apply()` calls `highlight()` for every row, and with an empty search term it resets each cell with `textContent`, which deletes the `<span class="w del/ins">` markup the Python side generated. The side-by-side view loses the feature that makes it worth reading. The tests check the HTML Python writes, not what the script does to it.
- **Also in the same file:** the Added and Removed chips hide paired `alter` rows and every structural finding, and Escape does nothing while focus is in the search box because the key handler returns early for inputs.
- **Done when:** highlighting a search term preserves the existing word spans (cache `innerHTML`, not `textContent`), the chips include paired changes, Escape clears the search from inside the box, and a regenerated `docs/report.example.html` shows the word highlights.

## B-6: Require the test matrix through a `ci-ok` job

- **Status:** open
- **Size:** S
- **Touches:** `.github/workflows/ci.yml`, branch protection on `main`
- **Why it matters:** Branch protection requires only "Wheel installs and runs" and "Dependency vulnerabilities". The six matrix test jobs are not required, because a matrix skipped for a docs-only change reports one unexpanded check name that can never pass. So a pull request with failing tests can be merged.
- **Done when:** a `ci-ok` job depends on the test matrix and passes when it passed or was skipped, and branch protection requires `ci-ok` instead of individual matrix entries.

## B-7: Docs tests fail on untracked files under `docs/`

- **Status:** open
- **Size:** XS
- **Touches:** `test_readme_links_to_every_doc` and `test_docs_link_back_to_the_readme` in `tests/test_cli.py`
- **Why it matters:** Both glob `docs/*.md` on disk, so any untracked local file there (a generated `docs/PACKAGES.md`, which is gitignored) fails them locally while CI stays green.
- **Done when:** both tests check only files tracked by git (or skip paths matched by `.gitignore`), and they pass with an untracked Markdown file present in `docs/`.
