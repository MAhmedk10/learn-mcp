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

---

### Readiness results

**Tool versions:**

| Tool | Version |
|---|---|
| node | v26.15.1 |
| npm | 11.21.3 |
| git | 2.55.0.windows.2 |
| npx cf | 1.4.0 |

(The step asks for Node 24.22.1 or later; it was v24.18.0 at first and was updated during check 2. PowerShell blocks the `.ps1` forms of `npm` and `npx` on this machine, so `npm.cmd` / `npx.cmd` are used instead.)

**The seven checks:**

| Check | Passed? | What I read |
|---|---|---|
| 1. Git and GitHub | Yes | Fork cloned on `main`, clean tree; read the History tab and the diff of `LESSON-PROGRESS.md`. Commit, tag `step-00-done` and push done at the end of the step. |
| 2. The terminal | Yes | Version commands, `cd`, and environment variables: `STOCKROOM_ENV` printed `dev` in the first window and nothing in a new one, because an environment variable belongs to the process that set it. |
| 3. Reading TypeScript | Yes | Three questions on `checkStock` — validation before the request, what `await` waits for, and the 404 branch. All three correct. |
| 4. HTTP, JSON and APIs | Yes | `curl.exe -i` on the GitHub API: status 200, `content-type: application/json`, `"default_branch": "main"`, and 404 for a repo that does not exist. |
| 5. SQL basics | Yes | Predicted `Karachi Foods | 500` (WHERE filters before GROUP BY), and identified `customers.id` as the primary key and `orders.customer_id` as the foreign key. |
| 6. Keeping secrets safe | Yes | `.dev.vars` and `.dev.vars.*` in `.gitignore` with `!.dev.vars.example`; `.dev.vars` locally and `cf workers secrets update` in production; rotate the key first after a leak. |
| 7. Working with an agent | Yes | Taken in OpenCode instead of a Claude project: never-commit rule in place, I approve or refuse each command, the `build-mcp-server` skill loaded and answered without editing files, and four permission rules verified (edit, external directory, `git commit`, and `read` on `.dev.vars` — the last denied during this check). The `git push` deny rule is still untested. All commits in GitHub Desktop History are mine. |

### Reflection

1. I did not learn much that was new, because I already knew most of this material.
2. Nothing was technically hard, but I did not understand some questions at first. I asked for an explanation and then answered.
3. Next, I will move on to Step 01.