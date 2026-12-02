# Chess Blunder-Risk Analyzer

CS5001 Senior Design Final Design Report, University of Cincinnati, Fall 2026

## Table of Contents

1. [Team Names and Project Abstract](#1-team-names-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

## 1. Team Names and Project Abstract

| Role | Name | Email | Owns |
|---|---|---|---|
| Student | Nate Poppe | poppent@mail.uc.edu | User Interface, Game Import and Validation, Game and Results Storage, Authentication/Configuration/Logging, documentation |
| Student | Braden Hayes | hayesbp@mail.uc.edu | Chess Feature Extraction, Blunder-Risk Model, Risk Explanation and Analytics, QA |
| Advisor | Dr. Gowtham Atluri | atlurigm@mail.uc.edu | |

### Abstract

Chess engines show that a move was a blunder, but not why the player was likely to make it. The Chess Blunder-Risk Analyzer imports a player's finished Lichess or PGN games, analyzes each position with Stockfish, and uses a machine learning model to score each move's blunder risk. A web app shows the riskiest moves on a replay board, with short risk factors and patterns across games.

---

## 2. Project Description

Chess players usually review their mistakes with a raw engine evaluation, which says *that* a move was bad but not *why* the position was risky. The Chess Blunder-Risk Analyzer works on **completed games only**. For each of the player's moves, it estimates how likely a blunder was, given position complexity, time pressure, rating, and game phase. It then explains the score in plain language so the player can recognize similar situations in future games.

**Stack:** Python + FastAPI, PostgreSQL, Angular + TypeScript, Stockfish (UCI), local deployment.

**Full document:** [Project Description](Documents/Project_Description.md)

---

## 3. User Stories and Design Diagrams

### 3.1 Design Documents

| Document | Link |
|---|---|
| User Stories and Use Cases | [User_Stories.md](Documents/User_Stories.md) |
| Requirements Document | [Requirements_Document.md](Documents/Requirements_Document.md) |
| Technical Specification | [Technical_Specification.md](Documents/Technical_Specification.md) |
| Test Plan | [Test_Plan.md](Test_Plan.md) |
| D0 High-Level Design | [D0_High_Level_Design.pdf](Documents/D0/D0_High_Level_Design.pdf) |
| D1 Detailed Design Part 1 | [D1_Detailed_Design.md](Documents/D1/D1_Detailed_Design.md) |
| D2 Detailed Design Part 2 | [D2_Detailed_Design.pdf](Documents/D2/D2_Detailed_Design.pdf), [peer review notes](Documents/D2/Peer_Review_Notes.pdf) |

### 3.2 User Stories

The full stories are in [User_Stories.md](Documents/User_Stories.md).

| ID | As a... | I want to... |
|---|---|---|
| US-01 | online chess player (primary) | find the moves in my recent games that carried the highest blunder risk and what made each one risky |
| US-02 | team member who retrains the blunder-risk model (secondary) | trace every stored risk score to the model version that produced it |
| US-03 | Lichess fair-play moderator (hidden) | be sure the tool refuses to analyze games that are still being played |

### 3.3 Diagrams

**D0: High-level design.** Shows the system modules, the interfaces between them, and who owns each one. See [D0 (PDF)](Documents/D0/D0_High_Level_Design.pdf).

![D0 block diagram](Documents/D0/D0_Block_Diagram.png)
![D0 data flow](Documents/D0/D0_Data_Flow.png)

**D1: Data model and contracts.** Covers storage, import, feature extraction, and the API contracts. See [D1](Documents/D1/D1_Detailed_Design.md) ([PDF](Documents/D1/D1_Detailed_Design.pdf)).

![D1 data model](Documents/D1/D1_Data_Model.png)

**D2: Detailed design.** Covers model and UI behavior, edge cases, and the peer-review responses. See [D2 (PDF)](Documents/D2/D2_Detailed_Design.pdf).

![D2 import lifecycle](Documents/D2/D2_Import_Lifecycle.png)
![D2 analyzing one move](Documents/D2/D2_Move_Analysis_Flow.png)
![D2 data model additions](Documents/D2/D2_Data_Model_Additions.png)

### 3.4 Conventions

- **Requirement IDs:** `REQ-nn` for functional requirements, `NFR-nn` for non-functional requirements, `CON-nn` for constraints.
- **Test IDs:** `TC-nn`. A suffix (`-A`, `-B`, `-C`) marks a sub-case of the same requirement.
- **Edge cases:** `EC-nn`, defined in D2.
- **Interfaces:** `I1` to `I9`, defined in D0 and the Technical Specification, section 3.1.
- **Component names:** the nine names below are used verbatim in D2, the specification, the task list, and this report.

### 3.5 Components

| Component | Purpose | Owner |
|---|---|---|
| User Interface | Angular pages for sign-in, import, the games list, replay, and patterns | Nate |
| Authentication | Lichess OAuth sign-in and session checks, so each player sees only their own data | Nate |
| Configuration | Validates settings at startup and reports engine and model status | Nate |
| Logging | Writes contextual error logs and keeps secrets out of them | Nate |
| Game Import and Validation | Pulls games from Lichess or a PGN upload, accepts only completed games, tracks progress, and resumes interrupted imports | Nate |
| Game and Results Storage | PostgreSQL schema, one transaction per game, duplicate prevention, and scores tagged with the model version | Nate |
| Chess Feature Extraction | Stockfish analysis and pre-move features, run on bounded parallel workers | Braden |
| Blunder-Risk Model | Batch inference that returns a blunder probability for each move, with versioned model loading | Braden |
| Risk Explanation and Analytics | Up to three plain-language factors per move, rule-based fallbacks, and player-pattern aggregation | Braden |

### 3.6 Traceability Matrix

All 35 requirements and constraints map to a component and to at least one test case in the [Test Plan](Test_Plan.md), and all 51 test cases map back to a requirement.

| Req ID | Requirement | Design Component | Test Case(s) |
|---|---|---|---|
| REQ-01 | Lichess sign-in | Authentication | TC-01-A, TC-01-B, TC-01-C |
| REQ-02 | Import request checks | Game Import and Validation | TC-02-A, TC-02-B, TC-02-C |
| REQ-03 | Available game count | Game Import and Validation | TC-03 |
| REQ-04 | Finished games only | Game Import and Validation | TC-04-A, TC-04-B, TC-04-C |
| REQ-05 | PGN upload | Game Import and Validation | TC-05 |
| REQ-06 | Import progress | User Interface | TC-06 |
| REQ-07 | No duplicate games | Game and Results Storage | TC-07-A, TC-07-B, TC-07-C |
| REQ-08 | Resume interrupted imports | Game Import and Validation | TC-08 |
| REQ-09 | Score each move | Blunder-Risk Model | TC-09-A, TC-09-B, TC-09-C |
| REQ-10 | Top 3 moves per game | User Interface | TC-10-A, TC-10-B, TC-10-C |
| REQ-11 | Replay position and best move | User Interface | TC-11-A, TC-11-B, TC-11-C |
| REQ-12 | Short risk factors | Risk Explanation and Analytics | TC-12-A, TC-12-B, TC-12-C |
| REQ-13 | Scores tied to model versions | Game and Results Storage | TC-13-A, TC-13-B, TC-13-C |
| REQ-14 | Compare model versions | Blunder-Risk Model | TC-14 |
| REQ-15 | Engine and model status | Configuration | TC-15 |
| REQ-16 | Stuck import recovery | Game Import and Validation | TC-16 |
| REQ-17 | Missing PGN data fallbacks | Chess Feature Extraction | TC-17 |
| REQ-18 | Player patterns | Risk Explanation and Analytics | TC-18 |
| REQ-19 | Score labeled as an estimate | User Interface | TC-19 |
| NFR-01 | Same results every run | Chess Feature Extraction | TC-20 |
| NFR-02 | Player data isolation | Authentication | TC-21-A, TC-21-B, TC-21-C |
| NFR-03 | Runs on a regular computer | Configuration | TC-22 |
| NFR-04 | 20 games in 180 seconds | Chess Feature Extraction | TC-23-A, TC-23-B, TC-23-C |
| NFR-05 | Fast read requests | Game and Results Storage | TC-24 |
| NFR-06 | Session and secret handling | Authentication | TC-25 |
| NFR-07 | First-time user task | User Interface | TC-26 |
| NFR-08 | Engine failure isolated | Chess Feature Extraction | TC-27 |
| NFR-09 | Error logging | Logging | TC-28 |
| NFR-10 | Model beats baseline | Blunder-Risk Model | TC-35 |
| CON-01 | No budget | Configuration | TC-22 |
| CON-02 | Finished games only | Game Import and Validation | TC-04-B |
| CON-03 | Score is a probability | User Interface | TC-19 |
| CON-04 | Chess judgment from Braden | Risk Explanation and Analytics | TC-12-A |
| CON-05 | Lichess rate limits | Game Import and Validation | TC-08 |
| CON-06 | GPL-3.0 libraries | Configuration | TC-22 |


---

## 4. Project Tasks and Timeline

| Milestone | Due date | Status |
|---|---|---|
| C1 Professional Biography | Sep 2, 2026 | Complete |
| C2 Team Formation and Project Description | Sep 9, 2026 | Complete |
| C3 Advisor Selection and Design Constraints Essay | Sep 18, 2026 | Complete |
| C4 User Stories and Use Cases | Sep 28, 2026 | Complete |
| C5 Design D0: High-Level System Design | Oct 2, 2026 | Complete |
| C6 Design D1: Detailed Design Part 1 | Oct 8, 2026 | Complete |
| C7 Design D2: Detailed Design Part 2 and Peer Review | Oct 14, 2026 | Complete |
| C8 Task List, Milestones, Timeline, Effort Matrix | Oct 28, 2026 | Complete |
| C9 Requirements and Technical Specification | Oct 30, 2026 | Complete |
| C10 Test and Validation Plan Draft | Nov 4, 2026 | Complete |
| C11 Ethics review package | Nov 6, 2026 | Complete |
| F1 Modeling protocol agreed | Nov 13, 2026 | Complete |
| C12 Communication package | Nov 13, 2026 | Complete |
| C13 Oral presentation rehearsal 1 | Nov 18, 2026 | Complete |
| C14 Oral presentation rehearsal 2 | Nov 25, 2026 | Complete |
| C15 Week 14 fall report | Nov 25, 2026 | Complete |
| C16 Project Advisor Assessments | Dec 8, 2026 | Complete |

- [Task List](Tasklist.md)
- [Project Plan and Timeline](Planning/Project_Plan.md) ([PDF](Planning/Project_Plan.pdf))

### Readiness

There are two parts of the design we are least sure about: the Blunder-Risk Model and the risk explanations.

The first is the Blunder-Risk Model. We haven't picked a training dataset or a model type yet (OQ-03, T4). We also don't know yet if a candidate model can beat the baseline and give probabilities that are well calibrated (NFR-10, CON-03). Here is how we plan to find out:

- Braden works out the training data source, the blunder label, the features, and how we will evaluate the model.
- We start with a linear regression baseline, then compare it to at least one other model type on the same held-out games and seeds. We also check calibration (T7, NFR-10). We want a candidate model by Feb 19, 2027 (S3).
- The Project Plan tracks this as risk R2.

The second is the risk explanations. Each move gets a score and a few short risk factors, but nobody outside the team has seen them yet, so we don't know if players will find them clear. Here is how we plan to find out:

- Our advisor reviews whether the scores and explanations make sense, and Braden checks that the risk factors match what the model uses.
- A few first-time users go through the app without help (NFR-07, TC-26). We will ask them what the risk factors meant to them and reword anything that confused them.

---

## 5. ABET Concerns Essay

Our project has a few real limits that shaped the design. We have no budget, so we use free tools and run everything on our own computers, which means the model has to stay small enough for a regular CPU (CON-01). Lichess and chess.com ban engine help in rated games, so our tool only looks at games that are already finished (CON-02). Since the model can be wrong, we show every score as a probability and not a verdict (CON-03). We also have a few legal limits. Lichess only lets us make one request at a time (CON-05), and Stockfish and python-chess are both GPL-3.0, so we plan to release our code under GPL-3.0-or-later (CON-06). For privacy, our Ethics Statement says players get an import notice with a consent box that starts unchecked. We don't store OAuth tokens, we delete data on request or within 30 days of the final demo, and no one can read another player's data (NFR-02, NFR-06). Finally, explaining risk well depends on Braden's chess knowledge, so that is a limit on the project too (CON-04).

You can read the full write-ups here:

- [Design Constraints Essay](Documents/Design_Constraints_Essay.md)
- [Ethics Statement](Ethics_Statement.md)

---

## 6. PPT Slideshow

- [Presentation (PPTX)](Presentation/Senior_Design_Presentation.pptx)
- [Presentation (PDF)](Presentation/Senior_Design_Presentation.pdf)

---

## 7. Self-Assessment Essays

### 7.1 Nate Poppe

This semester I got better at writing things down clearly for other people. At the start I wrote documents the way I would explain them to myself, and a lot of it only made sense to me. Working with Braden and getting feedback made me explain my choices, define my terms, and put the same thing in the same words everywhere. I also learned how to turn a rough idea into diagrams and tables that someone else could build from. It took a lot of rewriting, but our documents are much easier to follow now than the first drafts. I also got better at planning my time. I had 15 credits and a 24 hour per week co-op so I had to plan my time a lot better for this.

I am proud of how we each took the components we were interested in and then worked together to make them fit. I took the frontend, backend, and database side, and Braden took the machine learning side. We did a lot of knowledge sharing back and forth, because neither of us knew the other half well. We had to figure out together how the app side and the ML side would connect, like what the import hands to the model and what the results look like when they come back for the interface to show. It was a good way to learn about each other's parts while still owning our own. Something I would do differently is work together on the ML side a lot earlier. Because I was focused on the app side, I mostly left the model to Braden, and many of the open questions were about the model, like the training data and which model type to use. If we had talked through those together from the start, I think we would have settled them sooner and I would understand that half better.

The least certain part of the design is whether players will understand the risk explanations. Each move gets a score and a few short risk factors, but we have not shown them to anyone yet. Our plan is to have our advisor review them and to have five first-time users try the app (NFR-07), and I expect that feedback to change how the explanations are worded and shown.

### 7.2 Braden Hayes

`TODO`

---

## 8. Professional Biographies

- [Nate Poppe](Biographies/Nathaniel_Poppe_Biography.md)
- [Braden Hayes](Biographies/Braden_Hayes_Biography.md)

---

## 9. Budget

| Item | Cost | Source |
|---|---|---|
| Expenses to date | $0.00 | No expenses have been incurred. |
| Stockfish chess engine | $0 (open source, GPL-3.0) | stockfishchess.org |
| Lichess API and game data | $0 (free public API) | lichess.org |
| Python, FastAPI, PostgreSQL, Angular | $0 (open source) | |
| Development hardware | $0 (team members' personal laptops) | Owned by the team |

---

## 10. Appendix

### 10.1 References

[1] Lichess API documentation, https://lichess.org/api

[2] Lichess open database, https://database.lichess.org/

[3] Stockfish, https://stockfishchess.org and https://github.com/official-stockfish/Stockfish

[4] python-chess, https://python-chess.readthedocs.io and https://github.com/niklasf/python-chess

[5] FastAPI, https://fastapi.tiangolo.com

[6] Pydantic, https://docs.pydantic.dev

[7] SQLAlchemy, https://www.sqlalchemy.org

[8] PostgreSQL, https://www.postgresql.org

[9] Angular, https://angular.dev

[10] TypeScript, https://www.typescriptlang.org

### 10.2 Repository Links

- Project repository: https://github.com/ntpoppe/senior-design
- Design notebooks: [Notebooks/](Notebooks/)
- Team contract: [Team_Contract.md](Documents/Team_Contract.md)

### 10.3 Evidence of Effort

Our weekly work, decisions, and hours are recorded in our design notebooks:

- [Nate Poppe's design notebook](Notebooks/Poppe_Notebook.md)
- [Braden Hayes's design notebook](Notebooks/Hayes_Notebook.md)