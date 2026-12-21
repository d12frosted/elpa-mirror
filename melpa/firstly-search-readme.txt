Any key activate navigation by tuned search.
There are minor modes for major modes: Dired, Package Menu.
Pressing any printable character moves the cursor, allowing
search-based navigation to major elements.
"The \";\" key stops the search; if the search failed, move the
cursor left."

;; Activation:

- for Dired:	M-x firstly-search-dired-mode RET
- for Package Menu:	M-x firstly-search-package-mode RET
- for Buffer Menu:	M-x firstly-search-buffermenu-mode RET
- for Bookmarks:	M-x firstly-search-bookmarks-mode RET

;; Configuration (in .emacs):
(require 'firstly-search-dired)
(require 'firstly-search-package)
(require 'firstly-search-buffermenu)
(require 'firstly-search-bookmarks)
(add-hook 'dired-mode-hook #'firstly-search-dired-mode)
(add-hook 'package-menu-mode-hook #'firstly-search-package-mode)
(add-hook 'Buffer-menu-mode-hook #'firstly-search-buffermenu-mode)
(add-hook 'bookmark-bmenu-mode-hook #'firstly-search-bookmarks-mode)

Modern way, after installation from MELPA:

(use-package firstly-search
  :ensure t
  :demand (daemonp)
  :hook ((dired-mode          . firstly-search-dired-mode)
         (package-menu-mode   . firstly-search-package-mode)
         (Buffer-menu-mode    . firstly-search-buffermenu-mode)
         (bookmark-bmenu-mode . firstly-search-bookmarks-mode)
         (recentf-dialog-mode . firstly-search-recentf-mode)
         (ibuffer-mode        . firstly-search-ibuffer-mode)))

;; Customization:

M-x customize-group RET firstly-search
M-x customize-group RET firstly-search-dired
M-x customize-group RET firstly-search-package
M-x customize-group RET firstly-search-buffermenu
M-x customize-group RET firstly-search-bookmarks

;; Note:

C-n and C-p is used during searching as C-s and C-r

;; How it works:

We use `pre-command-hook' called for any key pressed, if key is
in `firstly-search-keys' we activate configured incremental search
 (isearch). Also we correctly handle failed search and set timer.
To prevent intererence with major-mode keybindings we create copy
of keymap with :parent of major-mode map at loading. At minor mode
activation we set our map copy and set hooks.
When isearch is active it uses own keys and decide on its own when
to stop.

For Dired default `isearch-search-fun-in-text-property' function is
used for search and only in text which have not nil specified "text
properties".

For modes  based on tabulated-list  (Buffer Menu, Package  menu) we
create  modified version,  `firstly-search-fun-match-text-property'
function that search  only in text which  have specified properties
with specified values.

Isearch use post-command-hook to decide whether to pass-through key
to major-mode isearch keys actually in overriding-terminal-local-map,
isearch-mode-map used just as a source and reference.
After many attempts best way found is to advice post-command-hook itself.

Many functions use text properties, to investigate them use:
  M-: (print (text-properties-at (point)))

To reduce  speed we use `isearch-repeat-on-direction-change' and
`isearch-wrap-pause' variables.


;; Files:

- first-search.el - common functionality for other files.
- first-search-{dired,package,buffermenu,bookmarks,recentf}.el --
  define user available minor modes for specific major modes.

;; Other packages from author:

- Search with Chinese	https://github.com/Anoncheg1/pinyin-isearch
- Ediff no 3-th window	https://github.com/Anoncheg1/ediffnw
- Dired history		https://github.com/Anoncheg1/dired-hist
- Selected window contrast	https://github.com/Anoncheg1/selected-window-contrast
- Copy link to clipboard	https://github.com/Anoncheg1/emacs-org-links
- Solution for "callback hell"	https://github.com/Anoncheg1/emacs-async1
- Restore buffer state	https://github.com/Anoncheg1/emacs-unmodified-buffer1
- outline.el usage		https://github.com/Anoncheg1/emacs-outline-it
- ai_block for Org mode for chat.  https://github.com/Anoncheg1/emacs-cui
- TAB key reimplementation	https://github.com/Anoncheg1/emacs-indent

;; Donate:

- BTC (Bitcoin) address: 1CcDWSQ2vgqv5LxZuWaHGW52B9fkT5io25
- USDT (Tether) address: TVoXfYMkVYLnQZV3mGZ6GvmumuBfGsZzsN
- TON (Telegram) address: UQC8rjJFCHQkfdp7KmCkTZCb5dGzLFYe2TzsiZpfsnyTFt9D

;; TODO:
- add option to search: normal, from start at activcation, from
 start for every character
