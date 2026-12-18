# Definition of done (code tickets)

Applies when a session implements or fixes a ticket in a code repo. It does not apply to documents, analyses or questions.

A ticket is done when all of these are true:

1. **Checks written first.** Before the code, each acceptance criterion has a check with a proof method and an expected value (in the Test Strategy subtask when the ticket has one). A check that needs a person is marked `human`.
2. **Cheap checks pass.** Tests, lint and build pass locally on the head commit.
3. **The change ran.** The `verify` skill ran the checks on the running system for the head commit. A new commit voids the earlier verdict.
4. **The verdict is recorded.** The PR body and the Jira ticket carry the evidence table and one line: `Verified: <environment> @ <sha>`, `Not verified: <reason>` or `Blocked: <reason + what I must do>`.
5. **The post-release check is named.** What to look at, where and when.

Rules:

- Never say "done", "works" or "verified" without item 3 or an explicit `Not verified` line. Passing unit tests are not verification.
- A check that still fails after three fix rounds: stop and report to me.
- Never change an expected value or weaken a check to make it pass. If the expected value is wrong, say so and ask.
- A step you cannot run is `Blocked`, never skipped in silence.
