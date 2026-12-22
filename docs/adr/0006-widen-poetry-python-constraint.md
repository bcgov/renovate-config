# Widen the Poetry Python constraint with the Python runtime

- Status: accepted
- Deciders: Repository Maintainers
- Date: 2026-12-22

## Context

Renovate never offered updates to the Poetry `python` constraint, such as
`python = ">=3.13,<3.15"`. The preset sets `pinDigests: true` for Poetry, so
Renovate looked for a Git tag named after the new range, found none, and
dropped the update. The CI Python version was still updated, in a PR that could
not pass while the constraint excluded the new version
(e.g. bcgov/nr-hydrometric-rating-curve#468).

## Options Considered

- **Option 1: Only set `pinDigests: false` for the constraint**
  - Why cut: the inherited `replace` strategy gives `>=3.15,<3.16`, in the
    `python dependencies` PR. That fails while CI is still on 3.14, and holds up
    the other updates in the PR.
- **Option 2: Remove `pinDigests` for all Python managers**
  - Why cut: also changes Git-sourced dependencies, which do have digests.
- **Option 3: Also group the constraint with the Python runtime and widen it**

## Decision

Option 3, in one rule that matches only `containerbase/python-prebuild`, the
package name Renovate's Poetry manager gives the `python` constraint.

## Consequences

### Positive
- The constraint and the CI Python version move in the same PR.
- Widening keeps the versions already allowed, so images still waiting out
  `minimumReleaseAge` keep building.

### Negative / Trade-offs
- Repositories that cap Python on purpose will be offered updates, which
  automerge when checks pass. To keep a cap, disable
  `containerbase/python-prebuild` in the repository's own `packageRules`.
- Base images can follow in a later PR, because floating tags such as
  `3.15-slim` restart the 7-day wait each time they are re-pushed.

## References

- https://github.com/bcgov/nr-hydrometric-rating-curve/pull/468
- https://docs.renovatebot.com/configuration-options/#rangestrategy

## Related ADRs

- None
