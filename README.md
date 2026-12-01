# rea-it

"Reverse it all": an autonomous build-and-fix agent that fails over across cloud and local LLMs. It takes a goal and a verify command, asks the model for file fixes, and re-runs until the build passes.

**Status:** early. `main` holds only this README. The code (`src/agent.js`, `cli.js`, `providers.js`, `router.js`, tests) is on the unmerged branch `feat/failover-fix-agent` (PR #2). Security fixes are on `audit/fixes-server` (PR #3).

On that branch: `npm test` runs the tests (Node built-in test runner); configuration example is `rea.config.example.json`.
