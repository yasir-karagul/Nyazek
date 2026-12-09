# Security review — T-0064: Owner decisions on access, re-review
Date: 2026-12-09 · Reviewer agent: security-reviewer · Scope: uncommitted diff on branch `task/T-0064-access-decisions` limited to the T-0064 changes: `docs/prd/05-trust/admin-governance.md` §2.1 ("Notification delivery log" row), `docs/prd/02-commerce/notifications-messaging.md` (NTF-8), `docs/prd/09-information-architecture/pages-admin-growth-settings.md` (`AD-NOT-LOG`), `docs/prd/03-sellers/seller-dashboard.md` §3, `docs/adr/0007-decisions-from-the-ia-consistency-pass.md` (row 9 and Addendum), `docs/prd/00-governance/configuration-register.md` (regenerated). Checked against `admin-governance.md` RBAC-4, "Platform settings" row and §5; `notifications-messaging.md` §2 classes and NTF-5 to NTF-7; `checkout-orders.md` GST-1 to GST-4; `privacy-audit.md` DSR-1 to DSR-4. Other uncommitted files in the working tree belong to another task and were not reviewed. · Follows up: [2026-12-09-T-0064-access.md](2026-12-09-T-0064-access.md)

## Verdict
approve with findings

The major finding F-SEC-030 is resolved: the new row covers only the delivery log and refers notification settings to the unchanged "Platform settings" row, so the matrix again gives one answer per page. The minor findings F-SEC-031 to F-SEC-033 are resolved by the row wording and the new NTF-8. F-SEC-034 is only partly resolved: two passages in ADR-0007 still describe the decision as pending (F-SEC-037, minor). That does not block `done`.

### Status of earlier findings
| Finding | Status | Evidence |
|---|---|---|
| F-SEC-030 | resolved | `admin-governance.md` §2.1: the row is "Notification delivery log (`AD-NOT-LOG`; … notification settings are under 'Platform settings', promotional campaigns under 'Promotions, loyalty, ads')". The "Platform settings" row and §5 are unchanged. The ADR-0007 Addendum says `AD-SET-NOTIF` stays under "Platform settings" (Super Admin), which matches the row and §5. |
| F-SEC-031 | resolved | Super Admin cell is "R, resend"; no M on the row. |
| F-SEC-032 | resolved | NTF-8: Transactional class only; Security-class messages (OTPs, reset and verification links) are never resent; the resend goes to the account's current verified contact, not to the logged address; it needs a reason, is audited and is subject to NTF-7; at most `cfg:notifications.resend_max_per_message` (default 2) resends per original message. The key is in the configuration register (total 142). `AD-NOT-LOG` cites NTF-8 and requires a reason. Guests are covered because GST-3 creates an account with the verified phone. Content editing is not mentioned explicitly, but the page offers only "Resend" and NTF-6 builds messages from a template key, so no edit path exists. |
| F-SEC-033 | resolved | Row, NTF-8 and `AD-NOT-LOG` all say recipients are masked for every role and cannot be revealed. This is a narrower rule than RBAC-4's general reveal-with-reason and is stated where the page is specified. |
| F-SEC-034 | partly resolved, residual F-SEC-037 | `seller-dashboard.md` §3 now states the decision, and ADR-0007 row 9 points to the Addendum. The ADR header and row 16 were not updated (F-SEC-037). |
| F-SEC-035 | resolved | Addendum: "Data-subject access and erasure requests (DSR-1 to DSR-4) cover delivery records too." Confirming that the DSR export and erasure jobs include these records is still an architecture-time check. |
| F-SEC-036 | accepted (note) | No action was needed. |

## Findings
| ID | Severity | Location | Finding | Recommended fix |
|---|---|---|---|---|
| F-SEC-037 | minor | `docs/adr/0007-decisions-from-the-ia-consistency-pass.md` line 5 (header "Decided by") and row 16 | The fix for F-SEC-034 updated row 9 but not the other two places named in that finding's recommended fix. The header still says "Question 9 grants access and is reserved: it is not decided here (task T-0064) … wider access is also in T-0064". Row 16 still says "wider access (for example Manager on help and tickets) is reserved and part of T-0064". Neither points to the Addendum. **Failure scenario:** after T-0064 is `done`, a later task reads row 16 or the header and treats seller-staff access to KYC documents, appeals, referral and tickets as an open reserved question. It then asks again or proposes wider access, without knowing the owner confirmed Owner only on 2026-12-09. The Addendum is in the same file, which limits the risk, but the record contradicts itself. | Add "decided by the owner on 2026-12-09, see Addendum" to the header sentence and to row 16, and keep the original text as history, as was done for row 9. |

## Checks that passed
- Authorization: only the Super Admin and Support cells on the new row are non-empty. No role gains access beyond NTF-5 and the existing `AD-NOT-LOG` specification. `AD-NOT-CAMP` and `AD-SET-NOTIF` stay where they were.
- Seller-staff access stays Owner only; nothing is widened.
- Abuse: resend is limited per original message, needs a reason, is audited and goes only to the current verified contact, so a resend cannot be redirected to a stale or reassigned number.
- Personal data: no reveal on the log; message bodies with codes or links are still never shown.
- Authority: the owner's decision (reserved under ADR-0005 point 3.2) is quoted and dated in the Addendum. T-0064 is `in-review`.
- Secrets and personal data: none appear in the diff.
- Observation, not a finding: "counts against NTF-7" leaves open whether a resend inside the dedupe window of the original is blocked. Read literally, it blocks resending a failed message soon after it failed. The resend cap limits abuse whatever the answer is, so there is no security effect. The Notifications module specification should settle this.
- Observation, not a finding: the configuration register lists the owner of the `notifications` group, which includes the new abuse cap, as the Marketing Manager. Under `admin-governance.md` §5 the Super Admin edits it on `AD-SET-NOTIF`, and the owner role is only notified, so Marketing gains no edit right.

## Not reviewed
- No code exists (Phase 2). Enforcement of the resend limits, masking, audit entries and the matrix-generated authorization tests (§6) is a requirement for implementation tasks and could not be located.
- Uncommitted changes outside the T-0064 scope (`docs/design/`, `docs/prd/_tools/gen_design_briefs.py`, `design-system-ui-workflow.md`, `document-control.md`, and `MASTER_TASKS.md` beyond the T-0064 row).

## Disposition (added by the author, 2026-12-09)

| Finding | Disposition |
|---|---|
| F-SEC-037 | Fixed: ADR-0007 header and row 16 state the owner's decision of 2026-12-09 (see Addendum) |
