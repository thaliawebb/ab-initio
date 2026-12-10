# Plan: Ab Initio: the Java robot code

| | |
|---|---|
| Part of | Robot (not Ultima Ratio) |
| Model | Opus |
| When | Day 1 (setup and drivetrain), then all build season |
| Depends on | WPILib 2027 and 2027 vendor libraries; Kickoff robot design. |
| Feeds | Afterimage, Verdigris; everything that runs on the robot. |

## Summary
The competition robot code in Java on WPILib 2027 and the new SystemCore controller.

## Scope
- New WPILib 2027 Java project (Java 25)
- Drivetrain (likely swerve) with real measurements
- Mechanism subsystems from the Kickoff design
- Hooks for Ultima Ratio projects per Lodestar
- Autonomous routines (RA9)

## Phases
### Day 1
- [ ] Project from the WPILib 2027 template
- [ ] Vendor libraries
- [ ] Drivetrain

### Build season
- [ ] Mechanisms
- [ ] Ultima Ratio integration
- [ ] Tuning on the robot

## Done when
Builds on WPILib 2027, drives in Redwall, passes Rosetta and Crucible.

## Open questions for Kickoff
- Which command framework: Commands V3 or command2?
- Swerve modules and motors?


## Review (by reviewer agents)
Three fresh reviewer agents, none of them the author: **correctness**, **spec** (matches Lodestar, tests are real), **rules and privacy**. Findings must name a concrete failure. The author fixes, reviewers recheck, at most two rounds; anything still disputed goes to Thalia as a decision. A fourth reviewer checks failure behaviour only (sensor dropout, brownout, CAN loss).
Thalia gives the final yes or no to merge; nothing is pushed to `main` without it.

## Rules
See [RULES.md](../RULES.md) (recheck against the 2027 manual at Kickoff). G402/G403 for autonomous.
No student names, emails or driving data in code, commits, logs or test fixtures.

## Agent brief
Work on a branch in this repo. Read Lodestar first (from day 2). Build must pass, Rosetta's tests must pass (from day 2), Crucible must be green (from day 4). Report what is done, what is not, and what the reviewers found.
