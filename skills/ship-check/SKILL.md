---
name: ship-check
description: Pre-ship review of the current diff. Use when the user says "ship check", "pre-ship review", "review before commit", or invokes /ship-check.
---

Review the pending changes before they are committed or sent as a PR.

1. Run the `simplify` skill on the current diff and let it apply its cleanups, then run the `code-review` skill on the resulting diff (pass through any effort level the user gave).
2. If the diff touches auth, access control, user input, SQL, file serving, secrets or external calls, also run the `security-review` skill. Otherwise say it was skipped and why.
3. If the diff is large or risky, also spawn a fresh-context subagent reviewer. Give it the diff and the relevant file paths, not your own conclusions.
4. Report the combined findings ranked by severity. Fix each one or state why it is dismissed. Do not commit or push.
