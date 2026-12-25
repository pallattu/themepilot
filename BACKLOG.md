# ThemePilot Backlog

Legal, privacy, security, and release-governance items for `pallattu/themepilot`.

Cross-reference central standards and draft templates in `pallattu/pallattu-governance` (private repository).

## Legal, Privacy, Security, and Release Governance

- [x] **`TP-01` [P1] Add trademark non-affiliation disclaimer** *(Added disclaimer to `README.md` and `THIRD_PARTY_NOTICES.md`.)*
  - Add a disclaimer to `README.md` and Marketplace/Open VSX listings using `pallattu/pallattu-governance/templates/THIRD-PARTY-AND-TRADEMARK-NOTICE-DRAFT.md` stating ThemePilot is an independent, personal, noncommercial open-source project not affiliated with or endorsed by JetBrains (IntelliJ IDEA, Darcula, JetBrains Mono), Apple (Xcode), Microsoft (VS Code), Cursor, or Windsurf.
- [x] **`TP-02` [P1] Verify bundled asset licensing and attribution in packaged VSIX** *(Added `THIRD_PARTY_NOTICES.md` and verified `.vscodeignore` preserves `LICENSE`, `fonts/OFL.txt`, `THIRD_PARTY_NOTICES.md`, and `SECURITY.md`.)*
  - Add `THIRD_PARTY_NOTICES.md` documenting `fonts/OFL.txt` (SIL Open Font License 1.1 for JetBrains Mono) and `icons/` provenance.
  - Check `.vscodeignore` and packaged `.vsix` archives to confirm `LICENSE` and `fonts/OFL.txt` are included in every release artifact.
- [x] **`TP-03` [P1] Add `SECURITY.md` vulnerability disclosure policy** *(Added root `SECURITY.md`.)*
  - Add root `SECURITY.md` based on `pallattu/pallattu-governance/templates/SECURITY-DISCLOSURE-TEMPLATE.md`.
- [x] **`TP-04` [P2] Add offline / zero-telemetry privacy note** *(Added note to `README.md`.)*
  - Add a brief accurate privacy note to `README.md` matching `src/extension.js` (offline local theme/icon/font configuration, zero telemetry).
- [x] **`TP-05` [P2] Complete governance release checklist** *(Verified MIT `LICENSE`, `fonts/OFL.txt`, `THIRD_PARTY_NOTICES.md`, and `SECURITY.md`.)*
  - Run `pallattu/pallattu-governance/RELEASE-CHECKLIST.md` before publishing VSIX updates to VS Code Marketplace or Open VSX.
