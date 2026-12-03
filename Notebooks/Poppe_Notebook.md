# Design Notebook: Nate Poppe

Chess Blunder-Risk Analyzer, CS5001 Senior Design, Fall 2026

Team: Nate Poppe and Braden Hayes. Advisor: Dr. Gowtham Atluri.

## Week 1

Course material: Team roster, signed team contract.

- **Worked on:** Teamed up with Braden and wrote our team contract. It covers when we meet, how we talk to each other (Discord for us, email for the advisor, and a reply within 2 weekdays), who does what, our project goals, how we make decisions, and what we do if we disagree.
- **Decisions:** The contract says we meet Thursdays at 3 pm, but we ended up meeting Tuesdays at 1 pm. Braden is ML lead and QA lead, and I'm UI and database lead and the coordinator and documentation owner. If we disagree, we talk through the trade-offs and go with whatever lowers project risk or keeps us on the timeline. If we still can't agree, we ask the advisor, then the instructor. We also decided to test in stages: single positions first, then full games, then the trend view, with a round of testing after each major piece.
- **Hours:** 2
- **Blocked by:** We didn't have an advisor yet, so the contract just has a placeholder.

## Week 2

Course material: Topic statement, team member bios, individual self-reflective essay.

- **Worked on:** Wrote my professional biography and the project description, which was our topic statement. The description covers the problem, our solution, the scope, and the tech stack (Angular and TypeScript, Python and FastAPI, and PostgreSQL). My bio is about my co-ops at KLH Engineers and London Computer Systems. I also wrote my self-reflective essay on how my classes and co-ops prepared me for this project.
- **Decisions:** We picked the chess blunder idea. The first description had a live risk score during games, which we ended up removing.
- **Hours:** 3
- **Blocked by:** Nothing major.

## Week 3

Course material: Name of primary faculty advisor, project constraints essay.

- **Worked on:** Wrote the design constraints essay with Braden. It has economic, ethical, and professional sections. Our advisor is Dr. Gowtham Atluri.
- **Decisions:** We use free tools like Stockfish and our own computers, so the model has to stay small. We only review games after they're over, since Lichess and chess.com ban engine help in rated games. We show the score as a probability, not a guarantee. The chess judgment calls depend on Braden. We said in the essay that these choices cost us some accuracy and usefulness (a live version would help more), but we chose to stay cheap and fair.
- **Hours:** 3
- **Blocked by:** Nothing major.

## Week 4

Course material: Draft user stories and use cases.

- **Worked on:** Wrote the user stories and use case UC-01 with Braden. UC-01 has a main flow with six steps, an alternate flow for uploading a PGN file, and an exception flow for when Lichess rate limits us. We also wrote acceptance criteria (AC-01.1 to AC-01.3) and checked each story against INVEST.
- **Decisions:** We have three stakeholders: the player (primary), the model maintainer (secondary), and a Lichess fair-play moderator (hidden). The moderator is the reason we refuse games that are still being played. Imports are 1 to 50 games, and a PGN upload is the alternate flow. If Lichess rate limits us, we keep the games we already saved and let the player resume.
- **Hours:** 4
- **Blocked by:** Nothing major.

## Week 5

Course material: High-level system design.

- **Worked on:** Wrote D0 with the block diagram, the data-flow diagram, the component responsibility table, and the interface table (I1 to I9). It also has the goal statement and the basic input and output.
- **Decisions:** We have six components and two outside systems (Lichess and Stockfish). I own the User Interface, Game Import and Validation, and Game and Results Storage. Braden owns Chess Feature Extraction, the Blunder-Risk Model, and Risk Explanation and Analytics. Every interface has an error-handling rule, like a rate limit stopping the import but keeping the saved games. Data moves one way through the pipeline, and the results go back to storage so the interface can read them (I9).
- **Hours:** 6
- **Blocked by:** Nothing major.

## Week 6

Course material: Detailed system design (part 1).

- **Worked on:** Wrote D1 with Braden. It has the data model, the two main algorithms (resumable import and engine analysis), the build-versus-reuse table, and the API contract. The data model has seven tables (User, ImportJob, Game, Move, MoveAnalysis, ModelVersion, and RiskScore) and four indexes. The API has five endpoints: start a Lichess import, start a PGN import, check progress, resume, and get a game's moves.
- **Decisions:** We picked PostgreSQL because our data has a clear shape (users have games, games have moves, moves have scores) and the database can enforce our key rules for us. Each game is saved in its own transaction so a game is never half saved. A unique index on user and source game stops duplicates. To resume, we only ask Lichess for games older than the oldest one saved. Stockfish searches to a fixed depth instead of a fixed time, so results stay the same even when the computer is busy. We reuse Authlib, python-chess, FastAPI, SQLAlchemy, and Alembic instead of building them. The API is /v1, and breaking changes would go under /v2.
- **Hours:** 6
- **Blocked by:** We were still waiting on the advisor about the training label, training data, model choice, and hosting.

## Week 7

Course material: Detailed system design (part 2), peer design review.

- **Worked on:** Wrote D2 with Braden. It covers the User Interface, Blunder-Risk Model, and Risk Explanation, plus sign-in, configuration, logging, an edge-case table (EC-01 to EC-39), a traceability table, our design rationale, and Figures 2 to 4. The interface has five pages: sign in, import, games, replay, and patterns. We also reviewed two other teams (we raised four issues across them) and answered the two issues Team 22 raised about our design.
- **Decisions:** Figure 2 shows the import states. For PR-01, I added a timeout that moves a stuck import to interrupted so the player can resume it. For PR-02, Braden added fallback rules for PGN files with missing data.
- **Hours:** 6
- **Blocked by:** D2 lists a few open questions: we hadn't measured analysis speed yet, hosting was waiting on the advisor, and we still had to check Lichess's resume behavior against the live API.

## Week 8

Course material: Task timeline and effort matrix.

- **Worked on:** Wrote the Project Plan with Braden. It has the task list (T1 to T14), milestones, a timeline with a 20% buffer, the effort matrix, a work breakdown structure, and a risk register. In total there are 14 tasks, 25 milestones, 8 risks, and 8 availability constraints. The effort matrix uses an optimistic, most likely, and pessimistic estimate for each task. The base total is 204.7 hours, and 99.4 of those are mine (119.3 with the 20% contingency).
- **Decisions:** We split the tasks by component ownership, and I own T2, T3, T6, T8, T10, T12, and T14. Each of us carries one critical path. We capped project time at 12 hours per week each. Every task has a 20% buffer, and every milestone has a protected block just for fixes. To even out the load, I take up to 3 hours of Braden's test execution work on T13.
- **Hours:** 4
- **Blocked by:** Course load and co-op. I have 15 credits plus a 24 hour per week co-op.

## Week 9

Course material: Requirements document, technical specification document.

- **Worked on:** Wrote the Requirements Document and Technical Specification, with help from Braden. He added REQ-19. The Requirements Document has 19 functional requirements, 10 non-functional requirements, and 6 constraints, plus a list of what we're not building and our open questions. The Technical Specification has the component interfaces, 12 API endpoints, the message formats, the database schema, the technology stack, and a traceability matrix.
- **Decisions:** We moved some requirements down to Should, since D2 had everything as Must. Of the 29 requirements, 11 are Must, 16 are Should, and 2 are Could. The two Could items (player patterns and error logging) get cut first if we fall behind. We dropped the live risk score wording (W-01). I added columns to ImportJob so resume (REQ-08) and stuck-import recovery (REQ-16) work, and gave each API failure an HTTP status code. After the advisor review, linear regression is a baseline and not the final model type.
- **Hours:** 6
- **Blocked by:** Our open questions (OQ-01 to OQ-04) were still unanswered, like what counts as a blunder and which model type to use.

## Week 10

Course material: Test plan draft.

- **Worked on:** Wrote the first draft of the Test Plan. It has the test scope by component owner, the verification strategy, measurable success criteria, and the test cases, split into unit, integration, system, and acceptance layers.
- **Decisions:** We test with fixture games where we already know the right answers, and we cause failures on purpose (a Lichess 429, an engine crash, a missing model file). Each of us writes the test cases for our own components. REQ-18 and NFR-09 get cut first if implementation falls behind. Five first-time users test NFR-07. To compare models, we use three seeds (17, 42, and 73) and never let training and test games overlap. The metrics are Brier score, log loss, and average precision.
- **Hours:** 4
- **Blocked by:** Nothing major.

## Week 11

Course material: Ethics and responsible-use statement.

- **Worked on:** Read through Braden's Ethics Statement draft, mostly the privacy and security parts that touch my parts (sign-in, database, and logging). Braden committed it. It has a table of every data item with its source, purpose, storage, access, and retention, a security self-audit, a license table, an attribution list, and an AI-use disclosure. I'm named in it for setting up unique database credentials and a cookie secret before a pilot, and for the AI-use disclosure (Claude, project ideation).
- **Decisions:** From the Ethics Statement: an import notice with an unchecked consent box, no stored OAuth tokens, deletion on request or within 30 days of the final demo, and releasing our code under GPL-3.0-or-later. Sessions use signed HttpOnly cookies that last up to 7 days. Imports are capped at 50 games and PGN uploads at 5 MB, with one running import per user.
- **Hours:** 3
- **Blocked by:** Nothing major.

## Week 12

Course material: Presentation draft, advisor feedback.

- **Worked on:** Made the presentation draft. It has the purpose, team, abstract, user stories, system diagram, constraints, modeling approaches, a blunder-rate chart, division of work, and demo plan. The chart shows blunder rate by time remaining for an analyzed set of 5+0 games, with a note that the sample under ten seconds is small. Sent it to Dr. Atluri and recorded his feedback.
- **Decisions:** We kept the deck short and went from purpose and goal, to the abstract, user stories, and system diagram, to the constraints and progress. For the model, we listed five options (logistic regression as a simple baseline, random forest, XGBoost, a hierarchical Bayesian model, and a neural network) instead of picking one before looking at the data.
- **Hours:** 4
- **Blocked by:** We still hadn't figured out the modeling approach.

## Week 13

Course material: Team oral presentation.

- **Worked on:** Rehearsed with Braden and gave the oral presentation on the design and plan. I covered the app side (sign-in, imports, database, and interface) and Braden covered the model side. The demo plan is to sign in and import finished games, pick a game, open its highest-risk positions, and show the explanations and the engine's alternatives.
- **Decisions:** We kept a fallback for the demo of saved results and a recorded walkthrough, in case live imports fail.
- **Hours:** 4
- **Blocked by:** Nothing major.

## Week 14

Course material: Design report, design notebook, team and self assessment.

- **Worked on:** Wrote this design notebook.
- **Decisions:** None.
- **Hours:** 5
- **Blocked by:** Nothing major.

## Total hours

**Total: 60 hours** (45 hours minimum)

## Summary

This semester I owned the app side of the project: the User Interface, Game Import and Validation, Game and Results Storage, and Authentication, Configuration, and Logging (T2, T3, T6, T8, T10, T12, and T14). Braden and I wrote D0, D1, and D2 together, and I wrote most of the Requirements Document, the Technical Specification, and the Test Plan. Things went mostly as planned. The big open question is the model, since we're still comparing model types and looking at the data with our advisor.
