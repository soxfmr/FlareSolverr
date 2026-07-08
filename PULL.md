# Fix: build stealth Chromium for arm64 (v3.7.0 ARM64 startup crash)

## Summary

Fixes the `ghcr.io/smeinecke/flaresolverr:v3.7.0` startup crash on `linux/arm64`. The arm64 image currently falls back to Debian's `chromium 150` package, which `SIGTRAP`s during headless startup. This PR builds the custom stealth Chromium for arm64 (in addition to amd64) so the arm64 FlareSolverr image runs the source-built, source-patched binary instead of the crashing Debian package.

See `ISSUE.md` for the full root-cause analysis and evidence.

## Root cause

Debian's `chromium 150.0.7871.46-1~deb13u1` for `aarch64` hits a `CHECK()`/`SIGTRAP` (exit 133) during browser-process startup, before the remote-debugging port opens. The arm64 FlareSolverr image inherits this package because the custom stealth Chromium — which is built from upstream source with the fork's anti-detection patches and would not carry the Debian regression — is only produced for amd64. v3.6.6 escaped the bug because it was built while Debian still shipped Chromium 148 (which boots cleanly on arm64).

## What changed

### `.github/workflows/build-chromium-split.yml`
- Added an `arch` matrix dimension (`amd64` on `ubuntu-latest`, `arm64` on `ubuntu-24.04-arm`) to the `build` job, so each of `chrome` and `chromedriver` builds for both arches (4 jobs total).
- Made artifact names and ccache keys arch-aware (`chrome-amd64`, `chrome-arm64`, `chromedriver-amd64`, `chromedriver-arm64`).
- Rewrote the `assemble` stage to: assemble per-arch binary sets, smoke-test each built `chrome --version` under the target arch's container, push per-arch tags (`:latest-amd64`, `:latest-arm64`, `:<version>-amd64`, `:<version>-arm64`), then merge them into a multi-arch `:latest` and `:<version>` manifest via `docker buildx imagetools`.
- The smoke-test step runs `chrome --version` under each arch's QEMU emulation, catching wrong-arch artifacts, corrupted binaries, and emulation failures. It does NOT exercise the headless launch path, so it would not catch a startup-time SIGTRAP — but that regression class is now prevented structurally, since arm64 no longer falls back to the Debian chromium package at all.

### `.github/workflows/release-docker.yml`
- Line 99: `linux/arm64/v8` now resolves `CHROMIUM_STEALTH_IMAGE` to the multi-arch `chromium-stealth:latest` instead of the Debian fallback (`python:3.13-slim-trixie`). `linux/386` and `linux/arm/v7` keep the Debian fallback.

### `.github/workflows/build-chromium-selfhosted.yml`
- One-line comment noting `build-chromium-split.yml` is the canonical multi-arch build (no behavior change).

### Not changed
- `Dockerfile` — the existing `custom-chrome` stage already conditionally propagates the stealth binary and sentinel; once arm64 gets a stealth base image, `_is_custom_chromium()` returns True with no Dockerfile edit.
- No Python (`utils.py`, `patcher.py`) — the bug is not in application code.

## Verification

This PR is **CI-only verified**: the arm64 stealth Chromium can only be built by CI on `ubuntu-24.04-arm` (a real source build takes ~7–8h cold; not feasible to run locally).

**Steps to verify (maintainer / reviewer):**

1. On this branch, manually run the **Build Custom Chromium (Split)** workflow (`workflow_dispatch`). It produces the multi-arch `chromium-stealth:latest`. This is the long pole (~7–8h cold, minutes warm with ccache).
2. After it completes, confirm the manifest is multi-arch:
   ```
   docker manifest inspect ghcr.io/smeinecke/chromium-stealth:latest
   # should list both amd64 and arm64 entries
   ```
3. Trigger **Docker release** on this branch (push an empty commit). The arm64 FlareSolverr build now pulls the real stealth image. Pull the resulting arm64 image and run it; expect:
   ```
   INFO  Chrome / Chromium major version: 150
   ...
   INFO  Test successful!
   INFO  Serving on http://0.0.0.0:8191
   ```

**Documented timing window (honest caveat):** the first time **Docker release** runs on this PR, before the manual **Build Custom Chromium (Split)** has published the arm64 stealth image, the arm64 FlareSolverr build will *still fall back to Debian 150 and crash*. That red arm64 check is a timing artifact, not a fix failure — it turns green once the stealth image exists and release-docker is retriggered.

## Checklist

- [x] Branch based on `v3.7.0` (`df818e7`), not `master`
- [x] No Dockerfile change (verified unnecessary)
- [x] No Python change
- [x] `linux/386` and `linux/arm/v7` unchanged (Debian fallback preserved)
- [ ] Multi-arch `chromium-stealth:latest` published (after manual workflow run)
- [ ] arm64 FlareSolverr image boots with `Test successful!` (after stealth image exists)
