# optibot-test-broad-triggers

OptiBot test repository — Node.js project with broad CI triggers.

## Workflow

Workflow (`ci.yml`) with one job:
- **test**: checkout, setup-node (with cache), npm install, lint, test, build

## Intentional Inefficiencies

| # | Inefficiency | Details |
|---|-------------|---------|
| 1 | No concurrency cancellation | Overlapping runs waste resources |
| 2 | Broad triggers | push/PR to main, no path filters |

Note: dependency caching IS configured via `actions/setup-node` with `cache: npm`.

## Expected OptiBot Behavior

| Strategy | Detection | Static Analysis | Experiment | Expected Result |
|----------|-----------|----------------|------------|----------------|
| Add dependency cache | NOT detected | — | — | Already cached |
| Concurrency cancellation | Detected | Sufficient (skip) | Skipped | Auto-pass |
| Trigger narrowing | Detected | Needs experiment | 1 CI run | Pass if CI succeeds |

## Expected Final State

- 2 discoveries
- 1 optimization PR (concurrency — higher estimated impact)

