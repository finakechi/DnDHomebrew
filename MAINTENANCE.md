# Maintenance

[Resume work](PROJECT_STATUS.md) · [All projects](PROJECT_INDEX.md) · [Governance](GOVERNANCE.md)

Run these checks during project work or a requested review. No automatic sync runs.

## Start a session

1. Read [AGENTS.md](AGENTS.md), the index and the project’s STATUS.md. Open CURRENT_DESIGN.md and the linked rules. Check DECISIONS.md, HISTORY.md and OPEN_QUESTIONS.md.
2. Compare the folders with the index, commits, all branches and open **and closed** pull requests. Look for older names, variants, omitted briefs and files unique to a branch. Record the head of each branch you inspect.
3. Check external projects at their active branch or pull request. Verify Drive identities, permissions and checksums through the connected account. Keep sharing and file IDs intact.
4. Check accessible original decisions against the records. Treat prompts as historical evidence. Log competing sources, scope, risk and the evidence needed in the [conflict register](audit/CONFLICT_REGISTER.md). Continue unrelated work.

## Progress and approval

| Progress | Use it when |
|---|---|
| Finished | Evidence shows the stated work is complete. Link the result. |
| In progress | A draft, test or review is underway. |
| Paused | The work was set aside and can resume. |
| Blocked | A specific missing input prevents the next step. |
| Unclear | Available evidence can’t establish progress. Say what’s unverified. |

Track [design state](GOVERNANCE.md#design-states) separately. Approved applies only within its recorded scope. Working, Proposed, Experimental, Superseded and Archived describe the version or decision. A finished report alone cannot establish a finished design.

## Refresh the handoff

1. Record the decision, date, evidence and scope. Update only authorized rules. Keep one complete source per version and preserve alternatives. Ask before changing rules, choosing disputed versions, moving or deleting sources, merging or deleting branches, or rewriting history.
2. Append the change to HISTORY.md. Update DECISIONS.md, CURRENT_DESIGN.md, OPEN_QUESTIONS.md, asset links and observations where affected. Keep supplied originals and rendition hashes distinct.
3. In STATUS.md, refresh **Last step** from the latest meaningful design, review or recovery event. Link the exact file, section, result or commit. Use the event date or label it unverified. Keep maintenance dates separate. A recovery date cannot date an undated draft.
4. Replace **Resume here** with one concrete action and a link that opens where the work starts. For Finished, link the verified result. For Blocked, identify the missing input and where to find it. If no working file exists, label the gap and link the closest verified brief.
5. Mirror that summary in [All projects](PROJECT_INDEX.md). Include searchable terms, progress, design state, status and direct working file. Group variants, link unique branch work from main and retain paused, finished and external entries. Refresh [Resume work](PROJECT_STATUS.md) for priorities and blockers. Keep older work visible.
6. Apply relevant documentation fixes on each affected branch independently. Keep branch-only mechanics on their own branch. Recheck both directions when a branch or external reference changes.

## Verify and publish

- Start at README on each branch. Follow **All projects**, then open each status and each available working file directly. Test section links, cross-branch links and fallbacks. Check phone-width layouts, descriptive labels and meaningful dates.
- Compare summaries with the actual rules. Check for duplicate masters, old “current” labels, missed decisions and outdated recovery instructions. Check the [manifest](audit/PRESERVATION_MANIFEST.json) and verify archived source bytes. Preserve broken historical citation text and document limits separately.
- Review the diff for rule changes, private details, unrelated changes and broken links. Check the [instructions master](CHATGPT_PROJECT_INSTRUCTIONS.md) against the workflow. Updating it does not change project settings.
- Recheck live branch heads. If a head moved, review the changes and rebuild against that head. Use one parent per branch and an expected-head guard. Never force the update. Commit coherent changes, then verify the published heads, trees, links and files. Supply a patch for any unpublished changes.

## Open recovery work

[Amadeus](subprojects/amadeus-tresendar/STATUS.md) needs the original monster response. [Veteran A/A.1](audit/CONFLICT_REGISTER.md#veteran-evidence) needs the actual draft wording only if that experiment resumes. Skip the completed Revision 2 and [writing block](audit/ACCESS_AND_RECOVERY.md#writing-blocks) searches.

Keep the structure usable while evidence is missing. Every project needs a status, source or recovery pointer, decision evidence, history, open questions and asset record. The [verification report](audit/VERIFICATION_REPORT.md) records the checks and limits.
