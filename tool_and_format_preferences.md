---
name: Tool and format preferences
description: Claude's tool selection and formatting behavior
type: feedback
---

**Use `mgrep` instead of `grep` for better semantic search**

**Why:** Better semantic matching than regex-only grep.

**How to apply:** When searching code for keywords/patterns/concepts, reach for mgrep first.

---

**Do NOT automatically format any file without user's explicit demand**

**Why:** Auto-formatting can hide intentional code style, introduce unwanted changes, and make diffs harder to review.

**How to apply:** Only format files if the user explicitly asks (e.g., "format this", "run prettier", "autoformat"). Never include formatting as a side effect of other work. Preserve existing style.
