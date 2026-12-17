# NetworkDiagramStudio contributor guide

## Where the full rules are

This file holds only what every change needs. The detailed rules, gotchas and feature notes that used to be here were moved word for word to [`docs/agents/`](docs/agents/README.md) on 2026-12-15; they still apply. **Before you change a feature, search `docs/agents/` for the feature, file or function you are touching and read what it says.** New detailed rules go there too, as numbered rules in `docs/agents/rules/` with a line in [the index](docs/agents/README.md); keep this file under 16,000 characters (CI checks it, `docs/REPOSITORY_STANDARDS.md` section 5).

## Standing release rules

Follow the [shared release standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md#standing-release-rules) for every release. Where this app ships on Windows, build, validate, sign as required, publish, and verify its Windows release before starting the related README, tour, screenshots, or demo. Required release metadata stays in the release path. For apps without a Windows deliverable, ship the primary deliverable first.

Reduce runner wait, reuse only matching verified results, cache pinned dependencies and compiler outputs where safe, and run independent work in parallel. Aim for 5–8 minutes from release start to verified publication where feasible, without skipping required tests, signing, or platform checks.

Read this file, the current development handoff, and the shared standards before editing. [Development handoff](DEVELOPMENT_HANDOFF.md) · [Repository standards](docs/REPOSITORY_STANDARDS.md)

## Source map

| Path | Responsibility |
| --- | --- |
| src/web | Local browser editor, projects, fictional sample and offline HTML entry point. |
| src/web/evidence.mjs, src/web/evidence-identities.mjs, src/web/layout.mjs | Reversible import selection, alias-safe manual-edit/layout references, persisted order and core-page assignments. |
| src/web/imports | Configuration and Auvik parsers, inventory merging, model facts and associated notices. |
| src/web/diagram | Bend-aware orthogonal routing, collision-aware text, physical panels, legends, SVG and native Visio packaging. |
| src/web/reports | Normalized Switchport report inventories, palettes, measured report scenes, validation and supplementary observations. |
| src/web/report-ui.mjs, src/web/report-details.mjs, src/web/report-export.mjs, src/web/report-package.mjs | Report selection/review, vector PDF and resolution-tagged PNG output, and partial-failure-aware report packages. |
| src/web/switchport-import.mjs | Switchport workspace/inventory imports and normalized report evidence, without storing raw configurations. |
| src/web/drawing-edits.mjs, src/web/arrange.mjs, src/web/viewport.mjs, src/web/cable-edit.mjs | Persisted object edits, normalized drag geometry, alignment/distribution and zoom/pan. |
| src/web/connection-layout.mjs, src/web/connection-layout-ui.mjs, src/web/compact-layout.mjs, src/web/core-arrangement.mjs | Bounded reviewable connection organization, saved-layout replay, measured compact placement and the network page arrangement setting. |
| src/web/cable-proximity.mjs | Cached screen-space cable targeting shared by hover, pointer and keyboard editing. |
| src/web/stencil-files.mjs, src/web/stencil-search.mjs, src/web/visio-binary.mjs | Recursive discovery, filtered master selection and bounded legacy picture import. |
| src/web/vendor | Pinned local EMF renderer and its license. |
| src/web/history.mjs, src/web/inline-text.mjs, src/web/snapping.mjs | Project deltas, atomic undo/redo, direct text editing, selection geometry and configurable snapping. |
| src/web/link-styles.mjs, src/web/legend-connections.mjs, src/web/page-options.mjs | Shared cable/legend styling and captions, validated page-number settings and format tokens. |
| src/web/connection-types.mjs, src/web/device-types.mjs, src/web/device-symbols.mjs | Cable/speed presets and validation, inventory roles and editable generic endpoint symbols. |
| src/web/imports/endpoint-hardware.mjs | Sourced server/storage/HCI/platform family recognition without invented sockets; see docs/ENDPOINT_HARDWARE.md. |
| src/web/connection-edit.mjs, src/web/point-tools.mjs, src/web/color-picker.mjs, src/web/port-table.mjs | Port selection/conflicts, normalized box/group movement, solid-color formats/palettes and port table rules. |
| src/web/hardware-composition.mjs | Validated user confirmation of stack members and installed chassis/rear/uplink modules. |
| src/web/document-pages.mjs | Which devices share VLANs and Routing and Port Inventory pages: one per device or stack by default, plus the user's choices (layout.documentPages). |
| src/web/port-map-details.mjs | Port map device details (Switchport builder identity fields, model, IP, MAC) opened by double-clicking a port map device. |
| src/web/diagram/site-map.mjs, src/web/site-map-settings.mjs | Site map page: hardware hierarchy and connections without port detail, and its options (layout.siteMap). |
| src/web/interactive-html.mjs | Offline read-only HTML viewer: page snapshots, search, details panel, cross-page links, path to the edge. |
| src/web/connection-popover.mjs | Editor hover list of every connection a site map line carries (fixed overlay, never exported). |
| src/web/assets/app-icon.svg, desktop/Assets/app.ico | Authored editable vector icon and its multi-size Windows build resource. |
| desktop | Windows Forms/WebView2 host, release policy, verified download and rollback helper. |
| desktop/SwitchportReports | Pinned SwitchPort Diagram Builder engine, normalized-inventory bridge, local fonts/catalog, native report export and dependency notices. |
| scripts | Browser and Windows builds, release packaging, publishing, root guard and optional Visio conversion. |
| scripts/export-test-fixtures.mjs, scripts/check-visio-package.py | Fictional export fixtures and independent OPC, shape-inheritance and port-glue checks, including the native downloaded file. |
| tests | Synthetic parser/layout fixtures and browser engine tests. Windows policy and lifecycle checks live in tests/desktop. |
| docs | Shared standards, hardware support, release intent and notes, dependency notices, and synthetic screenshots. |
| .github/workflows | Pull-request validation and intent-gated preview publication. |

## Release checks (owner preference, 2026-12-06)

The owner wants quick releases with fewer tests. Pull requests and releases run only a quick core set plus the checks for what changed; the full suite runs nightly. This overrides older wording elsewhere in this guide that asks for a check before every release or merge.

- scripts/select-checks.mjs chooses the checks: CORE_NODE (about 25 fast, broad Node test files: imports, evidence, every page family, exports, viewer, reports, editor, updates), CORE_BROWSER (the app opens with the sample, page navigation, properties, site map, HTML viewer), plus every Node test that is changed, imports a changed file directly or is named after a changed module, and every changed browser suite. The native window/update/rollback lifecycle (native-check.ps1) runs when desktop/, tests/desktop/, build-windows.ps1 or package-release.py changed; the native report paper checks when report code changed. The base is the PR base, or the previous release tag for a release.
- build-windows.ps1 (Visio package validation, Switchport integration, binary policy checks), signing and signature verification always run.
- .github/workflows/nightly.yml runs validate.yml with mode full (every Node test, every suite in FULL_BROWSER, both native checks) on main, and skips a night when main has not moved since the last passing full run. Full runs never sign. Run it by hand from Actions when a release needs a full check. A new hosted browser suite must be added to FULL_BROWSER.
- Locally, test what you changed: `node --test $(node scripts/select-checks.mjs | sed -n 's/^node_tests=//p')`. Run the whole suite only when asked or when a nightly run failed.

## Cloud agent handoffs

For Claude Code and Codex Cloud, follow the [shared handoff standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md). Record approved project scope in the issue or draft PR before editing. Push small, reviewed checkpoints during the work and before long builds; include actual test results, blockers, and the next step. Have one writer per task branch, and preserve this repository’s existing release rules. The GitHub checkpoint captures pushed work only.

## Moved topics

- [Working rules](docs/agents/working-rules.md)
- [Build and verify](docs/agents/build-and-verify-1.md)
- [Preview.34 report paper and port maps](docs/agents/preview-34-report-paper-and-port-maps.md)
- [Editor controls and shared thickness](docs/agents/editor-controls-and-shared-thickness.md)
- [Adaptive port-map paper fitting](docs/agents/adaptive-port-map-paper-fitting.md)
- [Wireless paper readability and page decorations](docs/agents/wireless-paper-readability-and-page-decorations-1.md)
- [Port map details, notes and shared inventory sheets](docs/agents/port-map-details-notes-and-shared-inventory-sheets.md)
- [Preview.60: global settings, paper lock, VLAN pages, access points](docs/agents/preview-60-global-settings-paper-lock-vlan-pages-access-poin.md)
- [Preview.61: port map polish, printed sizes, device hierarchy](docs/agents/preview-61-port-map-polish-printed-sizes-device-hierarchy.md)
- [Preview.62: site map, engineer review in the HTML viewer](docs/agents/preview-62-site-map-engineer-review-in-the-html-viewer.md)
- [Preview.63: printed sizes, page names, defaults, connection types](docs/agents/preview-63-printed-sizes-page-names-defaults-connection-type.md)
- [Preview.64: port map marks and spacing, connection key, lock-stable text, caption closeness](docs/agents/preview-64-port-map-marks-and-spacing-connection-key-lock-st.md)
- [Preview.66: whole words, compact paper layouts, captions against their devices](docs/agents/preview-66-whole-words-compact-paper-layouts-captions-agains.md)
- [Preview.68: one VLAN and inventory page per switch or stack](docs/agents/preview-68-one-vlan-and-inventory-page-per-switch-or-stack.md)
- [Preview.69: one cable per port from monitoring exports](docs/agents/preview-69-one-cable-per-port-from-monitoring-exports.md)
