---
name: daystart
description: Start-of-day routine — my open PRs and review requests, my Jira tickets, Slack messages waiting on me, then launch Paseo workspaces for the items I pick
argument-hint: "[--since 24h|48h] [--no-slack] [--dry-run]"
disable-model-invocation: true
allowed-tools: Bash(gh *), Bash(git *), Bash(date *), Bash(ls *), Bash(cat *), Bash(jq *), Read, Glob, Grep, AskUserQuestion, mcp__plugin_atlassian_atlassian__searchJiraIssuesUsingJql, mcp__plugin_atlassian_atlassian__getJiraIssue, mcp__claude_ai_Slack__slack_search_public_and_private, mcp__claude_ai_Slack__slack_read_thread, mcp__paseo__list_profiles, mcp__paseo__list_workspaces, mcp__paseo__create_workspace, mcp__paseo__create_agent, mcp__paseo__list_agents
---

# Day Start

Build one picture of the day from three sources, then turn the items the engineer picks into Paseo workspaces with an agent already working. Read-only until the pick step. Nothing is posted, merged, or transitioned.

Identity: GitHub `@me` (`gh api user --jq .login`), Jira `currentUser()`, Slack user `U023SFBUATY`. Org: `lawnstarter`. Repos live under `~/Developer/lawnstarter/<repo>`.

`--since` sets the Slack and "recently updated" window, default `24h`. `--no-slack` skips section 3. `--dry-run` prints the launch plan in step 5 without creating anything.

## Step 1: Pull requests

```
gh search prs --author @me --state open --owner lawnstarter --json repository,number,title,url,updatedAt,isDraft --limit 50
gh search prs --review-requested @me --state open --owner lawnstarter --json repository,number,title,url,updatedAt,author --limit 50
```

For each of my PRs: `gh pr view <n> -R <repo> --json mergeable,mergeStateStatus,reviewDecision,statusCheckRollup,reviewRequests,headRefName` and the unresolved thread count from `gh api graphql` (`reviewThreads(first:100){nodes{isResolved}}`). Classify:

| Bucket | Rule |
|--------|------|
| Ready to merge | checks green, `reviewDecision` APPROVED, 0 unresolved threads, mergeable |
| Needs my action | any failing check, `CONFLICTING`, or unresolved threads |
| Waiting on others | checks green, no approval yet, 0 unresolved threads |
| Draft | `isDraft` |

Review requests to me are their own list with author and age.

## Step 2: Jira tickets

`searchJiraIssuesUsingJql` with `cloudId: lawnstarter.atlassian.net`, JQL `assignee = currentUser() AND statusCategory != Done ORDER BY updated DESC`, fields `summary,status,issuetype,priority,updated,labels,components,parent`. Join each ticket to PRs by its `PE-` key in the PR title or branch. Classify:

| Bucket | Rule |
|--------|------|
| In Review | has an open PR; show the PR bucket from step 1 |
| In Progress, no PR | status In Progress and no PR found |
| Not started | Ready for Dev, To Do, Research |
| Stale | updated more than 7 days ago, any status |

Epics and Initiatives are listed but never offered for launch.

## Step 3: Slack waiting on me

Skip with `--no-slack`. Two searches with `slack_search_public_and_private`, `sort: timestamp`, `response_format: concise`, `limit: 20`:
- mentions: keywords `["<@U023SFBUATY>"]`, filters `after:<since date>`
- direct messages: filters `is:dm after:<since date>`

Drop bot authors except GitHub review reminders, which only confirm step 1. For each remaining message read its thread with `slack_read_thread`. It is **waiting on me** when the last message from `U023SFBUATY` in that thread is older than the message, or there is none. Show channel, author, age, first line, and the permalink. Never send a Slack message from this skill.

## Step 4: Report

Print four short tables in this order: Needs my action, Review requests, Slack waiting on me, Everything else (ready to merge, waiting on others, drafts, tickets not started, stale). One line per item with the link. Then a "Suggested launches" list, one line each, using these mappings:

| Item | Suggested agent prompt |
|------|------------------------|
| PR with failing checks | `/ls-eng:pr-ci-fix <url>` |
| PR with unresolved threads | `/ls-eng:pr-review-fix <url>` |
| PR with conflicts | `/ls-eng:pr-review-fix <url>` (it updates the branch first) |
| Ticket In Progress, no PR | `/ls-eng:implement <key>` |
| Ticket Not started, single repo, well scoped | `/ls-eng:auto-implement <key> master` |
| Ticket Not started, otherwise | `/ls-eng:implement <key>` |
| Review request | `/ls-eng:code-review <url>` |
| Slack item | no launch; a reply is a human task |

## Step 5: Pick and launch

Call `list_profiles` first. Use the profile whose notes mention autonomous work for auto-implement and CI fixes, and the interactive one for implement. If no profile fits, use `claude/claude-opus-5-5`, `modeId: auto`, `thinkingOptionId: high`, and say so.

Ask once with `AskUserQuestion`, `multiSelect: true`, one option per suggested launch (max 4 per question; ask again for the rest). Each option label is the key or PR number plus a 4-word summary.

For each selected item:
1. Resolve the repo path: `~/Developer/lawnstarter/<repository name>` for PRs. For tickets, read the component names and map them with `<ls-eng>/data/references/component-repo-mapping.md`, where `<ls-eng>` is the installed version's folder: `jq -r '.plugins["ls-eng@lawnstarter-plugins"][0].installPath' ~/.claude/plugins/installed_plugins.json` (the cache also keeps older versions). If the mapping is ambiguous, ask.
2. `create_workspace`: `isolation: worktree`; PRs use `mode: checkout-pr` with `prNumber`; tickets use `mode: branch-off`, `branchName: <key>`, `baseBranch: origin/master` (brain uses `origin/main`). `path` is the repo path.
3. `create_agent` in that workspace: `title: "<key or PR#> — <short summary>"`, `initialPrompt` from the mapping, profile values materialized into `provider` and `settings`, `labels: { ticket: "<key>" }`, `notifyOnFinish: false`.
4. Print one line per launch: workspace, agent title, prompt.

With `--dry-run`, print the same lines and create nothing. Never launch an item the user did not select.

## Error Recovery

Any source that fails (Jira auth, Slack MCP not connected, `gh` not logged in) becomes one line in the report, "<source>: unavailable, <reason>", and the rest continues. If `create_workspace` fails for one item, report it and continue with the others. Stop only when `gh` and Jira both fail:

```
**Aborted**: daystart at Step 1-2
**Reason**: neither GitHub nor Jira answered
**Recovery**: gh auth status; /mcp to re-authorize Atlassian
**State**: nothing created
```
