# Review Policy

Who reviews which decisions, and whether the review **blocks** the merge or comes **after** it.

## Default

- Every agent decision: @<reviewer> reviews it, blocking.

## Merging

- A person merges, once the PR's decisions have their blocking reviews and the checks pass. Agents don't merge.

## Per repo

<!-- e.g. "### repo/billing" then "- One-way doors: @lead reviews, blocking." -->
