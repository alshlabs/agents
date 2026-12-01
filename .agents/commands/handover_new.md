---
description: Write a handover prompt for a worker agent
argument-hint: <name> [worker-model]
---
I'm handing implementation of the current task to a worker agent: $2
(if blank, assume DeepSeek v4.1 Flash). It's a smaller, faster model, so be
explicit. You will review its work afterwards.

If `git status` shows uncommitted changes, stop and tell me, so I can commit
them first and the review diff only contains the worker's changes.

Create ./prompts/ if it doesn't exist. Look in ./prompts/ for files named
$1.prompt.*.md and use the next unused number as {i}, starting at 0.

Write a self-contained prompt at ./prompts/$1.prompt.{i}.md. Assume the worker
has no access to this conversation. Start the file with these two lines:

Worker: <worker model>
Base commit: <output of `git rev-parse HEAD`>

Then include:
- Goal and relevant context
- Exact file paths to read and modify
- Constraints and out-of-scope areas (files not to touch, no new dependencies, etc.)
- Acceptance criteria and the exact commands that must pass
- If {i} > 0: tell it to first read the earlier ./prompts/$1.prompt.*.md,
  ./prompts/$1.report.*.md and ./prompts/$1.review.*.md files
- An instruction to write questions in the report rather than guess

Tell it to write its report at ./prompts/$1.report.{i}.md with these sections:
Files changed · Deviations from plan (and why) · Assumptions ·
Verification (commands run + actual output) · Not done / known issues · Open questions

When you're done, tell me the path of the prompt file.
