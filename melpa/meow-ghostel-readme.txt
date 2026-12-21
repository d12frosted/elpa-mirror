Meow integration for the ghostel terminal emulator.

The ghostel buffer is a read-only render of the terminal grid, so
meow's editing commands cannot modify it directly.  Instead, the
selection-based editing commands (kill, change, replace, yank, …)
clamp their range to [input-start, input-end] and apply it over the
PTY: arrow keys, backspaces, and bracketed paste drive the shell's
own line editor (readline / zle / fish).  Selection motions stay
vanilla meow — point and region move freely over the rendered rows.

In INSERT state keystrokes fall through meow's (nearly empty) insert
keymap to ghostel's semi-char map and reach the PTY unmodified, so no
passthrough layer is needed.

Outside semi-char input mode (`line' / `copy' / `emacs' / `char'
modes, or an alt-screen TUI) every command falls through to `meow-*'.
In line mode the kills, changes, and replacements are first limited to
the input, as the text around it is read-only.  Entering insert state
leaves copy or Emacs mode; entering one of them from insert state
switches to normal state.

Meow ships no default keybindings, so all commands are installed via
`[remap meow-*]' bindings and buffer-local `meow--kbd-*' overrides;
they route through whatever layout your `meow-setup' defines.  Bind
`ghostel-previous-prompt' / `ghostel-next-prompt' yourself if you
want prompt navigation.

BEACON state is unsupported in ghostel buffers: its commands edit the
buffer directly, but the terminal render owns that text, so the edits
reach the shell at the terminal cursor rather than at each beacon.

Enable by adding to your init:

  (use-package meow-ghostel
    :after (ghostel meow)
    :hook (ghostel-mode . meow-ghostel-mode))
