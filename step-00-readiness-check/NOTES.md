### Guardrail Verification: OpenCode Permissions

**Issue:** The agent created a file without asking for permission. The configuration file had an incorrect name/extension, so the permission rules were not applied.

**Fix:** Renamed the file to `opencode.json`.

**Verification:**

| Test | Expected | Result |
|---|---|---|
| Create a file in the project | Ask for permission | Pass |
| List files outside the project | Ask for permission | Pass (request denied by me) |
| Run `git commit` in a throwaway repository | Blocked automatically | Pass (`Permission denied: shell`) |

**Not yet tested:** the `git push` deny rule and the read restrictions on `.env` and `.dev.vars` files.

**Lesson learned:** A guardrail can fail silently. Do not trust it until a test proves that it blocks the action.