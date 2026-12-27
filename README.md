# deepin-terminal

Shared, build-ready source snapshot for the DDE 6.3 desktop.

Upstream project: https://github.com/linuxdeepin/deepin-terminal
6.6.0 base: https://github.com/linuxdeepin/deepin-terminal (tag 6.6.0)

This repository is **not** the upstream project page.  It exists so the same
source tree can be consumed by both targets of this project: the Gentoo
overlay and the Ubuntu 26.04 packaging.

- Gentoo: https://github.com/Gentoo-deepinDE/dde-overlay
- Ubuntu 26.04: https://github.com/Gentoo-deepinDE/ubuntu-dde

The patches maintained in `dde-overlay` are already merged here, and the tree
contains no `debian/` directory.  Debian packaging lives in
`ubuntu-dde/packages/deepin-terminal/debian/`.  Upstream README files are kept as
`README.upstream*.md`.

Ported on top of upstream 6.6.0:
- TIOCSWINSZ pixel size reporting (`ws_xpixel/ws_ypixel`) for the new terminal widget.
- Graphics placement infrastructure in the new `DTerminalScreen`/`DTerminalView`.
- Kitty graphics APC direct-image transmission (basic) and DCS/APC parser hooks.
- Sixel DCS sequence recognition is stubbed (consumed, not rendered yet).
