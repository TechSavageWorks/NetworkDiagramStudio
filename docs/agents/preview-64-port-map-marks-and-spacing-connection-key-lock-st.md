# Preview.64: port map marks and spacing, connection key, lock-stable text, caption closeness

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Preview.64: port map marks and spacing, connection key, lock-stable text, caption closeness

Drawing-set port maps (plan.fill) put a port's '*' (taggedVlanPolicy: a trunk whose VLANs come from a policy) and '!' (disabled) marks beside its number, in the number's own box, whenever they stay clear of the widest neighboring number (marksOutside, per port); the jack face is then all dot area (dotReserve outside). fillRadius, portDots, standardPortMapWidth and the shared-radius fallback all use the same reserve. The symbol key explains '*' (POLICY_KEY). Standalone Switchport report outputs keep the builder's in-jack marks. An unconfirmed module's heading is one line on drawing-set maps (groupTitle fill: "Uplink interfaces"); its bay alternatives are one small muted note under the key (basisNote, no heading). Two-row panels on drawing-set maps use the compact minimal row gap (rowPitch faceHeight+1.4), numbers above the top row and below the bottom row. modelLabel skips empty parts.

layout.connectionTypes entries may carry key:true: keyedConnectionTypes(project) adds them, with their saved link style, to the network page's connection key (linkLegend(page,keyed)) even when no connection uses them. New connection type… has a Show in the connection key tick box (default on); Link styles lists the user's own types even while unused and toggles the flag for them, inside the same validated history step. Properties of a key entry, and Link styles, offer Add connection of this type… (editLink preset media via mediaForType) and New connection type….

Numbered sheet names count a shared VLANs and Routing section as "Shared", never its device list. Sidebar page entries are clamped to two lines, with the full name in the tooltip.

Locking a page must not change any text: readableDeviceLabels measures caption text at MEASURE_UNIT drawing units per paper pixel (k = MEASURE_UNIT/unit) and adds back the renderer's textWidth padding to each placed box (right-aligned text keeps its right edge), so a locked sheet in paper units and the same sheet unlocked choose identical sizes and spots (page-lock-text.test.mjs compares every text item's printed anchor and size before and after locking, and after reopening).

Caption spots are ranked by distance from their device: the chosen corner wins unless its nearest clear spot is 20+ units farther (then the other side, or beside the device, is taken). A name on the same side as its details skips the band the details need against the device, so the two stack.
