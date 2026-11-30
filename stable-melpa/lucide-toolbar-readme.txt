`lucide-toolbar-mode' replaces the raster images of the tool bar with
flat, monochrome Lucide icons (https://lucide.dev), drawn as SVG in a
colour taken from the current theme.

It works on the images rather than on particular tool bars: every tool
bar item that shows one of Emacs's stock icons (save.xpm, info/next-node,
mpc/play, ...) gets the matching Lucide icon, so the global tool bar and
the mode-specific ones of Info, Help, EWW, DocView, Compilation, VC,
the package menu and others all change together.  Icons without an
entry in `lucide-toolbar-icons' keep their original image.

Usage:

  (lucide-toolbar-mode 1)

Requires an Emacs built with SVG support (librsvg).
