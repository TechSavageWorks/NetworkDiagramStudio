# Agent rules index

The detailed rules that used to live in [`AGENTS.md`](../../AGENTS.md), moved word for word on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole (at most 16,000 characters). Nothing was deleted and these rules still apply. Before you change a feature, search this folder for the feature, file or function you are touching and read what it says.

## Adding a rule

Give a new rule the next free number (rule 1 if `rules/` does not exist yet), put its full text in `rules/` (ten rules per file: `001-010.md`, `011-020.md` ..., each rule headed by `<a id="rule-N"></a>` and `## Rule N: <title>`) and add its line under "Numbered rules" below, in the same pull request. Numbers never change or get reused. To change a moved section, edit its file here. Add a short line to `AGENTS.md` only when every change needs the rule; CI fails when `AGENTS.md` grows past 16,000 characters (`docs/REPOSITORY_STANDARDS.md` section 5).

## Sections still in AGENTS.md

- [Standing release rules](../../AGENTS.md#standing-release-rules)
- [Source map](../../AGENTS.md#source-map)
- [Release checks (owner preference, 2026-12-06)](../../AGENTS.md#release-checks-owner-preference-2026-12-06)
- [Cloud agent handoffs](../../AGENTS.md#cloud-agent-handoffs)

## Numbered rules

None yet.

## Moved sections

- [Working rules](working-rules.md)
- [Build and verify](build-and-verify-1.md)
- [Preview.34 report paper and port maps](preview-34-report-paper-and-port-maps.md)
- [Editor controls and shared thickness](editor-controls-and-shared-thickness.md)
- [Adaptive port-map paper fitting](adaptive-port-map-paper-fitting.md)
- [Wireless paper readability and page decorations](wireless-paper-readability-and-page-decorations-1.md)
- [Port map details, notes and shared inventory sheets](port-map-details-notes-and-shared-inventory-sheets.md)
- [Preview.60: global settings, paper lock, VLAN pages, access points](preview-60-global-settings-paper-lock-vlan-pages-access-poin.md)
- [Preview.61: port map polish, printed sizes, device hierarchy](preview-61-port-map-polish-printed-sizes-device-hierarchy.md)
- [Preview.62: site map, engineer review in the HTML viewer](preview-62-site-map-engineer-review-in-the-html-viewer.md)
- [Preview.63: printed sizes, page names, defaults, connection types](preview-63-printed-sizes-page-names-defaults-connection-type.md)
- [Preview.64: port map marks and spacing, connection key, lock-stable text, caption closeness](preview-64-port-map-marks-and-spacing-connection-key-lock-st.md)
- [Preview.66: whole words, compact paper layouts, captions against their devices](preview-66-whole-words-compact-paper-layouts-captions-agains.md)
- [Preview.68: one VLAN and inventory page per switch or stack](preview-68-one-vlan-and-inventory-page-per-switch-or-stack.md)
- [Preview.69: one cable per port from monitoring exports](preview-69-one-cable-per-port-from-monitoring-exports.md)
