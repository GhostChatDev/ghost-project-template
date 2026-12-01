# Blender asset pipeline (optional)

Optional reference kit for projects that want 3D assets (props, environment pieces, later characters) made in Blender by an agent and loaded by the app as a `.glb`. It sits next to `references/motion-stack/`, `references/design-kit/` and `references/product-recipes/` and follows the same rule: **reading this folder authorizes nothing.** No Blender, no MCP server, no scripts and no workflow are installed by it.

Upstream reference: [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills), reviewed at a pinned revision. Details, versions and skill groups: [CATALOG.md](CATALOG.md).

## When to read it

1. Read `PRODUCT.md` and `DESIGN.md` first. They win over everything here.
2. Use this kit only when `PRODUCT.md` explicitly selects **Blender asset production** (for example under *Technology constraints* or *In scope now*). A request for "3D" alone is not a selection: code-built three.js shapes (see `ghost-skills` `art-styles`) need no Blender at all.
3. If `PRODUCT.md` does not select it, ignore this folder.

## Three layers — never report one as all three

| Layer | What it is | Status in Ghost Code today |
|---|---|---|
| 1. Knowledge | The agent reads the right Blender skills and writes a Blender Python script for the asset. | Available: the upstream skills are text an agent can read. |
| 2. Execution | A machine with Blender runs that script and writes the `.glb`. | **Not available in Ghost Code's cloud sandbox** (no Blender binary). Live Blender MCP is also unavailable there (see `references/motion-stack/CATALOG.md` entry 14). A headless GitHub Actions job is a **proposed** path, not built or verified yet. |
| 3. Verification | Geometry and export checks, review images, and the asset loading in the real app. | Defined in [QA.md](QA.md). Each check is reported as passed, failed or **unverified**. |

Until layer 2 exists for a project, the honest deliverable is: the asset brief, the Blender script, and instructions for the person to run it on their own machine with Blender installed — or a code-built placeholder in the app.

## Two ways Blender can run (they are different capabilities)

- **Headless:** `blender -b --factory-startup -P script.py` in the background, on a machine or CI runner that has Blender. This is what a GitHub Actions job would use. Recommended first.
- **Live (MCP):** an MCP server drives a Blender window someone has open. Needs a desktop with Blender running; unavailable in the cloud sandbox. Do not describe it as supported.

## Files

| File | Use it for |
|---|---|
| [CATALOG.md](CATALOG.md) | Upstream source, pinned revision, licence, requirements, the 28 skills in groups, and the starter set. |
| [ASSET.template.md](ASSET.template.md) | Copy to `assets-src/blender/<asset>/ASSET.md` and fill in before any modelling. |
| [QA.md](QA.md) | What "finished" means for an asset, from geometry to the app loading it. |
| [SECURITY.md](SECURITY.md) | Isolation, installer behaviour, file handling and CI workflow rules. |

## Start small

- Load only the skills the asset needs. For a first static prop: `blender-core`, `blender-scene-setup`, `blender-hardsurface-modeling`, `blender-pbr-materials`, `blender-game-optimization`, `blender-export-pipelines`, `blender-asset-qa`. Add UV, texturing or baking only when the brief asks for textures; add rigging and animation only for an animated asset.
- **First proof:** one original low-poly prop, exported as a **plain** `.glb` (the upstream `gltf` preset), loaded in a minimal test scene without console errors. Not a character, a simulation and a cinematic at once.
- Compression (the upstream `web` preset: meshopt + WebP, or `--draco`) comes later, and only after the app's loader has been tested with it.
- Blender is a production tool, never an app dependency. Visitors load the exported `.glb`; they never run Blender.

## Proposed layout in a project that opts in

These paths are a proposal for a project that has selected Blender asset production. They are not created by this template.

| Path | Purpose |
|---|---|
| `assets-src/blender/<asset>/ASSET.md` | The filled brief. |
| `assets-src/blender/<asset>/build.py` | The repeatable Blender script that makes the asset. |
| `tools/blender/upstream.lock.json` | Upstream commit, Blender version, download URL and SHA-256. |
| `tools/blender/vendor/` | Reviewed, pinned copies of only the upstream scripts used, with the upstream `LICENSE`. |
| `.github/workflows/ghost-blender-assets.yml` | A separate, opt-in, time-limited job (rules in [SECURITY.md](SECURITY.md)). Keep it apart from the screenshot workflow until it works. |
| The app's existing public asset folder | Only the final `.glb` files the app loads. Small files are committed; temporary workflow artifacts are never used as production asset URLs. |

## Limits

- This kit was written from a reading of the upstream repository. No Blender was run and no Ghost Code–Blender execution path was tested while writing it.
- Upstream's own CI skips GPU-dependent renders, so a passing upstream run says nothing about render quality. See [QA.md](QA.md).
