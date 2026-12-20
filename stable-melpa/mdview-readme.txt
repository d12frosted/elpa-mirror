mdview renders a Markdown buffer in place, read-only, laid out in the
visual style of Frogmouth (docs/DESIGN.md).  This file is the
user-facing part of the package: the minor mode `mdview-mode', which
switches a buffer between its Markdown source and the rendering, the
commands (`mdview', `mdview-file', `mdview-toggle'), the keymap, link
following, the per-window history, automatic re-flow when the window
width changes, the hooks that keep a rendered buffer correct across
saving, reverting and major-mode changes, and the integration with
Markdown editing modes (`mdview-install-keybinding',
`mdview-initial-view').

The rendering never edits the source text.  It is built in a hidden
buffer and exchanged with the source text by `buffer-swap-text'; the
source text waits in a hidden twin buffer, with its markers, overlays,
text properties, undo list and modified state, until it is swapped
back (docs/DESIGN.md section 10).  The renderer marks the first line
of every block with the text property `mdview-source-line', which keeps
point on the same block in both directions.

Everything degrades gracefully without a display, so the package works
in `emacs -nw' and its tests run under `emacs --batch'.
