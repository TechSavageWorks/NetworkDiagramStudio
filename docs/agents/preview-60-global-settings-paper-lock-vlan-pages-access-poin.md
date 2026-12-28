# Preview.60: global settings, paper lock, VLAN pages, access points

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Preview.60: global settings, paper lock, VLAN pages, access points

Global versus page settings follow one rule everywhere: a global change (All pages) sets the default and replaces that same setting on every page, group or item that had its own (their other settings stay); a later page-only change overrides it again, until the next global change. It applies to the page bar's paper (quickPagePaperLayout with {all}), Paper & print's All pages scope (applyGlobalPaper on Apply, sparing page and group settings edited in the same session), Layout & content drawing defaults (globalOverrides: changed scalar settings are removed from pages, changed panel fields are copied into page panels), the drawing-wide caption corners (per-device corners of a changed caption are removed) and Global text styles (globalTextOverrides removes a changed property from individually edited text of that category). The page bar beside Paper and orientation has #active-page-lock (aria-pressed Locked/Unlocked, disabled for Dynamic) and the #active-page-all tick box; a lock records the page's lockFrame from the rebuild.

Paper & print → Paper layout offers only Optimize for paper and Keep the existing layout. The wireless choices sit in a Wireless pages section (.wireless-paper-options): Wireless layout (adaptive one sheet per switch, readable more sheets for 8 pt AP text, layout as drawn), stored as visible.wirelessFit with the same fitMode as before, plus Wireless stack view.

Global text styles highlight the category being edited on the live preview: settingsPreview's highlight(match, label) marks matching text[data-drawing-key] with data-preview-highlight (orange glyphs with a yellow glow, rotation-safe) and reports the count; opening or focusing a category section calls it.

VLANs and Routing (logicalPages) measures every device section first, then places them in order, one page group at a time (options.groupOf, see Preview.68): a device that does not fit the room left starts the next page whole, unless a later device of the same group fits that room and is drawn there first; only a device taller than a page continues. Concise (compact) typography is 11 px cells, 14 px headings, 24 px column headers and 19 px minimum rows, and its cells and column headers are compactTable.

layout.includeAPs (Layout & content → Show wireless access points on network pages, on the drawing defaults and network pages, and Device order) draws access points and their links on the network pages. Small devices may have captions up to 180 units wide (captionRoom) so short names never break mid-word.

The desktop window reopens at its last size, position and maximized state (WindowPlacement.cs, window.json in %LOCALAPPDATA%\NetworkDiagramStudio, restored only onto a connected screen and clamped to it). The native test host keeps the default window (#if !NDS_TEST_HOST).
