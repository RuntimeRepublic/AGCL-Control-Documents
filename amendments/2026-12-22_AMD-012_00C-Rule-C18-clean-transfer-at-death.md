# AMD-012 — 00C Rule C18: Clean Transfer at Death

Status: PROPOSED 2026-12-22. Not adopted. The founder asked for this proposal in chat ("yes" to opening it as a draft pull request); it is adopted only when the founder merges it after review.
Proposed: 2026-12-22, by Claude (Opus 5.5) at James Hodges's direction.
Version (Rule J1): 00C would move from 0.2 to 0.3 when a later pull request applies the rule text. This pull request adds the amendment record only; no control document changes yet.
Notice interval (Rule J6): 7 days after adoption.

## Why (the gap)
Rule C10 (Inheritance Guarantee) says individually owned property is fully inheritable, beneficiaries must be named, and escheat without consent is prohibited. It does not say how property passes. Today in Kansas, a home almost always passes through a court case:
- With no will, Kansas law chooses the heirs (K.S.A. 59-504). With a spouse and children, half goes to the spouse and half to the children.
- The no-court affidavit is limited to estates of $75,000 or less, and to personal property only, never a house (K.S.A. 59-1507b).
- Lawyer fees are set case by case as "reasonable" (K.S.A. 59-1717).
- In Sedgwick County the case goes to the Probate Department of the District Court of the Eighteenth Judicial District (local Rule 100). That court is part of the State of Kansas Judicial Branch.

The founder's position (2026-12-22): "Bad due process is a kind of tax." Court cost and delay at death take property from a family at its most vulnerable time. The AGCL "clean economy" should make this clean by law.

## Proposed rule text (to be added to 00C, Section VIII, after Rule C10)

Rule C18 — Clean Transfer at Death
Property passes at death without a court case unless someone contests it.

1. Named beneficiaries, free. Every owner may name beneficiaries for every titled asset in one free public registry. Naming or changing a beneficiary costs nothing.
2. No court for a named transfer. At death, property with a named beneficiary passes on proof of death. The only charge is the actual cost of recording the new title (Rule C15).
3. No court for a default transfer. If no beneficiary is named, the statutory order of heirs applies by sworn affidavit, at any value, real estate included.
4. Court only on a written contest. A court hears the transfer only if a named heir or a creditor files a written contest within 90 days of death. A contested case must close within 180 days of filing.
5. Fees at cost. Court and recording fees may not exceed the cost of the service (Rule C15). Lawyer fees in a contested case are itemized and public.
6. Minors keep their share. A minor's share goes into that child's own partitioned account (Rule C9) and is paid out at age 18, with no yearly court fees.
7. No escheat without consent (Rule C10).
8. Remedy. A transfer delayed past these deadlines entitles the heirs to restitution with interest (Rule I6). No official may waive it (Rule I8).

## Scope (Rule J4)
- Affected document: 00C — Property Rights and Pooling Control.
- Sections altered (in a later apply pull request): Header (0.3), Section VIII (new Rule C18), Amendment Record.
- No existing rule text is changed.
- Intended effect: property passes to heirs with no court case, fee or delay unless someone contests.
- Unintended risks:
  (a) Creditors lose their claim process. Guard: creditors may contest in writing within 90 days (item 4). Needs legal review.
  (b) Fraudulent affidavits. Guard: a sworn affidavit carries perjury penalties; any heir may contest. Needs legal review.
  (c) Federal law (for example, federal tax liens and retirement plan rules) still applies to the assets it governs. This rule governs only what the AGCL can govern.

## Regulative Principles check (000 Rule S8)
- RP1: narrows government power over private transfers; creates no new power except a free registry. Pass.
- RP2: the meaning of C10 is kept and given a working process. Pass.
- RP3 (no elite capture): removes fee-based gatekeeping between a family and its property. Pass.
- RP4: applies to every estate alike, at any value. Pass.
- RP5: honors the owner's own naming of beneficiaries (consent). Pass.
- RP6: recorded in the open. Pass.

## Control check
| Control | Rule | Result |
|---|---|---|
| 00C | C1 ownership declarations include inheritance rules | Pass: the registry is the declaration |
| 00C | C2 individual title by default | Pass |
| 00C | C9 partitioned accounts | Pass: minors' shares are partitioned |
| 00C | C10 inheritance guarantee | Pass: builds directly on C10 |
| 00C | C15 a fee is not a tax in disguise | Pass: fees at cost |
| 00G | public ledger | Pass: the registry is public; check privacy of beneficiary names before apply |
| 00H | constitutional compatibility | CHECK: creditors and contesting heirs must keep notice and a hearing. Lawyer review needed before apply. |
| 00I | I6 restitution, I8 no waiver | Pass |

## Cascade impact (Rule J8)
- Authority: narrows it.
- Property rights: strengthened; transfer at death becomes a right with a deadline.
- Exit mechanics: unchanged (00D).
- Debt obligations: unchanged (00E).
- Downstream: BlueprintLiberty.com "How to Train Your AI" page, Property Security bar, State card ("Due-process cost" line, Clean arrow).

## Open questions before apply
1. Where the registry lives: Register of Deeds, Secretary of State, or a state ledger under 00G.
2. How creditors are paid from named transfers.
3. Who holds a minor's account until 18: a parent, a named trustee, or the state as custodian only (Rule C9).
4. Current Kansas law on minors who inherit (conservatorship): not yet checked.

## Red team / blue team
- Red: "Probate protects families from fraud and creditors from being cheated."
- Blue: The contest window keeps that protection for the cases that need it. Uncontested families, the large majority, should not pay a court to receive what is already theirs.
