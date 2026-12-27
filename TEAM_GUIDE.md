# Team guide: decisions and roadmap

This guide says what we are making, what is already decided, what is still open and who does what until submission. For each open point, either follow the recommendation or raise it with Konstantinos before you edit anything.

**Deadline: Friday 15 January 2027. We aim to submit on 12 or 13 January.**

## The project in short

We play a software house writing an offer to Jackson's Timber Products (JTP), a family timber firm with about sixty staff. Its yard sales run on paper, and its stock spreadsheet is updated late, so nobody knows for certain what is in stock. We propose one system for customers, orders and stock. An order is entered once, and the system then handles the docket, the invoice, the stock update, low stock warnings and supplier orders.

We do not build the system. We submit two files:

| File | Where |
|---|---|
| One group report, sections 1 to 4 | Turnitin |
| The project plan as a ProjectLibre file | iLearn |

The marks are 15% for scope, 30% for cost estimation, 25% for the development process and 30% for project planning.

## If you are an AI agent

1. Run `git pull`, then read this guide, the [readme](readme.md), the [coursework brief](<Class Material and Coursework/Coursework CSS3400 UG 2026.pdf>) and the [case study](<Class Material and Coursework/SE-Case_Study.pdf>).
2. Explain the open decisions to the person you work for, with the options and the recommendation. Do not settle them yourself.
3. Edit only the files your person owns (see [Who does what](#who-does-what)). Git cannot merge Word files, so two people must never edit the same one.
4. Do not change the numbers under [Already decided](#already-decided). If you think one is wrong, say so and have your person raise it with Konstantinos.
5. Keep the formatting and the plain writing style of the existing sections.

The brief still contains a clause that forbids generative AI. According to Konstantinos, it no longer applies.

## Already decided

| Point | Decision | Status |
|---|---|---|
| Size | 205 function points, 10.87 KLOC of Java | Done |
| COCOMO mode | Organic: 29.4 person-months, 9.0 months, 3.3 people. Size alone points to semi-detached, and section 2.11 explains why we still choose organic | Done |
| Process | Incremental model, with a prototype in the start phase | Done |
| Start of work (1.12) | Workshops, early design and the prototype go ahead while the scope is being agreed. Building starts only after JTP agrees it | Done |
| Milestone M3 (3.6) | Three days of real sales, to match the acceptance task in the plan | Done |
| People interviewed (3.5) | Four, as in the case study. The section said five | Done |

## Open decisions

### 1. Cost per person-month

Section 2.13 assumes £4,000, "including salary and overheads", with no source. The Office for National Statistics gives a median of £59,862 a year for full-time programmers and software development professionals in 2026 (provisional). That is about £5,000 a month in pay alone, so £4,000 is too low to cover both.

| Option | COCOMO cost | Plan cost | Comment |
|---|---|---|---|
| A. Keep £4,000 | £117,500 | £118,200 | No rework, but hard to defend |
| B. £5,000 | £146,900 | £147,700 | Matches the source, but covers pay only |
| **C. £6,000 (recommended)** | £176,300 | £177,200 | Pay plus 20% for employer costs and overheads. The 20% is our own assumption and must be stated |

Option C changes costs only. Size, effort, duration and all the figures stay the same. These places need new amounts:

- Section 2: 2.11 (the semi-detached cost becomes £260,400), 2.13, 2.14 and 2.16
- Section 4: 4.1 (£26.32 an hour becomes £39.47) and all costs in 4.7
- The four resource rates in the plan file
- The results table in the readme

Source to cite: Office for National Statistics, *Earnings and hours worked, occupation by four-digit SOC: ASHE Table 14*, 2026 provisional edition, Table 14.7a, released 22 October 2026. [Dataset page](https://www.ons.gov.uk/employmentandlabourmarket/peopleinwork/earningsandworkinghours/datasets/occupation4digitsoc2010ashetable14)

### 2. Bank holidays in the plan

The plan has no holidays, and milestone M0 falls on Good Friday.

| Option | End date | Comment |
|---|---|---|
| A. Leave them out | 5 November 2027 | No rework, but one milestone is on a day nobody works |
| **B. Add the five bank holidays (recommended)** | 12 November 2027 | Same 180 working days, effort and cost |

The [bank holidays in England](https://www.gov.uk/bank-holidays) during the project are 26 March, 29 March, 3 May, 31 May and 30 August 2027. With option B the milestones become:

| Milestone | Now | With holidays |
|---|---|---|
| M0 Scope agreed | 26 March | 30 March |
| M1 Design approved | 23 April | 27 April |
| M2 Records and stock in use | 18 June | 24 June |
| M3 Sales in use | 13 August | 19 August |
| M4 Purchasing in use | 8 October | 15 October |
| M5 Final acceptance | 5 November | 12 November |

The diagrams use working day numbers, so they do not change. The calendar in the plan file, the calendar row in 4.1 and the dates in 4.5, 4.7 and the readme do. Section 4.8 also says that holidays would move the end date, so that sentence should refer to staff leave and sickness instead.

### 3. Sample screens

The brief lists sample screens and reports as optional.

| Option | Comment |
|---|---|
| A. None | No extra work |
| **B. Three simple ones (recommended)** | Sales order, customer invoice and low stock list. They show where the data elements in the function point count come from, so their fields must match the tables in section 2 |

### 4. Group representative

One person submits for the whole group. We need a name by the first meeting.

## Who does what

Write your name in the table at the first meeting. If we are three, one person takes both A and C.

| Owner | Name | Files | Work |
|---|---|---|---|
| A | | [1_Scope.docx](Report/1_Scope.docx) | Sample screens, if we add them |
| B | | [2_FPA.docx](Report/2_FPA.docx), [2b_COCOMO.docx](Report/2b_COCOMO.docx) | Cost rate and its source; reference list for the whole report |
| C | | [3_Process.docx](Report/3_Process.docx) | In 3.4, show that the open supplier orders list (part of F14) is delivered in increment 3. The points are already counted there. In 3.6, add a short table of payment stages linked to milestones M0 to M5, because 3.3 says JTP can pay in stages but the report never lists them. Use percentages based on the phase shares in 4.7, so that a new cost rate does not change them |
| D | | [4_Plan.docx](Report/4_Plan.docx), [JTP_plan.xml](Report/JTP_plan.xml) | Holidays, dates and cost rate. In 4.4, add tasks 20, 29, 32, 43 and 55 to the list of tasks with two days of float. Save the plan as a ProjectLibre `.pod` file |

D has the most work and should start first. Konstantinos updates the readme once the numbers are final.

## Roadmap

| When | What | Who |
|---|---|---|
| By 28 December | First meeting: settle the open decisions, assign owners, choose the representative | Everyone |
| By 5 January | Finish the edits, then commit and push | Each owner |
| 6 to 8 January | Merge the sections into one report. Nobody edits the separate files after this starts | One person |
| 9 to 11 January | Check a section you did not write, then explain its numbers to the others. The lecturer may hold an oral examination | Everyone |
| 12 or 13 January | Submit both files | Representative |

## Before we submit

- [ ] One report with a cover page, group names, contents, page numbers and a one-page summary of the offer
- [ ] A reference list that covers every source we mention
- [ ] The same size, effort, dates and costs in every section
- [ ] The plan opens in ProjectLibre and shows the same end date and total cost as section 4
- [ ] Every member can explain how the function points, the COCOMO result and the critical path were worked out
- [ ] Report uploaded to Turnitin and plan uploaded to iLearn
