
This package provides an Emacs minor mode that makes TAB "jump out" of
closing parentheses, quotes, and similar characters.  When point is on one
of these characters, pressing TAB moves point forward past it.

I use Emacs' `electric-pair-mode', which means entering an open parenthesis
causes the closing one to be entered also, with the cursor in between.  When
I finish typing the contents, the cursor is on the closing parenthesis and I
want to move out.  `electric-pair-mode' allows you to type the closing
character and it will step over it instead of inserting another.

This mode simplifies that step by using the same key, TAB, to step out
regardless of the closing character the cursor is on.  It is a small
convenience, but I find it very handy.

The characters it will jump over are in `tab-jump-out-delimiters' and
default to:

    } ] ) > : ; ` ' "

TAB keeps its normal meaning in a few places so that it can still indent and
navigate:

- When only whitespace precedes point on the line, TAB indents as usual.
  Set `tab-jump-out-in-indentation' to jump there too.
- In read-only buffers, such as help and Info buffers, TAB is left alone.
- Other TAB bindings that take precedence over minor modes, such as the
  yasnippet field keymap and `completion-preview-mode', still win.

If TAB jumps over a character when you wanted to indent, press TAB again:
most programming modes indent the whole line when TAB is pressed anywhere
on it.

Installation

The tab-jump-out package is available on MELPA, so you can install it with:

    M-x package-install [RET] tab-jump-out [RET]

If you are using use-package, you can use this to enable it globally:

    (use-package tab-jump-out
      :ensure t
      :config (tab-jump-out-global-mode 1))

To use it only in some modes, don't enable the global mode.  Instead, add
`tab-jump-out-mode' to the hooks of the modes you want it in:

    (add-hook 'python-mode-hook #'tab-jump-out-mode)
