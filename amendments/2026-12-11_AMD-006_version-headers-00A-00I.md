# AMD-006 — Version Headers for 00A–00I, and Adoption Records for AMD-004 and AMD-005

Status: PROPOSED (pull request, for the founder's review). Not adopted.
Proposed: 2026-12-11, by Claude (Opus 5.5) at James Hodges's direction (choice A after AMD-005: "add version headers to 00A–00I, with no change to any rule text").
Version (Rule J1): header-only change. No rule text changes, so no version number goes up (see Unintended risks).

## Why (the gap)
Rule J1 (00J) says every AGCL document must show a version number, adoption date and superseded version, and that "undated or unversioned documents are invalid." Controls 00A through 00I had none of these, so by 00J's own rule they were invalid on their face. 000, 00J, 00K, 00L and 00M already had headers.

Two headers were also stale: 000 still said AMD-004 was pending, and 00J still said AMD-005 was pending. Both were merged by the founder (pull request #11 on 2026-12-10, pull request #12 on 2026-12-11).

## Scope (Rule J4)
- Affected documents:
  - 00A, 00B, 00C, 00D, 00E, 00F, 00G, 00H, 00I: header lines added after Scope: `Version: 0.1`, `Date: 2026-05-03`, `Adopted: 2026-05-03 (... founder to confirm)`, `Supersedes: none`. 00G also notes its 2026-10-18 file rename (text unchanged, Git similarity 100%).
  - 000: header and XI Amendment Record now show AMD-004 adopted 2026-12-10, effective 2026-12-17.
  - 00J: header and XIII Amendment Record now show AMD-005 adopted 2026-12-11, effective 2026-12-18.
- No rule text is changed in any document.
- Intended effect: every adopted control passes Rule J1, and every amendment record matches what actually happened.
- Unintended risks:
  - (a) The 2026-05-03 adoption date comes from the repository's first commit (abe0239), not from a recorded adoption. Guard: each header says "founder to confirm." Correct the date before merging if it's wrong.
  - (b) Rule J2 says corrections require new versions. Adding a header is a record of the existing text, not a change to it, so the text stays at 0.1. If the founder reads J2 strictly, bump each to 0.2 instead.
  - (c) The adopted 000 and 00J dates use the pull request merge date as the adoption date, the same practice recorded for 000 Amendment 0.2 (pull request #3).

## Regulative Principles check (000 Rule S8)
- RP1–RP5: no power is granted, limited or moved. Not applicable. Pass.
- RP6 (remember): the change makes the record of every control complete and dated. Pass.

## Cascade impact (Rule J8)
- Authority: unchanged.
- Property rights: unchanged.
- Exit mechanics: unchanged.
- Debt obligations: unchanged.
- Downstream: none. 00K, 00L and 00M are marked Draft (not adopted); their headers are left as they are.

## Notice interval (Rule J6)
7 days after adoption. Because no rule text changes, the notice interval has no practical effect.

## Red team / blue team
- Red: "You backdated adoption to a commit date."
- Blue: the header says where the date came from and asks the founder to confirm it. Git history (Rule J2) shows the text was published on that date.
- Status: OPEN for the founder to confirm the 2026-05-03 date.
