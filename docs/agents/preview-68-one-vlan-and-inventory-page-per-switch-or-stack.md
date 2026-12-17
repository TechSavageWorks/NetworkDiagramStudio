# Preview.68: one VLAN and inventory page per switch or stack

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Preview.68: one VLAN and inventory page per switch or stack

VLANs and Routing, Port Inventory (builder tables) and Port Inventory - Interfaces start a new page for every device by default. document-pages.mjs decides the page group:
- documentPageKey(project, family, section) is 'shared' for records several devices share, else 'device:' + documentPageAnchor;
- the anchor is the device itself, or the lowest-numbered member of its layout.deviceStacks stack; a listed device that is not a switch, router, firewall or network controller (and not in a stack) takes OTHER_DEVICES ('*other', group 'other'), so servers, printers and other endpoints share pages;
- layout.documentPages ({logical:{id:anchorId}, inventory:{...}}, cleaned by cleanDocumentPages in cleanLayout against known ids) stores the user's choices: a device joins its anchor's page, OTHER_DEVICES puts it with the other devices, an anchor equal to the device keeps it on its own page (also out of its stack's or the other devices'), chains are followed and loops settle on the first id in sort order;
- setDocumentPage stores only choices that differ from the default.

logicalPages takes options.groupOf: a group change starts a new page and the filler takes only devices of the same group. referencePortMaps builds each inventory group separately (its own carry). Both inventory families share the 'inventory' choices; VLANs and Routing keeps its own. The page cache keeps documentPages only for the logical and ports families.

A device of unknown kind imported from its own configuration or show commands (fromConfig/operational) keeps its own page. The editor offers Devices on these pages… in the page list and canvas menus of these pages, and Move to page… opens the same dialog when no network device is selected (documentPagesDialog in app.mjs: one select per device, Own page, With other devices or With another device, Apply as one validated history action through setDocumentPages, which repeats the rows until the choices settle so row order never matters, and Restore default pages). Shared interface sections are named "Shared" in page titles, like VLANs and Routing. Menu actions already run inside task(), so they must not wrap another task() (it returns at once while working). Old table-cell edits ('VLANs and Routing|text|…') still lock device records only when they match a cell of the old single-table layout (hasLegacyCellEdits): page heading edits share that key shape and must not turn off shared grouping.
