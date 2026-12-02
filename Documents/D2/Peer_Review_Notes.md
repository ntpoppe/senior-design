# Peer Review Notes: Chess Blunder-Risk Analyzer

Braden Hayes, Nate Poppe

## Feedback we received

| ID | Criterion | Issue (and team that raised it) | Action | Owner | Priority | Due |
|---|---|---|---|---|---|---|
| PR-01 | Completeness / Risk | The API turns down a new import while one is running. If the application crashes mid-import, that import stays marked as running and blocks every future import. (Team 22) | Add a timeout that changes a stuck import to interrupted so it can be resumed. Added to D2: "Changes from peer review", EC-38, Figure 2, rationale 9. | Nate Poppe | Worth considering | Week 9 |
| PR-02 | Completeness | A user could upload a PGN file missing data such as clock times, since different platforms export different fields. (Team 22) | Create fallback rules for missing values during feature extraction. Added to D2: "Changes from peer review", EC-12, EC-39, rationale 10. | Braden Hayes | Must-fix | Week 9 |

The must-fix item (PR-02) was applied to D2 before submission. PR-01 was also small enough to add now.

## Summary

Criterion with the most feedback: Completeness, which came up in both issues. One of them (PR-01) was also a risk concern.

Top two issues we raised while reviewing other teams:

We raised four issues across two teams. The top two, both rated must-fix:

1. Team 22: Nate Heath, Elliot Warner, and William Thomas (Completeness): when users switch applications with the dial, it isn't defined whether the previous application keeps running or stops, or how its state is kept. We suggested defining the application lifecycle, including state and hardware resources.

2. Team 49: Cameron Pocisk and Jake Skaff (Feasibility and Risk): the Drawing Bridge relies on handing colors to drawing applications, but those apps may not share a way to set the active color. We suggested choosing the first supported apps and confirming each one can have its color set by a program.
