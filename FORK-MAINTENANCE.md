# Fork maintenance

This clone tracks **upstream [nkarasiak/qgis-mcp](https://github.com/nkarasiak/qgis-mcp)**
(`origin`) for use with `pbs_gis` / the PBS cartography workflows. The goal is to
stay **as close to upstream as possible** — carry the fewest local patches, push
genuinely useful fixes upstream as PRs, and sync regularly.

**The `fork` remote (`Gunther-Schulz/qgis-mcp`) is a frozen archive** (decided
2026-07-27): its branches (`dev`, `feat/high-value-tools`, `fix/installer-deps`,
`fix/desync-on-recv-error`) hold a Feb–May 2026 development wave that is
part-absorbed upstream (desync fix shipped v0.3.1 via PR #7 applied manually;
QGIS4/Qt6 + render_map fixes landed v0.6–v0.7) and otherwise not in daily use —
pbs-gis depends on upstream directly, QGIS loads this clone's `main`. Nothing new
is developed on the fork. If a capability from those branches is ever missed,
cherry-pick that one feature and open a fresh PR upstream — do not rebase whole
archive branches.

> The `origin` remote still points at `nkarasiak/qgis-mcp` (upstream). We cannot push
> there. Our own fork/patches live locally (and, once set up, on a `Gunther-Schulz/qgis-mcp`
> remote). Never `git push origin` here.

## Carried patches (on top of upstream)

Local fixes not yet in upstream. Each is proposed as a PR (see below); when a PR merges,
**drop the patch** on the next upstream sync.

| # | Patch | Commit | Upstream PR | Status |
|---|-------|--------|-------------|--------|
| 1 | Multi-instance support: `QGIS_MCP_INSTANCES` + per-instance connection pool/lock, `instance` parameter on every tool, `list_qgis_instances` | _see `feat/multi-instance`_ | _not yet proposed_ | Carried — PR candidate |

Previously carried, now upstream (dropped on the 2026-07-27 sync):
- `set_layer_order` tree-reorder fix — merged as upstream PR #19.
- `protocol.py` extraction — merged as upstream PR #20.

Both patches are AI-authored (Claude, in a Claude Code session) — disclosed in the commit
trailers and the PR bodies.

Reverted / not carried:
- `add_web_layer` `position` param — redundant with `gis_utils.qgis_bridge.add_wms_layer`
  (which already inserts WMS basemaps at the tree bottom). Kept out of the fork on purpose.

## Periodic check (do this every few weeks)

- [ ] **PR status** — are the upstream PRs merged, or are there review questions? Respond to
      questions; when a PR merges, remove that row above and drop the patch on the next sync.
- [ ] **Upstream sync** — pull in new upstream work:
      ```sh
      git fetch origin
      git log --oneline HEAD..origin/main      # new upstream commits?
      git rebase origin/main                    # replay our carried patches on top
      uv run --no-sync pytest tests/ -q         # must stay green
      ```
      Resolve conflicts; if a carried patch is now upstream, drop it during the rebase.
- [ ] **Plugin reinstall** — after a sync, `python install.py` so the QGIS profile picks up
      the new plugin code (the install is a symlink to this repo, so usually just restart QGIS).

## Why keep the fork thin

Every local change to `qgis-mcp` makes the next upstream sync harder. Prefer, in order:
1. Put logic in `gis_utils` (which we own) rather than patching `qgis-mcp`.
2. If a plugin-level fix is unavoidable, make it upstream-worthy and open a PR.
3. Only then carry it as a local patch — and track it in the table above.
