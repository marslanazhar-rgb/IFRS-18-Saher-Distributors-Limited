# Session handoff: IFRS 18 assignment for Saher Distributors Limited

*Paste this into a new chat with the repo folder connected. Last updated December 2026, after paper draft 5.*

## What is required

The assignment is ICAP "Agentic AI for Business", Graded Assignment 1 (IFRS 18 transition), for the fictional Saher Distributors Limited (30 June year end, PSX-listed). The full brief is in `Assignment details.pdf`; Saher's figures are on pp. 5–7 only.

There are three outputs, made in order. Each one starts only after the one before it is finished and committed:

| # | Output | Reader | Format and length |
|---|---|---|---|
| 1 | Paper on what IFRS 18 changes for Saher | CFO | `paper/ifrs18-paper.md`, 2,000–3,000 words excluding tables and references. Convert to .docx only when the user says the Markdown is final. |
| 2 | Manual: a step-by-step transition guide | Finance team | Markdown, 3,000–4,500 words, then .docx |
| 3 | Deck: an audit committee briefing for a 20-minute meeting | Audit committee | .pptx, 12–18 slides, built from the final paper and manual |

**The grading is about how the user works with AI, not just the content.** For each output it needs:

- the user's own four-part brief, written before drafting starts (Outcome with a yes-or-no "Done when", Context, Format, Constraints, pass-or-fail checks, and 3–5 graded areas);
- rounds of grading towards 9.5/10, with evidence for each grade and pushback from the user;
- an independent ChatGPT review (paper and manual), with a response to each finding;
- commits in GitHub Desktop after each round, which the user makes; Claude does not commit;
- pinpoint citations;
- share links for every chat.

**Standing rules from the paper brief, which also apply to the next outputs:**

- Every statement about IFRS 18, IAS 7, SECP or ICAP must cite a source the user can open, to a paragraph or page. Never invent a source, quote, S.R.O. number or paragraph number.
- Use only Saher's own figures. Any extra figure must be labelled "illustrative" and the user told.
- No blogs, social media or AI answers as sources.
- Sources in order of authority:
  1. IFRS 18 itself, including the amended IAS 7;
  2. SECP S.R.O. 2444(I)/2025 and ICAP's Reports of the Boards 2025;
  3. audit-firm guidance, as a secondary source only.
- Ask the user before:
  - any classification that the standard leaves to judgement or to an accounting policy choice;
  - any assumption about the loan agreement;
  - relying on any source that is not on that list.
- After each draft, run the pass-or-fail checks, grade each area with evidence, then **stop and wait** for the user.

**Decisions the user has already made for the paper:**

- Expenses are presented by function, with a by-nature note.
- WPPF and WWF (70) go in operating, labelled as judgement.
- Show both covenant cases, and recommend confirming the EBITDA definition with the lender.
- The tax rate is 450 ÷ 1,510 = 29.8%, labelled as an approximation.
- Anything that needs the Basis for Conclusions goes on the "Could not verify" list, because a free IFRS account doesn't include it.
- `sources/` is gitignored; cite URLs instead.

## What has been done

- **Paper, drafts 1–5**, in `paper/ifrs18-paper.md`. The user's brief was given before draft 1.
  - **Draft 2:** quotes checked against the PDF, exact paragraph citations, the cash flow effect added, and a one-page summary.
  - **Draft 3:** IAS 7 cited from ifrs.org, a Source column in the 3.1 table, and the B119 and exchange-loss text.
  - **Draft 4:** fixed an error on B67. The standard does not allow an exchange difference to be split between categories.
  - **Draft 5:** responded to the ChatGPT review. The response table is in the chat transcript. Draft 5 adds:
    - para. 83(b)(ii) and B84(b), with the IFRIC agenda decision of April 2026 on expenses by nature;
    - why the effective-rate method is a reasonable pro rata allocation under B141, and how sensitive it is;
    - the IFRIC agenda decision of December 2026 on public communications for MPMs, applied to the lender's compliance pack as a labelled judgement;
    - the IAS 36 add-back needed in the Option B EBITDA definition;
    - could-not-verify items 14–16. Item 14 records that ICAP's site has no WPPF/WWF guidance.
- **Key Saher results in the paper:**
  - IFRS 18 operating profit: 1,845 − 140 − 40 = 1,665.
  - Profit before financing and income taxes 1,920; profit before tax 1,510; profit for the year 1,060.
  - EBITDA: Option A 2,145 (an MPM) or Option B 1,965 (not an MPM, under para. 118(b)). The paper recommends Option B.
  - Covenant cover (minimum 4× finance costs of 410, so 1,640): 5.23× or 4.79×.
  - Adjusted profit after tax ≈ 1,039.
  - Operating cash flow +220.
  - Dates: the first IFRS 18 year ends 30 June 2028; the comparative year ends 30 June 2027; the first IFRS 18 quarter ends 30 September 2027.
- **Sources verified first-hand:**
  - IFRS 18 PDF (in `sources/`) and the online standard on ifrs.org;
  - IAS 7 as amended, on ifrs.org;
  - SECP S.R.O. 2444(I)/2025, on secp.gov.pk;
  - ICAP Reports of the Boards 2025, pp. 162–163;
  - the two IFRIC 2026 agenda decisions;
  - EY's guide, as a secondary source only.

## Latest grades

Paper draft 5, self-graded after the ChatGPT review:

| Area | Grade | Note |
|---|---|---|
| Accuracy | 9.5 | All new rules were read on ifrs.org. The directors' report and lender-pack points are labelled judgements. |
| Application to Saher | 9.5 | Every rule ends with what it means for Saher, using Saher's numbers. |
| Citations and sources | 9.5 | Mostly primary sources; EY is secondary only. |
| Usefulness to the CFO | 9.5 | One-page summary and dated decisions. |
| Clarity | 9.5 | Section 3.3 is now dense, the likeliest point of pushback. |

All eight pass-or-fail checks pass. Check 7 (word count) is only a hand estimate of about 2,800, because PowerShell is blocked by group policy on this machine.

## What is left

1. **Paper:**
   - Confirm the word count in Word. It must be 2,000–3,000.
   - Commit draft 5 in GitHub Desktop.
   - Decide whether the user challenges any final grade.
   - Once the user says the Markdown is final, convert it to `paper/ifrs18-paper.docx`.
2. **Manual:**
   - The user writes their four-part brief. Context must name the final paper as a file the manual has to agree with.
   - Then: draft, checks and grades, rounds of improvement, a ChatGPT review and response, final grades, and commits.
3. **Deck:**
   - The user writes their four-part brief, built from the final paper and manual.
   - Then a 12–18 slide .pptx for a 20-minute audit committee meeting, with the same cycle of checks, grades and commits. The brief's deck instructions don't call for a ChatGPT review; check the brief to confirm.
4. **Submission:** share links ("Anyone with the link") for every chat, and the repo with its commit history. This work ran in the Claude desktop Code tab, so check that its sharing meets the brief.

**Open items for Saher**, from the paper's "Could not verify" list:
- the covenant's EBITDA definition;
- whether the supplier payable bears interest;
- the split of D&A, employee benefits and write-downs by function line;
- the actual tax on the vehicle gain;
- Saher's total operating cash flow;
- whether the lender pack is confidential.

**Tooling notes:**
- PowerShell is blocked, so word counts must be done by hand or in Word.
- The Read tool can't render PDF pages, because poppler is missing. Read IFRS paragraphs in the online standard on ifrs.org instead: the user is signed in to their free IFRS account in Chrome. Use the STANDARD tab and "Expand All".

## Where the documents are

The repo root is `D:\Class Assignment\Saher Limited\IFRS-18-Saher-Distributors-Limited\`.

| File | What it is |
|---|---|
| `Assignment details.pdf` | The assignment brief. Saher's figures are on pp. 5–7. |
| `paper/ifrs18-paper.md` | The paper, draft 5 (current) |
| `sources/` | The IFRS 18 PDF and other downloads. Gitignored; cite URLs, not these files. |
| `.gitignore` | Ignores `sources/` |
| `README.md` | Repo readme |
| `handoff.md` | This file |

| Source | URL |
|---|---|
| IFRS 18 | https://www.ifrs.org/issued-standards/list-of-standards/ifrs-18-presentation-and-disclosure-in-financial-statements/ |
| IAS 7 | https://www.ifrs.org/issued-standards/list-of-standards/ias-7-statement-of-cash-flows/ |
| SECP S.R.O. 2444(I)/2025 | https://www.secp.gov.pk/document/sro-2444-of-2025-adoption-of-ifrs-18-and-ifrs-19/ |
| ICAP Reports of the Boards 2025 | https://icap.org.pk/view/?add=per/icap/annualreports/&file=Reports-of-the-Boards-2025.pdf |
| IFRIC agenda decision, April 2026: expenses by nature | https://www.ifrs.org/content/dam/ifrs/supporting-implementation/agenda-decisions/2026/scope-of-the-requirement-to-disclose-expenses-by-nature-apr-26.pdf |
| IFRIC agenda decision, December 2026: MPM public communications | https://www.ifrs.org/content/dam/ifrs/supporting-implementation/agenda-decisions/2026/mpms-public-communications-ifrs-18.pdf |
| EY, Applying IFRS 18 (secondary) | https://www.ey.com/content/dam/ey-unified-site/ey-com/en-gl/technical/ifrs-technical-resources/documents/ey-gl-ifrs-apply-ifrs-18-updated-v2-04-2026.pdf |
