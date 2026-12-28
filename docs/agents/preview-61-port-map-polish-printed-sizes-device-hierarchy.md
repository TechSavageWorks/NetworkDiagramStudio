# Preview.61: port map polish, printed sizes, device hierarchy

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Preview.61: port map polish, printed sizes, device hierarchy

Port map text is editable inline: page header title/subtitle (`|title`, `|subtitle`), the header band (`|header-band`) and every unkeyed heading, note and key line are keyed by wording (finish: name + '|text|' + hash(value, role) + '|' + count) with the old positional key as legacyEditKey; drawing-edits reads either, so older edits survive. A heading double-click edits its text; the panel body opens Port map details. Port map page header bands sit inside the page margin (rounded, inset by the margin; legacy locked adaptive frames pass margin undefined and keep the full-bleed band). Chassis artwork frames reserve frameRoom so the frame stays inside the margin.

Rounded corners: rect(..., radius) stores radius; cornerRadius clamps it to half the box. SVG writes rx/ry, the vector PDF roundedRect and Visio the Rounding cell. Port map panels and headers 6, chassis frames 8, empty slots 6, jack faces min(3, 10% of width), latch 1, key swatches 2-2.5, inventory bars 6 and the booklet banner 8. Core device artwork is not rounded.

A configured module whose model is unconfirmed or unspecified is drawn as sockets when its socket layout is known (groupPlan: a text panel only for configured interfaces without a socketLayout, with a measured header). Port labels use short interface names (shortInterface: Gi49, Te1). A Catalyst 3560-E 48 uplink adds the builder's X2 / TwinGig alternatives note (uplinkBasis, basisHeight, drawBasis), also in adaptive keys. Never claim the installed module from this drawing.

Tagged-VLAN dots may overlap the jack's latch bar and inner details inside the jack border: fillRadius measures the overlap area (dotReserve overlap 1.6 px from the bottom edge), and drawing tries the clear area first.

Port Inventory interface pages (logical.mjs typography 'inventory') use the same compact 8.6 px compactTable text and the same device naming (namePagesByDevices) as the port inventory pages, without the color swatch.

The quick Size box and object Properties show what the selected text prints at on the open page (printedNote, #quick-text-printed). Sizes in the editor are full drawing sizes; page warnings report printed sizes after fitting to paper.

Device order follows the network hierarchy while it was never changed by hand (device-hierarchy.mjs: firewalls/routers, then switches by distance from the edge, endpoints after their uplink switch in port order, stacks together). rebuildEvidence applies it while layout.orderAuto is true; a manual move clears orderAuto. Device order offers Sort by network hierarchy.
