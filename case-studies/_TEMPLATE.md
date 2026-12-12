# [Project name — what it does in five words]

| | |
|---|---|
| **Client** | [Industry + size, never the name, e.g. "Immigration agency, ~40 staff"] |
| **My role** | [Solo / lead / part of team; what you owned] |
| **Timeline** | [e.g. 20 development days, Mar–Apr 2026] |
| **Stack** | [Main tools] |
| **Status** | [Live / in pilot / delivered / in progress: be honest] |

## Problem
What was the business doing by hand, what did it cost them, and why did it matter now? One paragraph, in their words.

## Constraints
Budget, data sensitivity, existing tools that had to stay, team skill level, deadlines.

## Architecture
```mermaid
flowchart LR
  A[Source] --> B[Processing] --> C[(Storage)] --> D[Output]
```
Two or three sentences on why it's shaped this way.

## AI integration
- **Where the model sits:** which decision it makes, and why that step needs judgment and not a rule.
- **Input / output contract:** the schema it must return; how output is validated.
- **Failure handling:** what happens when the model is wrong, slow, or unavailable.
- **Human in the loop:** who reviews what, and when.

## Deployment
Hosting, environments, secrets handling, how updates ship, monitoring.

## Results
Only numbers you can defend. Prefer before → after.
- [Metric]: [before] → [after]
- [Metric]: [before] → [after]

## What I'd do next
One or two honest improvements. It shows judgment.

## Proof available on request
[Screen-share of repo / live demo / screenshots / client reference]
