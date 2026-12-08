# AGENTS.md

This file provides guidance to agentic coding tools (Claude Code, Copilot Agents, pi, etc.)
operating in the `my_comfy_pod_template` repository.

## Project Overview

A ComfyUI Docker template for RunPod serverless GPU deployment. The repo builds the
container image; model downloads and startup wiring happen inside the container via
shell scripts. There is no Python application code at the repo root — the repo's
"code" is Docker + shell scripts.

## Repository Layout

Tracked:

- `Dockerfile` — single-stage build FROM `behealy/dev-base` (CUDA or CPU variant).
- `docker-bake.hcl` — buildx bake config with three targets (see Build & Release).
- `build.sh` — version bump + git commit/tag/push + `docker buildx bake --push`.
- `VERSION.txt` — source of truth for the release version (currently `0.0.8`).
- `docker-compose.yml` — local dev run (uses the `cpu` profile, image tag pinned to a released version).
- `install_comfyui.sh` — installs a pinned ComfyUI version (git tag) + ComfyUI-Manager into `$COMFYUI_INSTALL_DIR`; skips if `.comfy_version` already matches the target.
- `pre_start.sh` — container entrypoint logic: creates model/workspace dirs, optionally installs ComfyUI (non-baked images), starts ComfyUI on port 3000, optionally loads a model set via `$MODEL_SET_ONSTARTUP`.
- `tools.sh` — shell helpers sourced into the container root shell: `comfy_load_model` (wget with skip-if-exists) plus per-type wrappers (`load_diffusion_model`, `load_clip`, `load_unet`, `load_vae`, `load_text_encoder`, `load_lora`) and per-pipeline shortcuts (`load_qwen_image_models`, `load_wan_t2v_models`, `load_flux_kontext_models`, etc.).
- `extra_model_paths.yaml` — ComfyUI model path mapping, copied to `/extra_model_paths.yaml`.
- `model_manifests/` — JSON model manifests (`flux1_schnell.json`, `sdxl_base.json`) in ComfyUI download shape (`_type` / `downloadSource`). **Nothing in this repo currently reads these files**; they appear to be legacy/reference data.
- `README.md` — currently empty.

Untracked / not in git (do not add):

- `workspace/` — a local copy of a ComfyUI install (mirrors what lands in the container). Gitignored. Contains ComfyUI's own `tests/`, `tests-unit/`, and `pytest.ini` — these belong to upstream ComfyUI, not to this repo.
- `image_env/` — holds `load_models.sh`, which `Dockerfile` copies to `/load_models.sh` and `pre_start.sh` calls with `$MODEL_SET_ONSTARTUP`. **Not tracked here**; a build on a fresh clone will fail on `COPY image_env/load_models.sh`.
- `.comfy_version` — gitignored marker written by `install_comfyui.sh`.

## Build & Release

### Versioned release (the main workflow)

```bash
./build.sh --patch            # bump X.Y.Z -> X.Y.(Z+1), commit, tag, push, build --push
./build.sh --minor            # bump to X.(Y+1).0
./build.sh --major            # bump to (X+1).0.0
./build.sh --dry-run          # show what would happen (still bumps nothing)
```

`build.sh` reads the current version from `VERSION.txt` (or a git tag at HEAD if run
without an increment option), writes the bumped version back to `VERSION.txt`,
commits everything (`chore: release X.Y.Z`), pushes, tags, then exports
`RELEASE=<version>` and runs `docker buildx bake --push`.

Note: the `--commit`/`--tag` flags mentioned in `build.sh`'s usage text are not
actually parsed — commit/tag/push always happen.

### Bake targets (`docker buildx bake`)

`RELEASE` comes from `VERSION.txt` via `build.sh` (the default in `docker-bake.hcl`
can lag behind — don't trust it). All targets are `linux/amd64`:

| Target | Tag | ComfyUI location | Notes |
|---|---|---|---|
| `comfyui` | `behealy/my_comfy_pod:${RELEASE}` | `/workspace/ComfyUI` (installed at runtime by `pre_start.sh`) | ComfyUI on the volume |
| `comfyui-bakedin` | `...:${RELEASE}-bakedin` | `/ComfyUI` (baked into image at build) | CUDA base |
| `comfyui-bakedin-cpu` | `...:${RELEASE}-bakedin-cpu` | `/ComfyUI` | CPU base image `behealy/dev-base:1.0.3-ubuntu2404` |

`COMFYUI_VERSION` (bake arg, default in `docker-bake.hcl`) selects the ComfyUI git
tag to install (e.g. `v0.3.76`).

Gotcha: `docker-bake.hcl` currently has a missing closing quote on the
`comfyui-bakedin-cpu` `BASE_IMAGE` line; fix if a bake parse error appears.

### Local run

```bash
docker compose --profile cpu up   # uses behealy/my_comfy_pod:<pinned>-bakedin-cpu
```

Ports (host:container, all identical): 3001 ComfyUI (note: ComfyUI itself listens on
3000 inside the container per `pre_start.sh`, so the compose 3001:3001 mapping may be
wrong depending on what the base image's `/start.sh` does — verify before changing),
8889 Jupyter (password `JUPYTER_PASSWORD`, default `joopies`), 4040 File Browser,
8001 VS Code server. `./workspace` is mounted to `/workspace`.

## Model Management Flow

1. `pre_start.sh` creates `$COMFY_MODELS_INSTALL_DIR` (= `/workspace/models`) subdirs
   (checkpoints, clip, clip_vision, controlnets, embeddings, loras, upscale_models,
   vae, diffusion_models, unet, text_encoders) and `$WORKSPACE_FOLDER` dirs.
2. `tools.sh` and `/load_models.sh` are sourced into the shell (via `/root/.bashrc`)
   and via `pre_start.sh` for `$MODEL_SET_ONSTARTUP`.
3. Downloads are plain `wget`s into `/workspace/models/<type>/`, skipped if the file
   already exists. Sources are direct Hugging Face `resolve/main` URLs.

To add a model: add a `load_*` call to a pipeline function in `tools.sh` (or a set in
`image_env/load_models.sh` — that file lives outside this repo).

## Development Notes

- Models persist in `/workspace` (mounted volume / RunPod volume), not the image
  (except in `-bakedin` variants where ComfyUI itself is baked in).
- `install_comfyui.sh` re-installs whenever `.comfy_version` != requested
  `COMFYUI_VERSION` (it deletes the install dir).
- Docker layer caching of the model/ComfyUI install is intentional to speed rebuilds.

## Code Style Guidelines

### Shell scripts (the primary code here)
- Shebang `#!/usr/bin/env bash` (or `#!/bin/bash` as in existing files) and
  `set -euo pipefail` where practical (`build.sh` follows this; older scripts don't).
- Quote variable expansions; use `local` in functions.
- Log with the `log_info`/`log_warn`/`log_error` helpers (see `build.sh`).
- Exit 0 on success, non-zero on failure; never fail a script just because an
  optional push (commit/tag) failed — warn instead.

### Python (if added)
- Standard library first, third-party second, local last; 4-space indent; ~88-char
  lines (black-compatible); type hints on functions.
- snake_case modules/functions, CamelCase classes, UPPER_SNAKE_CASE constants.

### JSON manifests
- Keys `snake_case`; follow the existing `model_manifests/*.json` shape
  (`_type`, `downloadSource.default_url` / `downloadSource.huggingface_hub.repo_id`
  + `filename`, optional `local_filename`).

## Testing

There are no tests for this repo's own scripts. ComfyUI's upstream test suites exist
at `workspace/ComfyUI/tests/` and `workspace/ComfyUI/tests-unit/` with markers
(`inference`, `execution`) defined in `workspace/ComfyUI/pytest.ini`, but that tree is
gitignored and belongs to upstream ComfyUI — don't add repo tests there. If you add
tests for this repo (e.g. for `build.sh` version-bumping), create a top-level `tests/`
directory and run with `pytest tests/`.

Practical verification for changes:
- Shell: `bash -n <script>` and run `./build.sh --dry-run` for release-logic changes.
- Docker: `docker buildx bake --print` to validate HCL/targets without building.
