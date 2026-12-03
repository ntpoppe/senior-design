# Design Notebook: Braden Hayes

Chess Blunder-Risk Analyzer, CS5001 Senior Design, Fall 2026

Team: Nate Poppe and Braden Hayes. Advisor: Dr. Gowtham Atluri.

## Week 1

Course material: Team roster, signed team contract.

- **Worked on:** Formed the team with Nate and agreed on the team contract. I took the machine learning lead and QA lead roles.
- **Decisions:** The model side of the project is mine. We left an advisor placeholder in the contract and planned to meet with an advisor every other week once we had one.
- **Hours:** 2
- **Blocked by:** We didn't have an advisor yet.

## Week 2

Course material: Topic statement, team member bios, individual self-reflective essay.

- **Worked on:** Wrote my professional biography. I was looking for a capstone that combines my computer science and statistics backgrounds, especially predictive modeling in a strategy game like chess.
- **Decisions:** We chose the chess blunder idea, which puts a predictive model at the center of the project.
- **Hours:** 3
- **Blocked by:** Nothing major.

## Week 3

Course material: Name of primary faculty advisor, project constraints essay.

- **Worked on:** Worked on the design constraints essay, where the main modeling limits are cost and chess knowledge. Dr. Gowtham Atluri became our advisor.
- **Decisions:** The model has to be small enough to run on a personal computer, even if a bigger one might be more accurate. My chess experience guides what makes a position risky and how we explain it.
- **Hours:** 3
- **Blocked by:** Nothing major.

## Week 4

Course material: Draft user stories and use cases.

- **Worked on:** Worked on the user stories, including the model maintainer's need to trace each risk score to a model version and compare versions.
- **Decisions:** Every stored score has to record which model produced it, so a new model can be compared against the old one on the same games.
- **Hours:** 4
- **Blocked by:** Nothing major.

## Week 5

Course material: High-level system design.

- **Worked on:** Worked on D0 with Nate, focusing on the model side: Chess Feature Extraction, the Blunder-Risk Model, and Risk Explanation and Analytics.
- **Decisions:** The model pipeline is split into three components. Features go from extraction to the model (I6), and scores go from the model to the explainer (I7).
- **Hours:** 6
- **Blocked by:** Nothing major.

## Week 6

Course material: Detailed system design (part 1).

- **Worked on:** Worked on D1, where my interest was how Stockfish output becomes model features.
- **Decisions:** Engine results are stored separately from scores, so a new model can rescore old games without running Stockfish again. A fixed search depth keeps the inputs repeatable, which makes model comparisons fair.
- **Hours:** 6
- **Blocked by:** The training label, training data, and model choice were still open, and we were working through them with our advisor.

## Week 7

Course material: Detailed system design (part 2), peer design review.

- **Worked on:** Worked on the Blunder-Risk Model and Risk Explanation parts of D2. Handled peer review issue PR-02 from Team 22, about uploaded PGN files with missing data.
- **Decisions:** Missing clock times, ratings, or time controls get fallback values that are flagged. If the model can't report which features mattered, the explanations use rule-based factors.
- **Hours:** 6
- **Blocked by:** We hadn't measured analysis speed yet, so we didn't know if our search settings would be fast enough.

## Week 8

Course material: Task timeline and effort matrix.

- **Worked on:** Committed the first version of the plan and task list, and worked on the Project Plan. My tasks are T1, T4, T5, T7, T9, T11, and T13, which cover the modeling protocol, training data, features, training and evaluation, inference, explanations, and validation.
- **Decisions:** The model work is its own critical path, starting with a modeling protocol agreed with our advisor (T1). To limit risk, we plan on one baseline and one candidate model.
- **Hours:** 5
- **Blocked by:** Late training data, labels, or an advisor decision is the top risk on my path (R1).

## Week 9

Course material: Requirements document, technical specification document.

- **Worked on:** Added REQ-19 so every score is labeled as an estimate. Recorded our advisor review in version 1.1 of the Requirements Document and Technical Specification.
- **Decisions:** Our plan had been to use linear regression. Dr. Atluri encouraged us not to commit to one approach this early, so linear regression is now a baseline that I'll compare against at least one other model type. The comparison will also check whether the output works as a probability and whether the model can report which features mattered.
- **Hours:** 4
- **Blocked by:** The blunder cutoff (OQ-01), training data and split (OQ-02), and model type (OQ-03) were still open.

## Week 10

Course material: Test plan draft.

- **Worked on:** Worked on the test cases for my components and on how we compare models on held-out games.
- **Decisions:** Models are compared on the same held-out games using seeds 17, 42, and 73, with no overlap between training and test games. The metrics are Brier score, log loss, and average precision.
- **Hours:** 3
- **Blocked by:** We didn't have an agreed target yet for how much better than the baseline a model has to be (OQ-04).

## Week 11

Course material: Ethics and responsible-use statement.

- **Worked on:** Wrote the Ethics Statement and committed it.
- **Decisions:** The tool only analyzes finished games, and scores are presented as probabilities and not verdicts.
- **Hours:** 5
- **Blocked by:** Nothing major.

## Week 12

Course material: Presentation draft, advisor feedback.

- **Worked on:** Went over Dr. Atluri's email feedback on the presentation draft (November 18). He said one high-level histogram wasn't enough, that we should explore the data visualization fully so it informs the modeling, and that the design shouldn't be called complete because we didn't yet understand how to model the problem or why.
- **Decisions:** We didn't change the deck, since we considered the app design complete, but we agreed the modeling approach isn't settled. I took the open item to keep investigating the data and possible modeling approaches, with an expected close of December 31.
- **Hours:** 4
- **Blocked by:** We need a better understanding of the data before choosing a model.

## Week 13

Course material: Team oral presentation.

- **Worked on:** Rehearsed with Nate and presented the model side of the project.
- **Decisions:** We split the talk by ownership, with Nate on the app side and me on the model side.
- **Hours:** 4
- **Blocked by:** Nothing major.

## Week 14

Course material: Design report, design notebook, team and self assessment.

- **Worked on:** Worked on my design notebook and, with Nate, the final updates to the Requirements Document and Technical Specification, including the new model quality requirement (NFR-10) and the traceability matrix.
- **Decisions:** The advisor-approved model target is that the candidate beats a constant guess on Brier score and log loss, and beats the blunder rate on average precision, in all three runs (seeds 17, 42, and 73).
- **Hours:** 4
- **Blocked by:** The training dataset and model type are still not picked.

## Total hours

**Total: 59 hours**

## Summary

This semester I owned the model side of the project: Chess Feature Extraction, the Blunder-Risk Model, and Risk Explanation and Analytics, along with QA. The biggest change came from our advisor, Dr. Atluri, who pushed us to treat linear regression as a baseline and to understand the data before committing to a model. The modeling approach is still open. My next step is to keep exploring the data and model options, then prepare the training dataset and compare a candidate model against the baseline in the spring.
