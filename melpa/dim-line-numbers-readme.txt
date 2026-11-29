`dim-line-numbers-mode' is a global minor mode that draws the line numbers
of non-selected windows in dimmer faces, so the selected window stands out
while the text of every window stays fully readable.

It works per window, not per buffer: when one buffer is shown in two
windows, only the selected one keeps its normal line numbers.  It changes
only the line numbers, unlike auto-dim-other-buffers and dimmer, which dim
every face in the other windows or buffers.

In inactive windows, line numbers use `dim-line-numbers-inactive', and the
line holding the window's point uses `dim-line-numbers-inactive-current',
which is a little brighter so you can still see where point is.  While the
minibuffer is active, the window it was entered from keeps its normal line
numbers.

To use it:

  (dim-line-numbers-mode 1)

On Emacs 31 and later, setting `global-hl-line-sticky-flag' to `window'
highlights the point line of non-selected windows too, which pairs well
with this mode.
