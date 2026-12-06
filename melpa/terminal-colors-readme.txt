The `terminal-colors' package applies terminal themes (color schemes) to
Emacs terminal emulators, including `vterm', `eat', and `term' (`ansi-term').

By default, Emacs terminal emulators inherit their ANSI colors and background
from the active Emacs theme, which can result in low contrast or unreadable
text in terminal applications. The `terminal-colors' package decouples
terminal colors from the global Emacs theme, applying dedicated palettes and
buffer-local foreground and background colors modeled after standalone
terminal emulators.

The `terminal-colors' theme shown in the screenshot is:
'gnome-terminal-tango-dark'.

Features
--------

- Unified 16-color ANSI palettes and buffer-local foreground/background
  colors across vterm, eat, and term.
- Built-in palettes from popular terminal emulators, including GNOME
  Terminal, Konsole, and Terminator.
- Buffer-local face remapping for the default and fringe faces in terminal
  buffers without affecting standard editing buffers.
- Automatic reapplication of the active terminal palette when switching Emacs
  color themes via `load-theme'.
- Interactive palette switching with live redrawing of open terminal buffers
  via M-x terminal-colors-load.
