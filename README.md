# Myra Agents — Server distribution

Public **distribution channel** for the prebuilt `myra-server` sidecar binary.

This repo holds **no source code** — the server is a Rust/Bun binary whose source
lives in the private [`Myra-Agents-Server`](https://github.com/Myra-Agents/Myra-Agents-Server)
repo. Each server release is compiled by that repo's CI and published **here as
[GitHub Release](https://github.com/Myra-Agents/Myra-Agents-Server-Dist/releases)
assets**, so the public desktop app can download a ready-to-run binary without
needing access to the private source.

> **Myra** is Swedish for *ant*. The server is the worker each desktop app
> supervises locally — this repo is just where its prebuilt body ships from.

## What's here

Nothing in the tree but this README. Everything that matters is on the
**Releases** tab: one binary per host platform, plus a checksum sidecar.

### Release assets

Tag: `server-vX.Y.Z`. Per release, one asset per platform target triple:

| asset                                       | platform              |
|---------------------------------------------|-----------------------|
| `myra-server-aarch64-apple-darwin`          | macOS (Apple Silicon) |
| `myra-server-x86_64-unknown-linux-gnu`      | Linux (x86_64)        |
| `myra-server-aarch64-unknown-linux-gnu`     | Linux (ARM64)         |
| `myra-server-x86_64-pc-windows-msvc.exe`    | Windows (x86_64)      |
| `myra-server-<triple>[.exe].sha256`         | checksum for each binary above |

The base name **must** be `myra-server-<rust-host-triple>` (+ `.exe` on Windows)
— Tauri's `externalBin` resolves a sidecar by appending the host triple, and the
app's downloader derives the same name from `rustc -Vv`. Don't rename assets.

## How the app consumes it

The public [`Myra-Agents`](https://github.com/Myra-Agents) app fetches the pinned
binary at build time via `scripts/build-sidecar.mjs`, driven by its
`server-version.json`:

```jsonc
{
  "repo": "Myra-Agents/Myra-Agents-Server-Dist",
  "version": "server-v0.3.0"
}
```

The script downloads `https://github.com/<repo>/releases/download/<version>/myra-server-<triple>`,
verifies the `.sha256` when present, and drops the binary into
`src-tauri/binaries/` for Tauri to bundle. Overridable per-machine with
`MYRA_SERVER_VERSION` / `MYRA_SERVER_REPO` / `MYRA_SERVER_BASE_URL`.

From the dev workspace:

```bash
./dev.sh sidecar     # fetch the prebuilt binary for this host
```

## Publishing a release

Releases are **automated from the private server repo** — don't upload assets
here by hand. On a server release the server CI:

1. compiles `myra-server` for each target triple,
2. computes each binary's `.sha256`,
3. creates the `server-vX.Y.Z` Release **in this repo** and uploads the assets.

Then bump `server-version.json` in the app repo to the new tag.

## Security

These binaries are public. Every asset ships with a `.sha256`; the app verifies
it before bundling. Only releases cut by the server repo's CI are trustworthy —
treat manually uploaded assets as suspect.
