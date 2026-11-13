# RTK - Rust Token Killer

**Usage**: Token-optimized CLI proxy (60-90% savings on dev operations)

## Meta Commands (always use rtk directly)

```bash
rtk gain              # Show token savings analytics
rtk gain --history    # Show command usage history with savings
rtk discover          # Analyze Claude Code history for missed opportunities
rtk proxy <cmd>       # Execute raw command without filtering (for debugging)
```

## Installation Verification

```bash
rtk --version         # Should show: rtk X.Y.Z
rtk gain              # Should work (not "command not found")
which rtk             # Verify correct binary
```

⚠️ **Name collision**: If `rtk gain` fails, you may have reachingforthejack/rtk (Rust Type Kit) installed instead.

## Hook-Based Usage

All other commands are automatically rewritten by the Claude Code hook.
Example: `git status` → `rtk git status` (transparent, 0 tokens overhead)

The hook skips the WHOLE Bash call when it contains `$(...)`, a heredoc `<<`,
`> file`, `| tee`, a `for`/`while` loop, or a pipe into grep/jq/awk/wc/xargs/cat.
Rules:
- Put `git diff`, `grep`, `gh`, `curl`, `wc`, `ls`, `php artisan`, `phpunit`,
  `phpstan` in their own Bash call. Pipe only into `head` or `tail`.
- Need the full diff of a big change (rtk truncates files over ~70 added lines): `rtk git diff --no-compact ...`.
- Need every grep match (rtk caps 25 per file / 200 total): read the tee log path rtk prints, or `rtk proxy grep ...`.
- `gh ... --json`, `head -c`, `gh run view`, `gh run list` are never rewritten; that is correct (lossy or by design).

Refer to CLAUDE.md for full command reference.
