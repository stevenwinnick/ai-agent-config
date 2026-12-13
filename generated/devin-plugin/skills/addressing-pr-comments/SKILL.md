---
name: addressing-pr-comments
description: Addresses feedback on a pull request. Use when the user wants to address, fix, or respond to PR comments.
metadata:
  devin: true
---

# Address PR Comments

When addressing pull request review comments, use whatever PR or GitHub tools are available in your environment (built-in git/PR tools, `gh`, etc.) to inspect, reply to, and resolve comments.

## Workflow

1. Identify the pull request from the current branch, a PR URL/number, or specific comment URLs. If no PR is found, stop and inform the user.
2. Fetch unresolved comments (line-level, review-level, and conversation comments). When specific comment URLs were provided, scope to only those comments; otherwise ignore threads that are already resolved or already answered by an agent with no reviewer follow-up, unless asked to review everything.
3. For each comment that needs attention:
   - Read enough surrounding code and the full comment thread for context
   - Decide what the comment asks for: a concrete change, a question, a suggestion to weigh, or an observation
   - Make the change if warranted. If you disagree with a suggestion or there are meaningful trade-offs, explain why instead of applying it silently
   - Reply concisely and specifically on GitHub: state what you did (or why you didn't) without restating the reviewer's comment
   - Resolve the thread only when it is unambiguously done (see below)
4. Commit your changes with a descriptive message, push to the remote branch, and update the pull request description if needed.
5. Report what was addressed (including which threads were resolved), what was replied to and left open, what was skipped, and the PR link.

## When to Resolve a Thread

Only line-level review comments have resolvable threads. Resolve when the feedback is fully handled and a human reviewer is unlikely to need to revisit it:

- A concrete, mechanical change made exactly as asked (rename, remove, typo, formatting, extract a constant)
- A direct question answered definitively, with no decision left open
- A suggestion applied in full with no meaningful trade-off

Leave the thread open (reply, but do not resolve) when a human reviewer would still benefit from looking:

- You disagreed, pushed back, or proposed an alternative
- You only partially addressed it, deferred it, or filed a follow-up instead
- It raises a design, architecture, scope, or judgment question
- The reviewer asked to confirm the result themselves, or it is a non-actionable observation
- You are unsure whether the reviewer would consider it settled

When in doubt, leave the thread open. If a comment is unclear, skip it (do not reply or resolve) and flag it to Steven rather than guessing.
