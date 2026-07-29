# Fork maintenance

This clone tracks **upstream [nkarasiak/qgis-mcp](https://github.com/nkarasiak/qgis-mcp)**
for use with `pbs_gis` / the PBS cartography workflows. The goal is to
stay **as close to upstream as possible** — carry the fewest local patches, push
genuinely useful fixes upstream as PRs, and sync regularly.

> **Remotes (corrected 2026-07-29 — the previous description was wrong):**
> `origin` = `Gunther-Schulz/qgis-mcp` (the fork; **pushable**, and where branches
> for upstream PRs live). `upstream` = `nkarasiak/qgis-mcp` (**not** pushable).
> Sync commands therefore fetch and rebase against `upstream/main`; rebasing onto
> `origin/main` would replay our work onto our own fork and silently do nothing.

The archive branches on the fork (`dev`, `feat/high-value-tools`,
`fix/installer-deps`, `fix/desync-on-recv-error`) hold a Feb–May 2026 development
wave that is part-absorbed upstream (desync fix shipped v0.3.1 via PR #7 applied
manually; QGIS4/Qt6 + render_map fixes landed v0.6–v0.7) and is otherwise not in
daily use — pbs-gis depends on upstream directly, QGIS loads this clone's `main`.
Do not rebase whole archive branches; if a capability from them is ever missed,
cherry-pick that one feature and open a fresh PR upstream.

`main` carries the carried patches on top of `upstream/main` and is what QGIS
loads. Branches named `pr/*` are rebased onto `upstream/main` for proposing
upstream and deliberately **exclude this file**, which does not exist upstream —
so never `git reset main` onto a `pr/*` branch without restoring it.

## Carried patches (on top of upstream)

Local fixes not yet in upstream. Each is proposed as a PR (see below); when a PR merges,
**drop the patch** on the next upstream sync.

| # | Patch | Commit | Upstream PR | Status |
|---|-------|--------|-------------|--------|
| 1 | Multi-instance support: `QGIS_MCP_INSTANCES` + per-instance connection pool/lock, `instance` parameter on every tool, `list_qgis_instances` | `c648adf`, `0cdd4d0`, `b714f2b` (branch `pr/multi-instance`) | [#28](https://github.com/nkarasiak/qgis-mcp/pull/28) | Carried — PR open 2026-07-29 |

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
      git fetch upstream
      git log --oneline HEAD..upstream/main    # new upstream commits?
      git rebase upstream/main                  # replay our carried patches on top
      uv run --no-sync pytest tests/ -q         # must stay green
      git push --force-with-lease origin main   # main is rewritten by the rebase
      ```
      Resolve conflicts; if a carried patch is now upstream, drop it during the rebase.
- [ ] **Plugin reinstall** — after a sync, `python install.py` so the QGIS profile picks up
      the new plugin code (the install is a symlink to this repo, so usually just restart QGIS).

## Why keep the fork thin

Every local change to `qgis-mcp` makes the next upstream sync harder. Prefer, in order:
1. Put logic in `gis_utils` (which we own) rather than patching `qgis-mcp`.
2. If a plugin-level fix is unavoidable, make it upstream-worthy and open a PR.
3. Only then carry it as a local patch — and track it in the table above.
