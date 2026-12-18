---
name: codex-tool-constraints
description: Mandatory constraints for Codex tool usage. Use for every task that reads or writes files or otherwise invokes tools; covers focused file reads and local edit caches organized by date.
---

# Codex Tool Constraints

Apply these constraints before invoking tools and throughout the task.

## File Reading

1. Read the smallest useful range, normally up to 80 lines per call. For a large file, locate the relevant section by searching for symbols or text unless you already know its location.
2. If that range would split related logic you need to understand together, extend the read to cover it. For example, read a function's error handling alongside the operation it protects, even if the function exceeds 80 lines.
3. Read a whole file only when you need all of it. If its size is unknown, check the line count or start with a targeted search. Avoid scanning a large file in consecutive chunks when a narrower search would suffice.

## File Writing

1. Edit target files directly when possible. When file modifications need scratch files, such as drafts, intermediate copies, patches, or helper scripts, store them in `<project-root>/.cache/<session-start-date>/`. Do not use `/tmp`, `/var/tmp`, `$TMPDIR`, or a project `tmp/` directory for these artifacts. Outside a project, use the session's starting working directory as the root.
2. Name `<session-start-date>` from the session's local startup date in `YYYY-MM-DD` format. Reuse that date directory throughout the session, including later turns and across midnight. Use the supplied session start time when available; otherwise capture the local date when first applying this skill and keep it fixed. Sessions started on the same day share the date directory; use distinct filenames to avoid overwriting another session's artifacts.
3. Keep cache artifacts out of version control.
