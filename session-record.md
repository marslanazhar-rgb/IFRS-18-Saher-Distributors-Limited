# Session record: IFRS 18 assignment for Saher Distributors Limited

**Course:** ICAP, Agentic AI for Business, Graded Assignment 1
**Session:** Claude desktop app, Code tab, 15–16 December 2026
**Outputs:** a paper for the CFO, a transition manual for the finance team, and a deck for the audit committee

*This is a readable record of the chat, written by Claude from its knowledge of the session. It follows the conversation in order. The user's short messages are quoted exactly. The long briefs and the ChatGPT reviews are summarised. Claude's replies are summarised rather than reproduced word for word. The complete raw record is in the app's export of the session.*

---

## 1. Getting started

**User:** "I am trying to build a deck consisting of 3 documents"

**Claude:** Read `Assignment details.pdf` and set out the three outputs, in the required order:

| # | Output | Reader | Length | Format |
|---|---|---|---|---|
| 1 | Paper on what IFRS 18 changes for Saher | CFO | 2,000–3,000 words | Markdown drafts, then .docx |
| 2 | Step-by-step transition manual | Finance team | 3,000–4,500 words | Markdown drafts, then .docx |
| 3 | Briefing deck | Audit committee | 12–18 slides, 20 minutes | .pptx |

Claude explained that the grading is mainly about how the user works with AI:
- a four-part brief, in the user's own words, before each output;
- rounds of grading towards 9.5 out of 10, with the user pushing back;
- an independent ChatGPT review;
- commits in GitHub Desktop after each round;
- pinpoint citations.

Claude also flagged that the assignment expects a normal chat with a share link, while this session was in the Code tab. Claude did not write the brief for the user.

---

## 2. Output 1: the paper for the CFO

### 2.1 The brief

The user pasted a four-part brief for `paper/ifrs18-paper.md`:
- **Outcome:** the CFO should know when IFRS 18 applies, what Saher's profit or loss statement will look like, the effect on EBITDA, the covenant and investor briefings, and which decisions to take.
- **Context:** the reader is a qualified CFO. Sources rank in this order: the standard, then the SECP S.R.O. and ICAP, then audit-firm guidance as a secondary source only.
- **Format:** 2,000–3,000 words, an executive summary, a restated profit or loss table, and a reconciliation of operating profit from 1,845 to the IFRS 18 figure.
- **Constraints:** pinpoint citations for every claim about the standards; Saher's figures only; no blogs or AI sources; ask about judgements, loan-agreement assumptions and new sources.
- **Checks and grading:** eight pass-or-fail checks, and five graded areas (Accuracy, Application to Saher, Citations and sources, Usefulness to the CFO, Clarity).

### 2.2 Claude's questions and the user's answers

Claude asked six questions before writing, each with a proposal. The user replied:

> "1. Agreed. I have downloaded IFRS 18 into sources/ now. Add sources/ to .gitignore and cite the URLs. Also use SECP S.R.O. 2444(I)/2025 from SECP's site as the primary source for the effective date. 2. Yes, use pages 5–7 of the PDF only. 3. Agreed: by function, with the by-nature note. 4. Agreed: operating, labelled as judgement. 5. Agreed: show both cases and recommend confirming with the lender. 6. Don't just assume 30%. Saher's effective rate from its own figures is 450 / 1,510 = 29.8%. Use that, show the working, and label it as an approximation. The Basis for Conclusions isn't available on a free IFRS account, so cite only the standard's paragraphs and put anything that needs the BC under could-not-verify"

The key results that were agreed:

| Item | Result |
|---|---|
| First IFRS 18 year | Year ending 30 June 2028 |
| Comparative year to restate | FY2027 (1 July 2026 to 30 June 2027) |
| Operating profit | 1,845 → 1,665 (investment income of 180 moves to investing) |
| Profit before tax / profit for the year | 1,510 / 1,060, unchanged |
| EBITDA | Option A 2,145 (an MPM) or Option B 1,965 (the para. 118(b) subtotal) |
| Covenant cover (minimum 4×) | 5.23× or 4.79× |
| Tax approximation | 29.8% = 450 ÷ 1,510 |

### 2.3 Draft 1

Claude read S.R.O. 2444(I)/2025 on SECP's own site, using the in-app browser, and wrote draft 1. Grades:

| Accuracy | Application | Citations | Usefulness | Clarity |
|---|---|---|---|---|
| 9.0 | 9.0 | 8.5 | 9.0 | 8.5 |

**User:** "I ahve activated claude in chrome as well"

**Claude:** Explained that Chrome could be used to cite IAS 7 directly from ifrs.org in the next round.

### 2.4 Draft 2

The user asked Claude to:
- re-check paras. 24, B60(a) and B141 word for word;
- get the IAS 7 text if possible;
- replace citation ranges with exact paragraphs;
- add the operating cash flow effect;
- cut the summary to one page and remove repetition.

Claude found that draft 1 had misstated para. 24 and corrected it. It also added the +220 cash flow effect and exact citations. Grades: 9.5 / 9.5 / 9.0 / 9.5 / 9.0.

### 2.5 Draft 3

The user asked Claude to cite IAS 7 itself from ifrs.org, move the section 3.1 citations into a Source column, and add about 200 words. Claude cited IAS 7 paras. 33A, 34A–34D and 64 from the online standard, using Chrome. Its grades: 9.5 in every area.

### 2.6 Draft 4: an honest re-grade

**User:** "Before I accept 9.5 on Accuracy, re-open B67 and B68 in the PDF and quote them to confirm the new sentences. Also turn the long exchange-loss bullet into a short paragraph. Then re-grade honestly, and if anything drops below 9.5, say so."

Claude found that one draft 3 sentence contradicted para. B67, and re-graded draft 3 as it stood:

| Area | Draft 3 as graded | Draft 3 on re-check | Draft 4 |
|---|---|---|---|
| Accuracy | 9.5 | 8.5 | 9.5 |
| Citations | 9.5 | 9.0 | 9.5 |
| Clarity | 9.5 | 9.0 | 9.5 |

Claude fixed the error and rewrote the exchange-loss point as a five-step paragraph.

### 2.7 Draft 5: the ChatGPT review

The user pasted ChatGPT's independent review and asked Claude to fix or reject each finding in a table. The user also asked Claude to verify the IFRIC 2026 points and any ICAP guidance on WPPF and WWF, and to keep the paper under 3,000 words.

Claude did the following:
- read two IFRIC 2026 agenda decisions on ifrs.org (on the scope of para. 83, and on public communications under B119);
- added para. 83(b)(ii) and the reasoning for the B141 tax method;
- added the IAS 36 add-back point for Option B;
- searched icap.org.pk and found no guidance on WPPF or WWF, so put that on the could-not-verify list.

Grades: 9.5 in every area, and all eight checks passed.

### 2.8 Handoff and finalising

**User:** "Write a session handoff summary that I can paste into a new chat. Use five headings: What is required, What has been done, Latest grades, What is left, and Where the documents are. save it as handoff.md in the repo"

Claude wrote `handoff.md`.

**User:** "Good morning. First confirm the final grades after last night's ChatGPT fixes. Then convert paper/ifrs18-paper.md to paper/ifrs18-paper.docx, keeping the headings and tables, and tell me the word count."

Claude confirmed the grades and gave an exact word count of 2,895. Group policy blocked the shell, so Claude could not convert the file. It wrote an HTML copy for the user to save as .docx in Word.

**User:** ""Status: Draft 5, for discussion" to "Final""

Claude changed the status to Final. The word count became 2,893.

---

## 3. Output 2: the transition manual

### 3.1 The brief

The user pasted a four-part brief for `manual/ifrs18-manual.md`:
- **Format:** nine required sections:
  1. How to use
  2. Timetable
  3. Mapping table
  4. Restatement steps
  5. New notes
  6. Cash flow
  7. IAS 34 quarterly changes
  8. Checklist
  9. Glossary
- **Length:** 3,000–4,500 words.
- **Constraints:** the manual must agree with the final paper on every figure, date and term.
- **Checks and grading:** eight checks, and five graded areas (Accuracy, Consistency with the paper, Usability, Citations and sources, Completeness).

### 3.2 Claude's questions

Claude asked six questions:
1. Use the FY2026 figures as the worked example.
2. Make the expenses-by-nature note a template.
3. Show board dates as "to confirm".
4. Show the non-controlling interest effect as nil.
5. Keep the paper's three judgements.
6. Use IAS 34 from ifrs.org.

**User:** "Agree to all six"

### 3.3 Draft 1

Before writing, Claude read IFRS 18 paras. 5 and C1–C6 and IAS 34 paras. 10, 16A(m) and 61 on ifrs.org. Draft 1 had all nine sections, but at 2,897 words it failed the 3,000-word minimum. Grades:

| Accuracy | Consistency | Usability | Citations | Completeness |
|---|---|---|---|---|
| 9.0 | 9.0 | 9.0 | 9.5 | 8.5 |

**User:** "I'll push back first"

**Claude:** Invited the pushback and suggested what to test first.

**User:** "revise until every area is at 9.5 or higher"

### 3.4 Draft 2

Claude made these changes:
- expanded the transition disclosures into five steps, with draft note wording;
- added a worked layout for the quarterly reconciliation;
- added a 10-working-day rule for board deadlines and an escalation path;
- removed an amortisation placement that no source supported;
- tightened the glossary.

Result: 3,466 words, all eight checks passed, and 9.5 in every area.

### 3.5 Draft 3: the ChatGPT review

The user pasted ChatGPT's review of the manual. Claude first verified IFRS 18 paras. 118(b) and 122–125 and IAS 7 paras. 6–7 on ifrs.org. Its response:

| # | ChatGPT finding | Decision |
|---|---|---|
| 1 | MPM note leaves out the para. 122 statement and the para. 123 labelling | Fixed |
| 2 | T4 doesn't capture impairments and reversals | Fixed |
| 3 | Option B should exclude impairment reversals | Fixed, but labelled as judgement: para. 118(b) does not mention reversals |
| 4 | Cash-equivalent test relies only on maturity | Fixed, using IAS 7 paras. 6–7 |
| 5 | Paras. 124–125 are summarised too briefly | Fixed |
| 6 | Weak evidence trail for the judgements | Fixed: an evidence file for each judgement |

Result: 3,813 words, all checks passed, and 9.5 in every area. Claude wrote an HTML copy for conversion to .docx.

**User:** "Yes, mark Final"

Claude changed the status to Final.

---

## 4. Output 3: the audit committee deck

**User:** "done. move to the next part now"

### 4.1 The brief

The user pasted a four-part brief for `deck/ifrs18-audit-committee.pptx`:
- **Length and readers:** 12–18 slides for a 20-minute meeting with non-executive directors.
- **Sources:** built only from the final paper and manual.
- **Required slides:** a summary of the asks, decisions, risks, and next steps with dates and owners, plus a could-not-verify backup slide.
- **Format:** speaker notes and source lines on every slide.
- **Checks and grading:** six checks, and five graded areas (Accuracy and consistency, Focus on decisions, Clarity, Citations, Fit for 20 minutes).

### 4.2 Claude's questions

Claude raised five points:
1. Building the .pptx: the shell was still blocked, so Claude proposed generating the file in Chrome with the PptxGenJS library and downloading it.
2. Which three decisions to put to the committee.
3. No change of emphasis from the paper.
4. Two owner labels that differ between the paper and the manual.
5. The deck date and the source of the next steps.

**User:** "Agree to all five"

### 4.3 Version 1

Claude built 15 slides with native tables, two charts and speaker notes. The three asks were:
1. Endorse Option B (EBITDA 1,965) for the board.
2. Approve the three classification judgements, subject to the auditors.
3. Require written lender confirmation of the covenant definition by 31 March 2027.

All six checks passed. Grades: 9.5 / 9.5 / 9.0 / 9.5 / 9.0. Clarity was held back because Claude had not seen the slides rendered, and timing because the notes ran to about 21.5 minutes.

**User:** "Moved, slides look fine"

Claude raised Clarity to 9.5. Timing stayed at 9.0. Claude also noted that the file was not yet in the `deck` folder.

### 4.4 Version 2: the ChatGPT review

**User:** "I have carried out a review by chatgpt. consider its review points"

| # | ChatGPT finding | Decision |
|---|---|---|
| 1 | Notes run to 21.5 minutes | Fixed: recap slide removed, notes trimmed, now 18.5 minutes |
| 2 | Quarterly MPM notes described as "audited" | Fixed |
| 3 | Option B and impairment reversals | Fixed on the slide, labelled as judgement. The EY source ChatGPT cited was rejected (unverified link, and outside the brief's sources) |
| 4 | Slide on public communications too categorical | Fixed. ChatGPT's "IFRIC Update November 2026" source was not used |
| 5 | Slide 2 citations incomplete | Fixed |
| 6 | Source documents still drafts | Rejected: both files are marked Final |
| 7 | Covenant conclusion needs a qualification | Fixed |
| 8 | Explain the 155 gap in the cash flow starting point | Fixed |
| 9 | The three judgements differ in kind | Fixed: a column added for evidence still needed |

Result: 14 slides, all checks passed, and 9.5 in every area.

### 4.5 A correction to the paper

Claude pointed out that the paper itself described the quarterly MPM note as audited.

**User:** "Yes, fix the paper"

Claude changed three phrases so that the note is shown as required in every quarterly report but audited only in the annual statements. The word count became 2,904. The user was asked to make the same three replacements in the .docx.

---

## 5. Requests for a copy of the chat

**User:** "Generate me a pdf for all of this chat"

Claude could not run a converter, because the shell was blocked, and Chrome could not load the session's saved file. Claude offered two options instead.

**User:** "Convert this chat to chat-transcript.md"

Claude's attempt to rebuild the chat from the saved session file was stopped, and no file was written. Claude offered the app's built-in export instead.

**User:** "Yes, export it"

Claude exported the session as a zip to the Downloads folder. It contains raw data files, not a readable document.

**User:** "Please generate a pdf of the main chat"

**User:** "I cant generate the share link"

Claude checked the official documentation. Share links exist only for cloud and Remote Control sessions, not local Code tab sessions. The `/export` command may save a plain-text copy.

**User:** "I need a readable document" / "Convert this chat to pdf" / "write session-record.md"

Claude wrote this record.

---

## 6. Where things stand

| Output | File | Status | Final grades |
|---|---|---|---|
| Paper | `paper/ifrs18-paper.md` and `.docx` | Final, 2,904 words (the .docx needs the three wording replacements) | 9.5 in all five areas |
| Manual | `manual/ifrs18-manual.md` and `.docx` | Final, 3,811 words | 9.5 in all five areas |
| Deck | `deck/ifrs18-audit-committee.pptx` | Version 2, 14 slides, 18.5 minutes of notes | 9.5 in all five areas |

**Limits worked around during the session:**
- Group policy blocked every shell, so the .docx files came from HTML copies saved in Word, and the .pptx was built in Chrome.
- Word counts were made with scripts in a browser tab.
- The IFRS 18 Basis for Conclusions was not available on a free IFRS account.
- Local Code tab sessions cannot be shared by link.
