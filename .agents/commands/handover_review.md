---
description: Review a worker agent's latest report
argument-hint: <name>
---
Find the highest-numbered ./prompts/$1.report.{i}.md and read it together with
its matching ./prompts/$1.prompt.{i}.md. If there is no report for the latest
prompt, stop and tell me.

Treat the report as a map, not as evidence. Check the actual changes with
`git diff <base commit>`, using the "Base commit:" line at the top of the prompt
file. This covers both committed and uncommitted work. Run the verification
commands from the prompt yourself.

Write your verdict to ./prompts/$1.review.{i}.md: approved or changes needed,
with specific findings tied to files and lines.

If changes are needed and {i} ≥ 1, say whether it's better for you to fix it
directly rather than doing another round, and wait for my answer before
continuing.

Otherwise, if changes are needed, write the next prompt by following the
instructions in ~/.claude/commands/handover_new.md, with $1 as the name and the
worker from the "Worker:" line of the prompt file as the worker model.
