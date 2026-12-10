1 Key Game
══════════

  A framework to create key-based tutorial games for Emacs.

  <file:demo/key-game.gif>


1.1 key-game
────────────

  Use the macro `key-game' to create a new game.

  ┌────
  │ ;;;###autoload
  │ (key-game my-game
  │   "A game to demonstrate `key-game'."
  │   :title "My Game"
  │   :message "Welcome to my game.")
  └────

  This will create an interactive function named `my-game' which will
  switch the current buffer to the `*My Game*' buffer and show the main
  menu for your game.


1.2 NAME-level
──────────────

  Each level must be defined by using the `NAME-level' macro, where NAME
  is the name of the key game. The documentation string for each level
  will be used to insert navigation buttons in the main menu.

  ┌────
  │ (my-game-level level-1
  │   "Level 1: Intro"
  │   :random t)
  └────

  This will create a level named `level-1'. Within a level, you can
  define an intro and frames. When entering this level, the `intro'
  (optional) will be displayed first, then it will call the rest of the
  frames in the order they are defined (unless `:random' is
  non-nil). Finally the game will show a "level completed" frame which
  will either direct players to the next level if it exists or back to
  the main menu.


1.3 Intro and frames
────────────────────

  Each frame, and the intro if specified, must be defined within the
  level by the macros `frame' and `intro'. Both macros define the same
  options.

  Here is an example introduction frame:

  ┌────
  │ (intro
  │   :read-only t
  │   "\n\nThis is my game.")
  └────

  For challenge frames, specify a `:sequence' of commands or key
  descriptions. In order to figure out what that sequence is, you can
  use the command `key-game-capture', which asks for a certain number of
  commands to capture, and afterwards prints them out. You can also use
  the lossage `C-h l' to see the latest keys and commands entered.

  ┌────
  │ (frame
  │   :read-only t
  │   :sequence ("M-f")
  │   "\n\nPress M-f.")
  └────

  ┌────
  │ (frame
  │   :read-only t
  │   :sequence (next-line)
  │   "\n\nNavigate to the next line.")
  └────

  In addition to commands or key descriptions, you can also specify a
  `:condition', which is an expression which will be evaluated after the
  `:sequence' is satisfied.

  Both intros and frames must be defined within the scope of the level:

  ┌────
  │ (my-game-level level-1
  │   "Level 1: Intro"
  │   :random t
  │ 
  │   (intro
  │    :read-only t
  │    "\n\nMy intro message.")
  │ 
  │   (frame
  │    :sequence (forward-sexp)
  │    "\n\nGo forward one sexp"))
  └────

  After any frame option keywords, the rest of the arguments will be
  evaluated with a blank buffer when entering this frame or intro. If
  the first expression is a string, it will be inserted at the beginning
  of the buffer, replacing command names with key sequences via
  `substitute-command-keys'.

  For example:

  ┌────
  │ (frame
  │  :sequence (fill-paragraph)
  │  "\n\nFill this paragraph"
  │  (goto-char (point-max))
  │  (setq-local fill-column 10))
  └────

  Will insert the string at the beginning of the buffer, jump to the
  last char in the buffer, and set the fill-column to 10 locally.


2 Breaking changes
══════════════════

2.1 0.0.1 -> 1.0.0+
───────────────────

  This is a significant major change to `key-game'.


2.1.1 `key-game' macro
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌

  Levels no longer need to be specified. Creating a level registers it
  with the `key-game' automatically.


2.1.2 `key-game-level' macro
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌

  Removed. Use `NAME-level', where NAME is the name of the
  `key-game'. `NAME-level' now displays frames in the order they are
  defined. In order to restore the old default behavior, set the
  `:random' keyword argument.


2.1.3 `key-game-frame' macro
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌

  Removed. Use the `intro' and `frame' macros defined within the scope
  of a `NAME-level' macro.


2.1.4 Example migration
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌

  The new syntax is more compact and less verbose. Namespacing is done
  automatically. Frames and intros are now anonymous. If the first
  non-keyword argument to a frame or intro is a string, it is inserted
  into the buffer.

  Old:

  ┌────
  │ (key-game example
  │   "Example key game."
  │   :title "Example Key Game"
  │   example-level-1)
  │ 
  │ (key-game-level example-level-1
  │   "Level 1"
  │   :intro example-level-1-intro
  │   example-level-1-frame-1)
  │ 
  │ (key-game-frame example-level-1-intro
  │   :read-only t
  │   (save-excursion
  │     (insert "\n\nExample intro.")))
  │ 
  │ (key-game-frame example-level-1-frame-1
  │   :read-only t
  │   :keys ("o")
  │   (save-excursion
  │     (insert "\n\nType `o'")))
  └────

  New:

  ┌────
  │ (key-game example
  │   "Example key game."
  │   :title "Example Key Game")
  │ 
  │ (example-level level-1
  │   "Level 1"
  │   :random t
  │   (intro
  │    :read-only t
  │    "\n\nExample intro.")
  │   (frame
  │    :read-only t
  │    :sequence ("o")
  │    "\n\nType `o'"))
  └────
