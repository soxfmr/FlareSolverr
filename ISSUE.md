# FlareSolverr v3.7.0 crashes on ARM64 (linux/arm64) at startup — Chromium 150 SIGTRAP

## Summary

`ghcr.io/smeinecke/flaresolverr:v3.7.0` fails to start on `linux/arm64`. During `test_browser_installation()` the browser never opens its remote-debugging port and the container exits with `session not created: cannot connect to chrome`. The same setup works on amd64, and `v3.6.6` works on arm64.

## Environment

| | |
|---|---|
| Image | `ghcr.io/smeinecke/flaresolverr:v3.7.0` |
| Platform | `linux/arm64/v8` (aarch64) |
| Chromium | `150.0.7871.46` (Debian `chromium 150.0.7871.46-1~deb13u1`) |
| ChromeDriver | `150.0.7871.46` |
| Host | Docker Desktop on Apple Silicon (also reproduces on Graviton-class hosts) |
| Working reference | `v3.6.6` on the same arch, Chromium `148.0.7778.215` |

## Steps to reproduce

1. `docker pull --platform linux/arm64 ghcr.io/smeinecke/flaresolverr:v3.7.0`
2. `docker run --rm --platform linux/arm64 ghcr.io/smeinecke/flaresolverr:v3.7.0`

## Expected behavior

The container logs `Test successful!` and begins `Serving on http://0.0.0.0:8191` (this is what `v3.6.6` on arm64 does, and what `v3.7.0` does on amd64).

## Actual behavior

```
INFO  Chrome / Chromium major version: 150
INFO  Launching web browser...
INFO  patching driver executable /app/chromedriver
ERROR Error starting Chrome: session not created: cannot connect to chrome at 127.0.0.1:39513
       from chrome not reachable
Exception: Error getting browser User-Agent.
```

## Root cause

Two compounding facts:

**1. Debian's `chromium 150` aarch64 package crashes on headless startup.** The `chromium 150.0.7871.46-1~deb13u1` arm64 binary raises `SIGTRAP` ("Trace/breakpoint trap", exit code 133) during browser-process startup, before the remote-debugging port opens. Verified directly:

```
$ docker run --rm --platform linux/arm64 --entrypoint sh ghcr.io/smeinecke/flaresolverr:v3.7.0 \
  -c '/usr/bin/chromium --headless=new --no-sandbox --disable-gpu \
      --remote-debugging-port=39513 --user-data-dir=/tmp/p --no-first-run about:blank'
Trace/breakpoint trap   # exit code 133
```

The same command with the v3.6.6 image (Chromium 148) stays alive and serves the debug port. The crash is independent of GPU, sandbox, crashpad, and headless flags — every combination still exits 133. A `gdb` backtrace places the trap in the browser main process late in startup (Debian ships without symbols, so the exact `CHECK()` is unnamed). The binary loads cleanly (`--version` works, `ldd` clean), so it is a logic assertion inside 150, absent in 148.

**2. The arm64 FlareSolverr image falls back to that Debian package.** The custom stealth Chromium (a self-built, source-patched binary that would not carry the Debian regression) is only produced for amd64: `chromium-stealth:latest` is single-arch, and `release-docker.yml` injects it only for `linux/amd64`. On arm64 (and 386, arm/v7) the build uses Debian's `chromium` package. v3.6.6 was built when Debian shipped 148 (good); v3.7.0 rebuilt after Debian moved to 150 (broken).

Upstream Chrome-for-Testing publishes no `linux-arm64` build at all, so building the stealth Chromium from source is the only arm64 path.

## Evidence summary

| Test (all inside `--platform linux/arm64` containers) | Result |
|---|---|
| v3.7.0: launch Chromium 150 headless | exit 133 (SIGTRAP), no debug port |
| v3.6.6: launch Chromium 148 headless | alive, debug port responds |
| v3.7.0 + every GPU/sandbox/crashpad flag | still exit 133 |
| v3.7.0 + Chromium downgraded to 148 (via `snapshot.debian.org`) | `Test successful!`, serves on 8191 |
| Debian `trixie-security` arm64 current chromium | `150.0.7871.46-1~deb13u1` (the broken one) |
| Chrome-for-Testing milestone 150 platforms | no `linux-arm64` |

## Proposed fix

Build the custom stealth Chromium for arm64 (in addition to amd64) so the arm64 FlareSolverr image runs the source-built binary instead of the crashing Debian package. See the linked PR.

## Workaround

Until a fixed image is released, arm64 users can stay on `v3.6.6`.
