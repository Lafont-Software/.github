# Branch lifecycle policy

This policy applies to repositories in the Lafont Software Engineering organization.

## Rules

- main is the protected integration branch. Long-lived branches require an explicit owner-approved purpose.
- Every task branch must have one clear purpose linked to an issue, spike, decision, release or pull request.
- A branch with continuing work must have an open pull request no later than seven calendar days after branch creation.
- A branch whose purpose has ended must be deleted. This includes branches whose pull request was merged or closed, superseded work, abandoned experiments and branches with no remaining consumer.
- A branch older than seven days without an open pull request is a policy violation. The owner must either open the pull request immediately or delete the branch.
- A pull request must state the branch purpose, linked requirements, test evidence and the expected merge or deletion outcome.
- Branches are not used as permanent storage for notes, backups or alternate versions. Durable information belongs on main after review.

## Review and protection

Repository settings must require pull requests for main, passing required checks and at least one human approval from someone independent of the code push under review. The last person who pushed the reviewed code cannot provide the required approval. Stale approvals must be dismissed when the code changes, and agents cannot bypass review or required checks.

After a pull request is merged or closed, delete its branch promptly. If a branch must remain open after a closed pull request, create a replacement pull request within seven days and document the reason.

## Audit

Review all non-default branches during repository maintenance. For every branch, record its purpose, creation date, open pull request and planned deletion. Remove branches with no current purpose. Do not delete main or an explicitly approved long-lived branch.
