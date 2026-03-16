# Change Management Process

## Objective

Reduce change-related incidents while maintaining delivery velocity.

## Change Categories

| Category | Risk | Approval |
|---|---|---|
| Standard | Low | Pre-approved pattern |
| Normal | Medium | Team lead approval |
| High-risk | High | Explicit SRE + owner approval |

## Required Controls

- Staged rollout (canary or percentage)
- Defined rollback plan
- Success and abort criteria
- Change window and owner

## Freeze Rules

- Trigger reliability freeze if error budget is exhausted.
- Allow only P0 and security changes during freeze.
