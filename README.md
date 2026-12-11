# sunrise-48-hour-ai-challenge-.
prompt-engineering healthcare generative-ai chatgpt gemini claude few-shot-learning chain-of-thought hospital-management mba case-study financial-analysis
# Sunrise 48-Hour AI Challenge

**Assessment 1 · Prompt Engineering, AI & ML · MBA Healthcare · Chitkara Business School**
**Author:** Chirag Kaushik · **Date:** 11 December 2026

> Sunrise Multispeciality Hospital, Dr. Kavita Bedi and every number in the case are **fictional**. No real patient data was used anywhere in this repository.

---

## 1. What this project is

Dr. Bedi (CEO) gave a Management Trainee 48 hours to show, with evidence, where AI can help the hospital and where it can embarrass it. The task is four missions, each testing one prompting skill:

| Mission | Problem | Skill tested |
|---|---|---|
| 1. The trust test | Do ChatGPT, Gemini and Claude give real, checkable research citations? | Comparing AI tools, catching hallucinations |
| 2. The patient letter | Clear pre-surgery fasting instructions in English and Punjabi | Zero-shot prompting, R-T-C-F-C |
| 3. The complaint pile | Sort 10 patient complaints into 5 categories | Zero-shot vs few-shot prompting |
| 4. The dialysis decision | Should Sunrise open a 10-machine dialysis unit? | Chain-of-thought, number checking, handling the PMNDP / PM-JAY twist |

The final deliverable is a one-page note to the CEO with a **Go / Go with conditions / No-go** verdict.

## 2. Repository contents

```
sunrise-48-hour-ai-challenge/
├── README.md                                   <- this file
├── Sunrise_48_Hour_AI_Challenge_Case.pdf       <- original case and data pack
├── answers/
│   ├── CHAT_GPT_Sunrise_48_Hour_AI_Challenge_Complete_Answers.docx
│   ├── CLAUDE_Sunrise_48_Hour_AI_Challenge_Answers.docx
│   └── GEMINI_AI_Sunrise_48_Hour_AI_Challenge_Solutions.docx
├── AI_Diary.xlsx                               <- TO ADD: one row per prompt tried
└── Note_to_CEO.docx (or .pdf)                  <- TO ADD: one-page note, own words
```

Move the files into the folders above before pushing, or edit the tree to match what you actually commit.

| File | What it is |
|---|---|
| `answers/CHAT_GPT_...docx` | Worked answers produced with ChatGPT: verified study records, prompts, complaint key, financial model, government source links, CEO note draft |
| `answers/CLAUDE_...docx` | Worked answers produced with Claude: prompts, bilingual letter, complaint key, financial model with sensitivity tables, CEO note draft |
| `answers/GEMINI_...docx` | Worked answers produced with Gemini: workbook layout, audit tables, financial verification, executive brief |
| `AI_Diary.xlsx` | The AI Diary (columns: Mission, Tool, My prompt, What the AI said, What was wrong, My better prompt, Score 1-5) |
| `Note_to_CEO` | Where AI helped · where AI embarrassed us · my dialysis verdict |

## 3. Key results (the numbers all three files agree on)

Checked independently from the case data pack.

| Item | 70% occupancy (base) | 55% occupancy (twist) |
|---|---|---|
| Capacity (10 x 3 x 26) | 780 sessions/month | 780 sessions/month |
| Sessions | 546 | 429 |
| Revenue (Rs 2,500/session) | Rs 13,65,000 | Rs 10,72,500 |
| Variable cost (45%) | Rs 6,14,250 | Rs 4,82,625 |
| Fixed cost | Rs 6,00,000 | Rs 6,00,000 |
| **Monthly profit** | **Rs 1,50,750** | **loss of Rs 10,125** |
| Break-even | 437 sessions, about 56% occupancy | same |
| Payback on Rs 1.5 crore | about 99.5 months (8.3 years) | not reached |

**Verdict: Go with conditions.** The margin of safety is only about 14 occupancy points, and free PMNDP dialysis 3 km away plus PM-JAY package rates make 70% at Rs 2,500 uncertain. Conditions: validate demand and referrals first, confirm PM-JAY empanelment and package rate, stage the machines, and review after six months.

## 4. Where the tools agreed and disagreed

- **Dialysis maths:** all three files give the same figures (above).
- **Fasting letter:** all three defer to the anaesthetist's patient-specific instruction and flag that the Punjabi text needs a native-speaker check.
- **Complaint #9** ("polite receptionist, but cashless approval took 7 hours") is the tricky one. The files label it differently: **Waiting time** (Claude, primary harm is the delay), **Billing** (ChatGPT and Gemini, root cause is the insurance approval process). This is a good example of why few-shot examples need an explicit tie-break rule. Complaint #5 (medicine changed without explanation) is the second ambiguous case; all files choose Clinical care.
- **Mission 1 studies:** the files do not cite the same papers, and each cited paper must be opened and matched on its own PubMed or DOI record.

## 5. Verification status (read before marking)

This repository separates what was **verified** from what must come from **live tool runs**.

- **Verified from public records:** the study citations that include PMID/DOI links, the PMNDP launch (2016, free dialysis for BPL patients at district hospitals), and the financial calculations.
- **Check yourself before relying on it:** any PM-JAY package rate (one file cites Rs 1,500 for haemodialysis from the NHA package schedule). This is a published schedule value, **not** a confirmed reimbursement for Sunrise, and rates are revised over time. Confirm on pmjay.gov.in and pmndp.mohfw.gov.in.
- **Needs your own runs:** the Mission 1 comparison of ChatGPT, Gemini and Claude, and the Mission 3 zero-shot and few-shot accuracy counts. Record only what each tool actually returned, and only call a citation fake after searching its exact title in PubMed or Google Scholar. Some statements in the answer files about what a tool "returned" may not come from a real run, so re-test them and replace them with your own diary entries.

## 6. How to reproduce

1. **Mission 1:** paste the same prompt into ChatGPT, Gemini and Claude. Search every title in quotes on Google Scholar and PubMed, and open each DOI.
2. **Mission 2:** save the one-line answer, then run the R-T-C-F-C prompt. Score both 1-5.
3. **Mission 3:** run the zero-shot prompt, then the few-shot prompt with 3 solved examples. Count correct labels out of 10 against the answer key.
4. **Mission 4:** build the model in Google Sheets (capacity, sessions, revenue, variable cost, fixed cost, profit, break-even, payback). Compare each AI's numbers with your sheet and note every difference. Then rerun at 55% occupancy.
5. Log every prompt as a row in `AI_Diary.xlsx`.

## 7. Golden rules followed

- No real patient name or detail was entered into any AI tool. The complaints and financials are fictional case data.
- AI output was checked, not copy-pasted. Caught mistakes are recorded in the diary and in the CEO note.
- The CEO note is written in my own words. AI was used only for grammar checking (state this honestly in the note).

## 8. Limitations

- Case numbers are simplified: no ramp-up period, tax, depreciation, financing cost or equipment replacement.
- The simple payback ignores the time value of money.
- Fasting guidance is a communication template, not a clinical order. Final timings must be approved by Sunrise's anaesthesia team.
- AI models change quickly. Re-run the Mission 1 test before drawing any lasting conclusion about a tool.

## 9. Licence and use

Prepared for academic assessment at Chitkara Business School. Case text and data pack belong to the course. Please do not reuse any figure outside this exercise.
