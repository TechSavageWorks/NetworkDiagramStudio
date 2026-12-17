# Preview.62: site map, engineer review in the HTML viewer

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Preview.62: site map, engineer review in the HTML viewer

The Site Map page (family `sitemap`, page name "Site Map", built right after the network pages through the page cache) draws one card per device, explicit stack (layout.deviceStacks) or group, in levels:
- level 0: WAN handoffs (siteHandoffs, the core handoffs) and cloud services;
- then firewalls, routers and switches by breadth-first distance from the edge (one component at a time);
- then everything else one level below the device it connects to.

Cards and connections:
- A card connected to a single device above it (access point groups, single-homed hosts) is a leaf: it sits with that parent. Leaves stand in columns below the parent, fed by spines, or in one column beside it when the parent also has devices further down.
- Access points of one switch share a card by default; other endpoints may be grouped by type and switch, or either may be left out.
- One orthogonal line per pair of cards carries every link between them. It is coloured by the most common connection type and captioned with count, speed and LAG, or port names. Its width is the shared style width, or the line's own saved width (`Site Map|line|<pair>`).
- Card names, detail lines and captions are text with stable keys (`Site Map|node|<id>|name`, `|detail|<field>`, `Site Map|link|<pair>`). Saved wording, sizes and positions are honoured when cards are measured, and Global text styles map them to device names, device details and link labels.
- A moved card keeps its spot and its lines become direct elbows; untouched cards keep the automatic layout.

Layout:
- Rows wrap the longest level toward the page shape.
- Bands between rows hold ordered tracks (pins inside another run's span decide which is above). Runs pass between cards of the rows in between.
- Direction is automatic (left to right only when it is clearly closer to the page shape on a dynamic page), top to bottom, or left to right.
- A fixed drawing page tries both directions, with the connection key above or in a left column, and keeps the largest scale that fits (text never below 8 units; line widths scale with the map). Only when nothing fits does the whole map shrink to the page, and the readability notice then reports the printed size.

Site map options (#site-map-options, shown on the site map) store only non-default values in layout.siteMap:
- `details`: role, model, platform, ip, ports, vlans, serial, mac, notes;
- `accessPoints`: grouped, each or hidden;
- `endpoints`: each, grouped or hidden;
- `linkLabels`: speed, ports or none;
- `direction`: auto, down or right;
- `wan`;
- `unconnected`.

cleanLayout keeps these settings. The page cache keeps textStyles and siteMap only for the site map family. Cards are native Visio groups with glued connectors and per-size masters. Leaf lines carry siteMapLeaf.

The SVG adds scene-derived data for the viewer:
- data-device-kind, and data-device-members on group and stack cards;
- data-owner on device captions (titleOwner, deviceTextOwner or deviceOwner);
- data-speed and data-link-count on cables;
- data-offpage-device and data-offpage-page on off-page tags.

Connection layers (preview.72, Auvik-style): a site map line is dashed when every link it carries is inferred or unverified (status), dotted when every one is wireless and dash-dot when every one is a VPN (type name or media text: wireless, Wi-Fi, WLAN, 802.11, mesh / VPN, IPsec, WireGuard, GRE, SD-WAN, tunnel); a confirmed or observed link keeps the line solid. path.linePattern carries it; linePatternDashes (scene.mjs) sizes the dashes from the painted width for SVG stroke-dasharray and the PDF dash operator, and Visio connectors take a local LinePattern cell (2, 3, 4) instead of the legend-referenced one. A LINE STYLES row under the link colors lists only the patterns in use, drawn as short native bars. Every line carries siteMapConnections (each link's ids, ports, device names, type, speed, inferred), written as data-connections; hovering a line lists them in the editor (#connection-popover, connection-popover.mjs) and in the viewer (#popover), and the viewer's line details list them all. Grouped and stacked cards carry a count badge (rounded rect and text children on the icon corner, at least 8 units).

The interactive HTML export carries each page's display name, stable `key` and SVG, nothing else. The viewer adds:
- a details panel (#details): device captions, connections with ports, type and speed, the far device, and the pages showing it; cable ends; connection-type lists; off-page continuations;
- dimming of unrelated items (#dim);
- Path to the network edge (shortest cable path on the page to a firewall, router, WAN handoff or cloud service);
- Back (#back, Alt+Left) and page keys `[` `]`, with `/` focusing search;
- device results first in search;
- `#page=N&device=ID` links, followed on load and on hash change.

#inspection stays the one-line status that existing checks read. The panel never resizes the stage. tests/browser-interactive-html.mjs and tests/browser-site-map.mjs cover these in CI.
