# AI Town upstream provenance

- Upstream: https://github.com/a16z-infra/ai-town
- Project-owned fork: https://github.com/gentt1024/ai-town
- Pinned commit: `7b242334bfbfef02f7718bded120d431e8f307df`
- Pull date: 2026-07-11
- Code license: MIT; see [`LICENSE`](LICENSE), copyright 2023 a16z-infra.

## Third-party assets

The MIT code license does not establish reuse rights for every bundled or referenced asset. The upstream README separately credits tilesheets and UI/pixel artwork from George Bailey, hilau, ansimuz, and Mounir Tohami. Review the original asset pages and their terms before redistributing or adapting those assets.

## Synchronizing from upstream

Fetch and review an upstream revision explicitly. Then detach at that exact baseline, update this provenance record, and create a documentation-only fork commit directly on top of the reviewed baseline before updating the root submodule pointer:

```bash
git -C experiments/ai-town-improv fetch https://github.com/a16z-infra/ai-town.git <upstream-commit>
git -C experiments/ai-town-improv checkout --detach <upstream-commit>
# Update UPSTREAM.md with the new baseline, pull date, license, and asset review.
git -C experiments/ai-town-improv add UPSTREAM.md
git -C experiments/ai-town-improv commit -m "docs: record upstream provenance"
baseline_short=$(git -C experiments/ai-town-improv rev-parse --short <upstream-commit>)
provenance_ref="refs/heads/codex/upstream-${baseline_short}"
test -z "$(git -C experiments/ai-town-improv ls-remote origin "${provenance_ref}")"
git -C experiments/ai-town-improv push origin HEAD:"${provenance_ref}"
git -C experiments/ai-town-improv merge-base --is-ancestor <upstream-commit> HEAD
git add experiments/ai-town-improv
```

Before staging the root gitlink, also confirm `git -C experiments/ai-town-improv rev-parse HEAD^` equals `<upstream-commit>`. Treat each `codex/upstream-<baseline-short-sha>` ref as immutable: if the existence check fails, stop and review the already-published provenance commit instead of overwriting it. Do not move the approved baseline implicitly with a branch checkout or `git submodule update --remote`, and do not check out the baseline without recreating the provenance commit because that would discard `UPSTREAM.md`.
