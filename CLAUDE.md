# Repository instructions

## Capability review

Read README.md and confirm the command, target repository, permissions and
side effects. Check the relevant entry in the authorised capability register.
If it is inaccessible, leave the handoff with the maintainer.

Review the full diff, including scripts, assets, triggers and supporting
paths. Record the outcome, operating impact, evidence, limits, owner and
a second use case with an acceptance test. Keep sensitive context private.
On merge, verify the actual commit on the target branch and use the repository,
landed SHA and capability ID to check for an existing receipt. A revert
requires its own review. Keep local changes separate from merged changes.

### Register approval tiers

- Automatic evidence only. Record verified source changes without an
  approval draft. Only the authorised register process may refresh a stale
  checksum after verifying the underlying records have not changed.
- Changed behaviour. Draft the change for the register owner. Apply it once
  the responsible maintainer approves the specific summary or batch.
- Explicit decision. Hold new capabilities, adoption elsewhere, permissions,
  spend, publishing, retirement and status changes for approval and proof.

A merge only establishes source history. Never infer deployment or execution
from a commit. Do not edit generated exports in isolation.
