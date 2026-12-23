## Change and verification

Summarise the change, safe test results and any limits. Keep business rules,
client data, all client evidence and private details in the authorised private
handoff. Never put credentials in either location.

## Capability review

Check the whole diff, including supporting files, scripts, assets, triggers
and instructions. If the scope is unclear, stop and ask the register owner.
Apply the first matching rule below.

1. **Explicit decision.** For a new skill or capability, adoption by another
   business, changes to permissions, spend, publishing, triggers, retirement,
   status, health or maturity, obtain specific approval from the responsible maintainer before
   the action, even if operating steps stay the same. If merging activates
   the change, obtain approval before merge. Hold until it is recorded.
2. **Unrelated.** If the diff does not touch a capability, skill, workflow
   or any supporting file, give a short reason and stop this review here.
   No capability ID, receipt or approval draft is required.
3. **Amendment.** For any other change to how a capability works, submit an
   individual or batch draft for approval by the responsible maintainer before updating the
   operating instructions. Obtain approval before merge if merging activates
   the operating change.
4. **Evidence only.** For a change to a capability or supporting file with
   unchanged behaviour and no explicit decision, record the ID or path, why
   behaviour is unchanged, safe verification summary and post-merge owner.
   No approval draft is needed.

For rules 1 and 3 include the ID or proposed capability, outcome, primary and
supporting paths, tier, changes to inputs, outputs, checks, permissions and
recovery, verification limits and post-merge owner. Assess reuse, what stays
local and a second use case with an acceptance test. Put private fields only
in the authorised handoff.

For applicable changes, verify the final diff and landed SHA after merge.
Check for an existing receipt before recording evidence. A merge cannot
grant approval for operating changes, release or wider access.
