# Preview.34 report paper and port maps

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Preview.34 report paper and port maps

Switchport Reports paper presets and orientation are independent from the drawing page setup and default to A4 landscape for saved projects. Preserve report file names for that default; use paper-specific names for other sizes in both browser ZIP and native Windows export. The report browser layout reflows; the native renderer fits the established scene proportionally into selected paper. Never claim native reflow where it does not occur or silently drop data on small paper. Paper dimensions are reflected in PDF MediaBox, PNG pixel sizes and validation metadata. The port maps in the drawing set use a separate page-family paper option. Number labels belong above top-row sockets and below bottom-row sockets and must not overlap VLAN dots, LAG outlines or ports. Report paper, native GUI and updater checks run nightly, and in a release when their code changed (see Release checks).
