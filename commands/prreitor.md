---
description: Senior+QA review of GitHub PRs with comments posted on each PR. Explicit invocation — may squash-merge your own PR if the review is perfectly clean and CI is green.
argument-hint: "[PR numbers, URLs, or owner/repo#N — empty means: my open PRs]"
---

Invoke the `prreitor` skill now for: $ARGUMENTS

Explicit-invocation: true — this slash command counts as explicit `/prreitor`
invocation for the skill's merge rule (merge only if the review is perfectly
clean and every gate passes; see the skill).

If no arguments were given, review the user's open PRs (authored by the user
or review-requested) in the current repository, per the skill's discovery mode.
