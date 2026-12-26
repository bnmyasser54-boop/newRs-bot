# Upstream provenance

| | |
| --- | --- |
| Project | OasisBot (Silkroad Online automation) |
| Upstream repository | https://github.com/Silkroad-Developer-Community/OasisBot |
| Branch | `v3` |
| Commit imported | `21a5d0ec5369abfac703797c54847f17d9dbcedb` — *"Use WebP throughout"* |
| Date imported | 2026-12-26 |
| Upstream `main` at import time | `e0c3aa693b924627f4fa38ba58857904c8a1bb6a` |
| Application version | `2.10.1` (from `Application/OasisBot/OasisBot.csproj`) |
| License | AGPL-3.0-only (`LICENSE` retained, unchanged) |
| Import method | `git clone --branch v3 --single-branch`, working tree copied without `.git` |

The v3 branch is the one announced as a rewrite: SDUI/WinForms removed in favour
of a Manager/Worker architecture with a web dashboard, an enhanced map with
navmesh/POI/teleports, and a new Leveling plugin. Its own README warns that it
"introduces many breaking features, breaks the previous usage flow, promises no
migrations".

## What this repository adds on top of upstream

Nothing in the bot's source code was modified. Only build tooling and docs:

| File | Purpose |
| --- | --- |
| `.github/workflows/build.yml` | CI build: MSBuild `Release\|x86`, Win32 `XigncodeHost`, dashboard deploy, portable zip, optional Inno Setup installer and prerelease |
| `BUILD.md` | How to build (CI and locally on Windows) |
| `UPSTREAM.md` | This file |
| `.gitignore` | appended block for `Build/`, zips, installers, `SHA256SUMS.txt`, `build.log` |
| `README.md` | provenance header + build links above the original upstream notes |
| `.github/upstream-workflows/` | upstream's `release.yml`, `pull_request.yml`, `docs.yml`, `clean_nightlies.yml`, `coderabbit-member-gate.yml` **moved out of** `.github/workflows/` so their scheduled triggers do not fire in this repository (no tags/`commit_log.md`/secrets here); `build.yml` replaces them |

Upstream bot sources were not modified: `scripts/build.ps1`, `scripts/OasisBot.iss`,
`scripts/versioner.py`, `scripts/download_python.ps1`, `AGENTS.md`, the `.sln`,
every `.csproj`/`.vcxproj`, and all C#/JS files are byte-identical to `21a5d0e`.

## Refreshing from upstream

```bash
git clone --branch v3 --single-branch \
  https://github.com/Silkroad-Developer-Community/OasisBot.git /tmp/OasisBot-v3
rsync -a --exclude='.git' /tmp/OasisBot-v3/ ./.
# then re-commit; keep the files listed above
```

Do **not** copy `/tmp/OasisBot-v3/.git` into this repository — it would overwrite
`origin` and `HEAD` with the upstream clone's values.
