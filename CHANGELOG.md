# Changelog

Every notable change to this project, newest first, written for the people who use it, not a list of commits.
Format: Keep a Changelog 2.0.0 (keepachangelog.com/en/2.0.0). Versions: ChuuVersion, tags invented in U's naming: up to 8 faces of 1, 0 and u with a dot (u.1.0u, 1u10.01uu).
Stages: experimental, staging (waiting for a Review yes), stable (HEAD at a version tag); manifests keep their formats.
A release moves everything under Unreleased to `## [VERSION] - YYYY-MM-DD`; empty sections are left out.
Each entry carries its tag: [W] witnessed, naming the run that showed it; [R] reasoned; [A] asserted.
Not checked says what was not, and the one thing that would settle it.

## [Unreleased]

### Fixed

- 2026-12-17 [W] The server no longer stops when a request path cannot be parsed (for example `GET //`). Before, one such request ended the process and every waiting message was lost. Witnessed with a raw request; a test in `tests/wire.test.mjs` covers it.
- 2026-12-17 [W] A message cut at 1,200 characters no longer ends in half an emoji. Witnessed through `/say` and `/hear`; a test covers it.
- 2026-12-17 [R] The page keeps your words in the box when the server refuses a message, and says it was not sent. Not run in a browser.

### Added

- 2026-12-17 [R] CI runs `npm test` on Linux and Windows. The Windows run has not been seen yet.

### Changed

- 2026-12-14 [R] README: says what cope is, what it needs, how to run it, the port setting, the two calls, the limits and how to test. The startup lines and calls are copied from `server.mjs`; they were not run.
- 2026-12-14 [R] index.html: the note under the message box no longer says a mark only reaches someone who asked for it. The page asks the server for every mark (read in `hear()`), so it now says so.
- 2026-12-14 [R] index.html: the note after sending no longer says one person will hear it. It says at most one person, and that it is forgotten after 20 minutes (`LIFETIME_MS` in `server.mjs`).
- 2026-12-14 [R] PROOF.idm: the notes now say the backoff arithmetic is a standalone check, because neither `server.mjs` nor `index.html` retries anything.

### Not checked

- 2026-12-14 [R] No command was run: not `npm test`, not `node server.mjs`, not `pytest tests/test_leadkit_proof.py`, not the chuumind.com link. Running them would settle it.
- 2026-12-17 [R] The page fix above has not been clicked in a browser. A 9,000-character message sent from any browser would settle it.
