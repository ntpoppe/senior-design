# Chess Blunder-Risk Analyzer

Braden Hayes, Nate Poppe

CS5001 Senior Design

## Overview

The Chess Blunder-Risk Analyzer is a machine-learning tool for reviewing chess games. A player signs in with their Lichess account and imports between 1 and 50 of their own finished games. The games come straight from Lichess or from an uploaded PGN file. For every move the player made, the system estimates how likely a blunder was, based on position complexity, time pressure, rating, game phase, and features from the Stockfish engine. It then explains each score in plain language.

## Problem Statement

After a game, chess players usually look for their mistakes with an engine evaluation. The engine shows *that* a move lost material or position, but not *why* the position was risky to begin with. As a result, players fix individual moves without learning which kinds of positions and clock situations lead them to blunder, and the same mistakes keep happening.

## Solution

The analyzer works only on completed games. For each game it:

1. Imports and validates the game. Unfinished, non-standard, and duplicate games are rejected.
2. Runs Stockfish over the position before each of the player's moves and builds a feature row for that move.
3. Scores each move with a trained blunder-risk model. The score is an estimated probability, shown from 0 to 100, and every score is saved with the model version that produced it.
4. Picks up to three short, plain-language risk factors for each scored move, for example low remaining clock time or many forcing replies.

The web app shows the three highest-risk moves in each game. On an interactive replay board, it shows the exact position, the risk score, the risk factors, and the move the engine preferred. A Patterns page groups risky moves across the player's games, so they can see what to practice.

## Scope

- **In scope:** Lichess sign-in, Lichess and PGN imports of finished games, per-move risk scores and explanations, game replay, model versioning, and player patterns.
- **Out of scope:** any analysis of a game still in progress, including the "live risk score" in our first project description. We removed it so the tool can't be used to cheat (see the Requirements Document, W-01, and the [Ethics Statement](../Ethics_Statement.md)). Also out of scope: browser overlays, direct chess.com imports, scoring the opponent's moves, and cloud hosting.

## Technology

| Layer | Choice |
|---|---|
| Frontend | Angular and TypeScript |
| Backend | Python, FastAPI |
| Database | PostgreSQL |

## Team

| Member | Responsibilities |
|---|---|
| Nate Poppe | User Interface, Game Import and Validation, Game and Results Storage, sign-in, configuration, logging, documentation |
| Braden Hayes | Chess Feature Extraction, Blunder-Risk Model, Risk Explanation and Analytics, QA, chess domain expertise |

More detail: [Requirements Document](Requirements_Document.md), [Technical Specification](Technical_Specification.md), [User Stories](User_Stories.md).
