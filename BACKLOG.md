# ThemePilot Backlog

Legal, privacy, security, and release-governance items for `pallattu/themepilot`.

Cross-reference central standards and draft templates in `pallattu/pallattu-governance` (private repository).

## Legal, Privacy, Security, and Release Governance

- [ ] **`TP-01` [P1] Add trademark non-affiliation disclaimer**
  - Add a disclaimer to `README.md` and Marketplace/Open VSX listings using `pallattu/pallattu-governance/templates/THIRD-PARTY-AND-TRADEMARK-NOTICE-DRAFT.md` stating ThemePilot is an independent, personal, noncommercial open-source project not affiliated with or endorsed by JetBrains (IntelliJ IDEA, Darcula, JetBrains Mono), Apple (Xcode), Microsoft (VS Code), Cursor, or Windsurf.
- [ ] **`TP-02` [P1] Verify bundled asset licensing and attribution in packaged VSIX**
  - Add `THIRD_PARTY_NOTICES.md` documenting `fonts/OFL.txt` (SIL Open Font License 1.1 for JetBrains Mono) and `icons/` provenance.
  - Check `.vscodeignore` and packaged `.vsix` archives to confirm `LICENSE` and `fonts/OFL.txt` are included in every release artifact.
- [ ] **`TP-03` [P1] Add `SECURITY.md` vulnerability disclosure policy**
  - Add root `SECURITY.md` based on `pallattu/pallattu-governance/templates/SECURITY-DISCLOSURE-TEMPLATE.md`.
- [ ] **`TP-04` [P2] Add offline / zero-telemetry privacy note**
  - Add a brief accurate privacy note to `README.md` matching `src/extension.js` (offline local theme/icon/font configuration, zero telemetry).
- [ ] **`TP-05` [P2] Complete governance release checklist**
  - Run `pallattu/pallattu-governance/RELEASE-CHECKLIST.md` before publishing VSIX updates to VS Code Marketplace or Open VSX.
