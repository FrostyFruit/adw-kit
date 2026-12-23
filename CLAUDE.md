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

Use the first matching tier. Unclear cases stay with the register owner.

1. **Explicit decision.** Draft for specific approval by the responsible maintainer before
   a new skill or capability, adoption in another business, a permissions,
   spend, publishing or trigger change, retirement or any status, health
   or maturity change. This applies even with no change to operating steps.
   Include the evidence needed for the decision.
2. **Amendment.** Draft all other operating changes for the responsible maintainer to
   approve individually or in a batch before recording them.
3. **Evidence only.** When neither approval rule applies and the operating
   contract is unchanged, record verified evidence and the reason without
   an approval draft. Only the authorised register process may refresh a
   stale checksum, after verifying identical underlying records. Evidence
   of a merge alone never proves a successful run.

A merge only establishes source history. Never infer deployment or execution
from a commit. Do not edit generated exports in isolation.
