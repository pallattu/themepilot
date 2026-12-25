# AGENTS.md

Repository layout, packaging workflow, and governance rules for `pallattu/themepilot`.

## Overview

ThemePilot is an offline VS Code, Cursor, and Windsurf extension providing IDE-inspired color themes, file icons, and bundled JetBrains Mono typography presets (`Pallattu.themepilot`).

## Repository Layout

- `src/` - Extension activation and font/theme preset commands (`src/extension.js`).
- `themes/` - Color theme JSON definitions.
- `icons/` - File icon theme definition (`idea-icons.json`) and SVG assets.
- `fonts/` - Bundled JetBrains Mono font files and `OFL.txt` (SIL Open Font License 1.1).
- `media/` - Extension icon (`media/icon.png`) and Marketplace assets.
- `package.json` - Extension manifest (`publisher: "Pallattu"`, `license: "MIT"`).

## Commands and Packaging

- `npm run package` - Runs `npx --yes @vscode/vsce package --no-dependencies` to build a `.vsix` archive.
- Verify packaged `.vsix` contents include `LICENSE`, `fonts/OFL.txt`, themes, icons, and `media/icon.png`, and exclude scratch or local files.

## Standards

- Keep the extension local, offline-first, deterministic, and MCP-free with zero telemetry.
- Preserve `LICENSE` (MIT) and `fonts/OFL.txt` (SIL OFL 1.1) verbatim.
- Verify third-party brand references carry clear trademark non-affiliation disclaimers.

## Legal, Privacy, Security, and Release Governance

Cross-reference central governance standards in `pallattu/pallattu-governance` (private repository).

- **Assess impact on feature changes:** Whenever introducing or modifying features that affect data collection, logs, cookies, OAuth/auth, AI or external APIs, third-party dependencies, bundled fonts/icons/assets, hosted endpoints, UI legal copy, or network/system privileges, assess the privacy, security, licensing, and legal implications before merging.
- **Brand and operator accuracy:** Keep brand separation between **Pallattu** (`pallattu.dev`, open-source software and technology projects) and **Kootayma** (`kootayma.com`, Christian community applications). Both are personal, noncommercial initiatives operated by Jacob George, not registered legal entities (never describe either as an LLC, corporation, or registered nonprofit).
- **Strict constraints:** Preserve existing licenses and copyright notices verbatim. Do not introduce monetization, advertisements, or donations. Do not introduce inaccurate privacy claims. Verify legal and privacy documentation for accuracy against runtime behavior before publishing.
- **Pre-release verification:** Before cutting a release or deploying user-facing changes, verify legal, privacy, security, and licensing documentation against `RELEASE-CHECKLIST.md` in `pallattu/pallattu-governance`.
