# JTP Customer Order and Stock System

Group coursework for CCS3400 Software Engineering (BSc Computer Science, Autumn 2026/27).

Jackson's Timber Products (JTP) is a family timber firm that still runs most of its yard sales on paper. This project is our proposal for a system covering customers, orders and stock: what it should do, what it would cost, how we would build it and when. It is a planning exercise, so there is no source code here.

**Submission deadline: 15 January 2027**

## Results

| | COCOMO estimate | Project plan |
|---|---|---|
| Effort | 29.4 person-months | 29.5 person-months |
| Duration | 9.0 months | 180 working days (1 Mar to 12 Nov 2027) |
| Average staff | 3.3 | 3.1 |
| Cost | £176,300 | £177,200 |

- **Size:** 205 function points, about 10.87 KLOC of Java
- **Process:** incremental model, with a prototype at the start
- **Cost basis:** £6,000 per person-month: median programmer pay (ONS, 2026) plus 20% overheads, which is our own assumption

## Report

| Section | File |
|---|---|
| 1. Scope and problem description | [1_Scope.docx](Report/1_Scope.docx) |
| 2. Cost estimation: Function Point Analysis | [2_FPA.docx](Report/2_FPA.docx) |
| 2. Cost estimation: COCOMO | [2b_COCOMO.docx](Report/2b_COCOMO.docx) |
| 3. Software development process | [3_Process.docx](Report/3_Process.docx) |
| 4. Project planning | [4_Plan.docx](Report/4_Plan.docx) |
| Project plan file | [JTP_plan.pod](Report/JTP_plan.pod) |

The figures used in the report are PNG files in the same folder.

To see the plan, open `JTP_plan.pod` in [ProjectLibre](https://www.projectlibre.com/).

## Project timeline

![Gantt chart of the project plan](Report/figure11_gantt.png)

## Course material

The [coursework brief](<Class Material and Coursework/Coursework CSS3400 UG 2026.pdf>), the [JTP case study](<Class Material and Coursework/SE-Case_Study.pdf>) and the lecture slides are in [Class Material and Coursework](<Class Material and Coursework/>).

## Working on the report

Read the [team guide](TEAM_GUIDE.md) first: it has the decisions, the owners and the roadmap.

1. Run `git pull` before you start.
2. Tell the group which section you are editing. Git cannot merge Word files, so two people should not change the same one at once.
3. Commit and push when you finish.

If a number changes, check the other sections too: the size in section 2 feeds the cost, the process and the plan.
