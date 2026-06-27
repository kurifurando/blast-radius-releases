# Blast Radius — Releases

Deterministic TypeScript **blast radius** for VS Code: see how many files depend on a symbol before you change it. CodeLens shows `Impact: N files`; click to peek at dependent definitions. Everything runs locally — no network, no telemetry.

This repository contains **release binaries only**. No source code.

## Install

1. Open [Releases](https://github.com/kurifurando/blast-radius-releases/releases).
2. Download the VSIX for your platform (see table below).
3. In VS Code: **Extensions → … → Install from VSIX…** → select the file → **Reload Window**.
4. Open a TypeScript/TSX workspace folder and save a file to refresh the graph.

## Platform downloads

| Platform | VSIX filename |
|----------|---------------|
| Windows x64 | `blast-radius-win32-x64-<version>.vsix` |
| Windows ARM64 | `blast-radius-win32-arm64-<version>.vsix` |
| Linux x64 | `blast-radius-linux-x64-<version>.vsix` |
| Linux ARM64 | `blast-radius-linux-arm64-<version>.vsix` |
| macOS Intel | `blast-radius-darwin-x64-<version>.vsix` |
| macOS Apple Silicon | `blast-radius-darwin-arm64-<version>.vsix` |

## Requirements

- VS Code 1.85+
- TypeScript or TSX project opened as a workspace folder

## Known limitations (v0.1)

- **Save to refresh** — graph reads saved files from disk.
- **TypeScript / TSX only**
- **Named imports** — default, namespace, and dynamic imports are not fully modeled.

## Issues

Report problems via [GitHub Issues](https://github.com/kurifurando/blast-radius-releases/issues).
