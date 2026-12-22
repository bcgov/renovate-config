# Widen Python version constraints with the Python runtime

- Status: accepted
- Deciders: Repository Maintainers
- Date: 2026-12-22

## Context

Renovate dropped updates to Poetry `python` constraints written as version
ranges, such as `python = ">=3.13,<3.15"`. Exact pins such as `3.14.2` were
updated. The preset sets `pinDigests: true` for Poetry, so
Renovate looked for a Git tag named after the new range, found none, and
dropped the update. The CI Python version was still updated, in a PR that could
not pass while the constraint excluded the new version
(e.g. bcgov/nr-hydrometric-rating-curve#468).

`requires-python`, in projects with a committed `uv.lock` or `pdm.lock`, has no
digest lookup and was already updated in the Python runtime PR. The inherited
`replace` strategy changed `>=3.13,<3.15` to `>=3.15,<3.16`, though, which
excludes images and `.python-version` files still waiting on 3.14.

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
package name Renovate's Poetry manager gives the `python` constraint. A second
rule sets only `rangeStrategy: widen` for the `requires-python` dependency type.

## Consequences

### Positive
- The constraint and the CI Python version move in the same PR.
- Widening keeps the versions already allowed, so images still waiting out
  `minimumReleaseAge` keep building.

### Negative / Trade-offs
- Repositories that cap Python on purpose will be offered updates, which
  automerge when checks pass. To keep a cap, disable
  `containerbase/python-prebuild` in the repository's own `packageRules`.
- Exact pins such as `3.14.2` lose their digest updates, and their version
  updates move from the `python dependencies` PR to the `python runtime` PR.
- `==` constraints in `requires-python`, such as `==3.14.*`, are replaced, not
  widened. They still move ahead of images that are waiting.
- `requires-python` is still not updated in projects that declare dependencies
  without a `uv.lock` or `pdm.lock`, including Poetry projects with a
  `[project]` section. Renovate's Poetry manager takes over those files and does
  not extract it.
- Base images can follow in a later PR, because floating tags such as
  `3.15-slim` restart the 7-day wait each time they are re-pushed.

## References

- https://github.com/bcgov/nr-hydrometric-rating-curve/pull/468
- https://docs.renovatebot.com/configuration-options/#rangestrategy

## Related ADRs

- None
