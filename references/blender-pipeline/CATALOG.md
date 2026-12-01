# Catalog: upstream Blender skills

Reference only. Nothing here is installed, vendored or run by this template.

## Source

| Field | Value |
|---|---|
| Repository | [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) |
| Reviewed revision | `ab601e27a247c18773924188eb580f81c561b249` (2026-11-27) |
| Newer commits seen | Up to `e21818b` (2026-12-01): a Windows Git Bash path fix in `run_in_blender.py`, a Codex install path and an `npx` installer (release 1.4.0). None of them adds a subprocess timeout or changes the installer's `rm -rf` (see [SECURITY.md](SECURITY.md)). Re-review before pinning a newer revision. |
| Licence | MIT, `Copyright (c) 2026 EL4CTEO` (from `LICENSE`). Keep that notice with any copied part. |
| Reviewed on | 2026-12-01, by reading the files at the revision above. No Blender was run. |

Files read: `README.md`, `LICENSE`, `skills/*/SKILL.md` front matter, `skills/blender-core/SKILL.md`, `skills/blender-core/scripts/run_in_blender.py`, `install/install.sh`, `skills/blender-export-pipelines/scripts/export_asset.py`, `skills/blender-asset-qa/scripts/review_shots.py`, `tests/run_all.py`, `tests/test_core.py`, `.github/workflows/ci.yml`.

## Requirements, as upstream states them

- **Blender 5.2 LTS or newer**, "verified on 5.3" (`README.md`).
- Host-side wrapper: **Python 3.9+**, no `bpy` needed on the host (`run_in_blender.py` docstring).
- Blender is found from `$BLENDER_EXE`, then `PATH`, then standard install folders, newest version wins (`run_in_blender.py`). Set `BLENDER_EXE` explicitly in CI so the version is never a guess.
- A Blender MCP server is optional: "with one, agents work in your open Blender; without, they run Blender in the background" (`README.md`).
- `blender-pipeline-automation` also names the `bpy` pip module: `pip install bpy==5.3.*` (Python 3.13) "gives `import bpy` in plain Python", with "no UI and no GPU module by default". The upstream scripts' `run()` functions work from it unchanged: `ghost-blender-lab` calls `qa_check`, `mesh_stats`, `review_shots` and `export_asset` that way.

Upstream CI (`.github/workflows/ci.yml`) targets Blender **5.2.3** and **5.3.0**, downloads them from `download.blender.org` **without a checksum check**, and sets `BAS_SKIP_GPU=1`, which skips EEVEE and Workbench renders. That shows the intended test setup. It is not proof that those runs pass, and not proof that the binaries are reachable from your runner. The official download pages could not be reached from the sandbox where this was written, so the URL pattern and checksums are **unverified here**: the first project job must download from the official site, check the published SHA-256, and print `blender --version` before doing anything else.

## The 28 skills, grouped

| Group | Skills |
|---|---|
| Foundation and automation | `blender-core` (read first; routes to the others), `blender-scene-setup`, `blender-pipeline-automation`, `blender-addon-development`, `blender-workflow-recipes` |
| Modelling | `blender-hardsurface-modeling`, `blender-sculpting`, `blender-retopology-uv`, `blender-geometry-nodes`, `blender-environment-kits` |
| Surfaces | `blender-pbr-materials`, `blender-texturing`, `blender-texture-baking`, `blender-stylized-npr` |
| Characters and motion | `blender-character-rigging`, `blender-facial-shapekeys`, `blender-hair-grooming`, `blender-clothing`, `blender-animation` |
| Look and scene | `blender-lighting-lookdev`, `blender-time-of-day`, `blender-weather-fx`, `blender-simulation`, `blender-rendering`, `blender-video-editing` |
| Delivery | `blender-game-optimization`, `blender-export-pipelines`, `blender-asset-qa` |

## Starter set for a first static prop

| Skill | Why | Scripts it brings |
|---|---|---|
| `blender-core` | How to run `bpy` headless, 5.x API changes, the "verify before done" rules | `run_in_blender.py`, `env_report.py` |
| `blender-scene-setup` | Units, scale, naming (`SM_`, `M_`), origins | `scene_audit.py` |
| `blender-hardsurface-modeling` | Blockout to detail, modifier stacks, shading | `apply_stack.py` |
| `blender-pbr-materials` | Principled BSDF values that survive glTF export | `build_pbr_material.py` |
| `blender-game-optimization` | Triangle, material and texture budgets for web and mobile | `mesh_stats.py`, `make_lods.py` |
| `blender-export-pipelines` | Export presets and a parsed GLB summary | `export_asset.py` |
| `blender-asset-qa` | The mandatory geometry gate and review images | `qa_check.py`, `review_shots.py` |

Add `blender-retopology-uv`, `blender-texturing` and `blender-texture-baking` when the brief asks for textures. Add `blender-character-rigging` and `blender-animation` only for an animated asset. A toon look for a three.js game: `blender-stylized-npr`, then check the result in the app, since Blender materials do not all survive glTF export.

## Export presets worth knowing (from `export_asset.py`)

- `gltf`: plain GLB. **Use first.**
- `web`: GLB with meshopt compression and WebP textures (quality 85). Needs a loader set up for meshopt (and WebP support); adopt only after testing the app's loader.
- `--draco`: Draco mesh compression instead of meshopt. Needs a Draco decoder in the app.
- `godot`, `unity`, `unreal`, `roblox`, `usd` presets exist for other engines.

The exporter reports, per file, whether it exists, its size in KB and, for GLB, a parsed summary (meshes, materials, images, animations, skins, extensions). That is a useful first check, not full validation: see [QA.md](QA.md).
