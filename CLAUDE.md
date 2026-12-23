# Repository instructions

## Capability review

Read README.md and confirm the command, target repository, permissions and
side effects. Check the relevant entry in the authorised capability register.
If it is inaccessible, leave the handoff with the maintainer.

Review the full diff, including scripts, assets, triggers and supporting
paths. Follow the PR template for scope and required fields. Keep business
rules and all client evidence private. Obtain the responsible maintainer's
approval before merge if the merge itself activates a change that requires
approval. Record the post-merge owner for each applicable handoff.

On merge, verify the actual commit on the target branch and use the repository,
landed SHA and capability ID to check for an existing receipt. A revert
requires its own review. Keep local changes separate from merged changes.

### Register approval tiers

Apply these tiers only to capability or workflow changes. In the PR
template, use “Unrelated” for edits outside that scope. Stop for owner
review if uncertain. Check explicit decisions first.

- **Explicit decision.** Obtain specific approval from the responsible maintainer before
   a new skill or capability, adoption by another business, changes to
   permissions, spend, publishing, triggers, retirement, status, health
   or maturity. This takes precedence even if behaviour is unchanged.
- **Amendment.** Other changes to the operating contract require approval
   from the responsible maintainer individually or in a batch before recording them.
- **Evidence only.** For related edits that leave the operating contract
   unchanged and require no explicit decision, record the reason, verified
   evidence and post-merge owner without an approval draft. Only the
   authorised register process may refresh a stale checksum after checking
   that the underlying rows are identical.

A merge only establishes source history. Never infer deployment or execution
from a commit. Do not edit generated exports in isolation.
