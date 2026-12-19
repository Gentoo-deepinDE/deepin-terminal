# deepin-terminal

Shared, build-ready source snapshot for the DDE 6.3 desktop.

Upstream project: https://github.com/linuxdeepin/deepin-terminal

This repository is **not** the upstream project page.  It exists so the same
source tree can be consumed by both targets of this project: the Gentoo
overlay and the Ubuntu 26.04 packaging.

- Gentoo: https://github.com/Gentoo-deepinDE/dde-overlay
- Ubuntu 26.04: https://github.com/Gentoo-deepinDE/ubuntu-dde

The patches maintained in `dde-overlay` are already merged here, and the tree
contains no `debian/` directory.  Debian packaging lives in
`ubuntu-dde/packages/deepin-terminal/debian/`.  When the upstream project shipped
its own README it is preserved as `README.upstream.md`; localized upstream README files are preserved as `README.upstream.<locale>.md`.

Merged patches:

- `01-no-chardet.patch` — make libchardet optional so the vendored
  `terminalwidget` builds against Qt 6 without `libchardet-dev`.
- `02-terminal-graphics-protocols.patch` — Kitty graphics protocol
  (APC `G`: stream/file transmission, chunking, placement, z-order,
  deletion and queries) and Sixel (DCS `q`) image display in
  `3rdparty/terminalwidget`, with DA `?62;1;4c`, CSI 14t/16t/18t
  replies and PTY pixel-size (`ws_xpixel`/`ws_ypixel`) reporting.
- `03-terminal-graphics-placement-stability.patch` — keep graphics
  placements anchored across window resize and line reflow, and limit
  placement movement to the scrolled region (DECSTBM, insert/delete
  lines) so images no longer drift relative to terminal text.
- `04-terminal-graphics-keep-scrollback-placements.patch` — keep
  scrollback-anchored placements during column reflow/reflow-on-scrollbar
  so earlier images (for example the first image printed during shell
  startup) are not dropped.
- `05-terminal-graphics-clip-and-zoom.patch` — keep placement history
  anchors mapped through scrollback reflow, preserve one history line per
  row when a placement scrolls the screen, clip drawings to their
  placement cell rectangle and the terminal grid, and scale placements
  with terminal font size changes (including Ctrl+wheel zoom).
