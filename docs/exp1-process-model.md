# Experiment 1: Process model selection

## 1. Project title, student and roles

**Hostel Complaint and Maintenance System**

| Role | Held by | Responsibility |
|---|---|---|
| Product owner | Vyas Viswanath (24BCE2085) | Keeps requirements and scope consistent across experiments |
| Architect | Vyas Viswanath (24BCE2085) | Leads the modelling in Modelio and draw.io |
| Quality lead | Vyas Viswanath (24BCE2085) | Reviews every diagram against earlier ones, leads testing in Exp 9 |
| Scrum master and repository owner | Vyas Viswanath (24BCE2085) | Runs the Scrum board and Git repository, submits on time |

## 2. Project description

The Hostel Complaint and Maintenance System is a web and mobile application for hostel residents. Today a broken fan or a leaking tap is written in a register at the block office, and the student has no way to know whether anyone has seen it. In the new system a student raises a complaint with a category, room number and photo, and can follow its status until it is closed. The warden reviews new complaints and assigns them to maintenance staff, who update progress and mark the work done. The administrator manages blocks, categories, users and the time limit allowed for each category. An external notification service sends email and SMS alerts. The feature that needs the most design care is escalation: if a complaint is not resolved within its time limit, the system raises it to the warden and then to the chief warden without anyone having to chase it.

| Actor | What they do |
|---|---|
| Student | Raises complaints, uploads a photo, tracks status, confirms the fix and rates it |
| Warden | Reviews and assigns complaints, handles escalated ones |
| Maintenance staff | Sees assigned jobs, updates progress, marks work resolved |
| Administrator | Manages blocks, categories, user roles and escalation time limits |
| Notification service (external) | Sends email and SMS alerts on status changes and escalations |

## 3. Project characteristics

| Factor | Rating (1 to 5) | Reason |
|---|---|---|
| Requirement clarity | 3 | The basic raise, assign and resolve flow is well known, but escalation rules are not yet agreed with wardens. |
| Expected requirement change | 4 | Categories, time limits and escalation levels are likely to change once wardens use it. |
| Technical risk | 3 | The escalation timer must fire reliably and the external SMS/email service can fail. |
| Need for early delivery | 4 | Even a basic complaint form with status tracking replaces the paper register at once. |
| Availability of users for feedback | 5 | Students live in the hostel and the warden's office is on campus. |
| Need for formal documentation or compliance | 2 | It is an internal college system with no regulator, though complaint history must be kept. |

## 4. Models considered

### Waterfall

Requirements, design, coding, testing and deployment happen once, in that order. It is easy to plan and document. For my project it means the warden sees nothing until the end, so a wrong escalation rule would be found very late.

![Waterfall model](exp1-images/model-waterfall.png)

*Waterfall model*

### Incremental

The system is built in planned pieces, for example complaint logging first, then assignment, then escalation. Users get something early. It expects the core requirements and the architecture to be fixed up front.

![Incremental model](exp1-images/model-incremental.png)

*Incremental model*

### Prototyping

A quick mock-up is shown to users to find out what they really want, then thrown away or developed further. It suits the unclear screens and escalation rules, but it is not a full plan for delivering the product.

![Prototyping model](exp1-images/model-prototyping.png)

*Prototyping model*

### Spiral

Work goes round in cycles of planning, risk analysis, engineering and evaluation. It handles risk better than any other model here, but the effort is too much for a small student project with one moderate risk.

![Spiral model](exp1-images/model-spiral.png)

*Spiral model*

### Scrum

Work is split into fixed-length sprints, each ending in a working increment. A product backlog holds the requirements in priority order, and a review and retrospective close every sprint. Change is expected and handled at the next planning meeting.

![Scrum model](exp1-images/model-scrum.png)

*Scrum model*

### Kanban

Tasks flow across a visual board with a limit on how many can be in progress. It would suit the project after release, when bug reports arrive at random, but it gives no fixed release points to match the lab dates.

![Kanban model](exp1-images/model-kanban.png)

*Kanban model*

## 5. Weighted decision matrix

Spreadsheet: [exp1-decision-matrix.xlsx](exp1-decision-matrix.xlsx). Weighted score = sum of (weight x score) / 100.

| Criterion | Weight | Waterfall | Incremental | Prototyping | Spiral | Scrum | Kanban |
|---|---|---|---|---|---|---|---|
| Handles changing requirements | 25 | 1 | 3 | 4 | 4 | 5 | 4 |
| Early working release | 20 | 1 | 4 | 2 | 2 | 5 | 4 |
| Frequent user feedback | 20 | 1 | 3 | 5 | 3 | 5 | 3 |
| Risk control (escalation, notifications) | 15 | 2 | 3 | 3 | 5 | 4 | 2 |
| Fits one student and the lab schedule | 12 | 3 | 4 | 3 | 2 | 4 | 3 |
| Documentation and traceability | 8 | 5 | 4 | 2 | 4 | 2 | 2 |
| **Weighted score** | 100 | **1.71** | **3.40** | **3.37** | **3.31** | **4.49** | **3.22** |

- Waterfall: (25x1 + 20x1 + 20x1 + 15x2 + 12x3 + 8x5) / 100 = **1.71**
- Incremental: (25x3 + 20x4 + 20x3 + 15x3 + 12x4 + 8x4) / 100 = **3.40**
- Prototyping: (25x4 + 20x2 + 20x5 + 15x3 + 12x3 + 8x2) / 100 = **3.37**
- Spiral: (25x4 + 20x2 + 20x3 + 15x5 + 12x2 + 8x4) / 100 = **3.31**
- Scrum: (25x5 + 20x5 + 20x5 + 15x4 + 12x4 + 8x2) / 100 = **4.49**
- Kanban: (25x4 + 20x4 + 20x3 + 15x2 + 12x3 + 8x2) / 100 = **3.22**

![Decision matrix in Excel](exp1-images/excel-matrix.png)

*Decision matrix in Excel*

## 6. Selected model and justification

**Scrum, with a one week prototyping sprint (Sprint 0).** It scores 4.49 out of 5; the next best is Incremental at 3.40.

1. **Rules will change.** Requirement change is rated 4. A warden may decide that electrical faults need a 12 hour limit instead of 24. In Scrum this is a backlog item for the next sprint, not a change request against a signed-off document.
2. **Users are close by.** Availability for feedback is rated 5, the highest of all six factors. The sprint review gets used properly because a few students and a warden can try the build every week.
3. **An early version is useful on its own.** Raising a complaint and seeing its status already beats the register. Scrum delivers that in the first sprints, while Waterfall would deliver nothing until testing ends.
4. **The risky part can be tackled early.** The escalation timer and the notification service go into the top of the backlog, so a failure shows up while there is still time to fix it.
5. **It matches how the lab runs.** The manual treats each experiment as a sprint and asks for a board with a backlog, which is Scrum's normal way of working.

## 7. Tailoring

Iteration length: one week, matching one lab session. Sprint 0 is used for the prototype.

![Scrum as tailored for this project](exp1-images/tailored-scrum.png)

*Scrum as tailored for this project*

| Ceremony | When | Length | Purpose |
|---|---|---|---|
| Sprint planning | Start of each lab session | 15 min | Pick the backlog items for the week |
| Stand-up | Monday, Wednesday, Friday | 5 min | A written note of what was done, what is next and what is blocked |
| Sprint review | End of the lab session | 15 min | Show the increment or diagram and note feedback |
| Retrospective | After the review | 10 min | One thing to keep, one thing to change |
| Backlog refinement | Mid-week | 20 min | Split large stories and re-order priorities |

| Sprint | Experiment | Artefacts | Tools |
|---|---|---|---|
| Sprint 0 (this week) | Exp 1 | Process model report, decision matrix, backlog, clickable prototype | Word, Excel, Git, HTML |
| Sprint 1 | Exp 2 | Work breakdown structure and Gantt chart | ProjectLibre |
| Sprint 2 | Exp 3 | ER diagram and schema.sql | MySQL Workbench |
| Sprint 3 | Exp 4 | Data flow diagrams and data dictionary | draw.io |
| Sprint 4 | Exp 5 | State diagram of a complaint, activity diagram of escalation | Modelio / draw.io |
| Sprint 5 | Exp 6 | Use case and class diagrams | Modelio |
| Sprint 6 | Exp 7 | Sequence and communication diagrams | Modelio |
| Sprint 7 | Exp 8 | Architecture diagrams | draw.io |
| Sprint 8 | Exp 9 | Unit, UI and load tests | JUnit, Selenium, JMeter |
| Sprint 9 | Exp 10 | Final user interface design | Figma or HTML |

Definition of done:

- The item meets its acceptance criteria.
- Diagrams from Experiments 3 to 8 that the item affects are updated.
- I have reviewed the pull request against this list.
- Files are exported, committed with a clear message, and the card is moved to Done.

Product backlog: [exp1-backlog.md](exp1-backlog.md). Prototype: [../src/prototype.html](../src/prototype.html).

![Sprint 0 prototype, warden view](exp1-images/prototype-warden.png)

*Sprint 0 prototype, warden view*

## 8. Risks and how they will be reduced

| Risk | Likelihood | How I will reduce it |
|---|---|---|
| Documentation falls behind, which is Scrum's usual weak point | Medium | Updating the affected diagrams is part of the definition of done. |
| Scope keeps growing as wardens suggest features | High | New ideas go to the backlog. I only move one into a sprint at planning, never mid-sprint. |
| Escalation timer fails silently | Medium | Build it early, write unit tests with a fake clock, and log every escalation. |
| SMS or email service is down | Medium | Show the alert inside the app as well and retry failed messages. |
| Meetings take too much of a 2 hour lab | Medium | Time-box every ceremony and keep stand-ups to a written note. |
| Exams leave no time, and nobody else can take over | Low | Keep stories small and move unfinished ones back to the backlog. |

## Repository and project board

- Repository: https://github.com/Vyas-Vis06/hostel-complaint-system (tag `exp1-final`)
- Board: https://github.com/users/Vyas-Vis06/projects/1

![Project board](exp1-images/team-board.jpg)

*Project board with 14 user stories in Backlog and the three Experiment 1 deliverables in Done*

## AI-use declaration

An AI assistant (Claude) drafted this report, its diagrams, the decision matrix and the prototype, and set up the GitHub repository and board. See the lab record for the prompt.
