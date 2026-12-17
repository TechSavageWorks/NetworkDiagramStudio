# Preview.66: whole words, compact paper layouts, captions against their devices

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Preview.66: whole words, compact paper layouts, captions against their devices

Text wraps through one shared wrapText (labels.mjs; port-table's wrapPortText delegates to it): at the last space that fits, else after a separator inside a name (- . / _ : , ;) such as a host name, and only then inside a word, never leaving one or two letters alone. Cable and port labels on their own cable (inline, snapped on, stacked across) put a wrapped value back on one line (`one` in placeOne), keyed by the value's own edit key, so a name never shows as pieces in separate boxes along the cable.

The paper pass for device names and details is closeness first (readableDeviceLabels near stages):
- 'corner': every caption of a kind on its chosen side, sliding along that edge, up to 28 units out (beyond its own details when they share the side), at the largest common size that allows;
- 'side': when not even their own size fits that, the other side up to 8 units out too;
- only then farther out or beside, as before.

A larger size never moves a caption to the other side or away from its device. Right-aligned captions keep the renderer's padding (added back on their left) clear of other device captions, measured in paper units so locking changes nothing. The readability notice reports the actual printed size.
