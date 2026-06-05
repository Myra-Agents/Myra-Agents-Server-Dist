# Myra Agents — Server Dist

Public **distribution channel** for the prebuilt `myra-server` sidecar binary.

The server source is private ([Myra-Agents-Server](https://github.com/Myra-Agents/Myra-Agents-Server)).
This repo holds only compiled binaries so the open-source desktop app can
download its sidecar without auth. Each `server-v*` release carries
`myra-server-<triple>[.exe]` + `.sha256` for every supported platform,
published by the server repo's `release-server.yml`. The app pins a version in
`server-version.json` and fetches it via `scripts/build-sidecar.mjs`.

Do not commit by hand — releases are produced by CI.
