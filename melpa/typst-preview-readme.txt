This package implements live typst preview using
https://github.com/Myriad-Dreamin/tinymist

;; Installation

Install the tinymist binary from
https://github.com/Myriad-Dreamin/tinymist/releases
and make sure it's in your $PATH. To test this, create test.typ and run
tinymist preview test.typ

;;; MELPA

typst-preview.el is on MELPA! If you use use-package, here's a snippet to get started:
(use-package typst-preview
  :ensure t
  :init
  (setq typst-preview-autostart nil) ; start typst preview automatically
  (setq typst-preview-open-browser-automatically t) ; open browser automatically when typst-preview-start is run

  :custom
  (typst-preview-browser "default") 	        ; this is the default option
  (typst-preview-invert-colors "auto")	; invert colors depending on system theme
  (typst-preview-partial-rendering t)

  :config
  (define-key typst-preview-mode-map (kbd "C-c C-j") 'typst-preview-send-position))


;;; Manual

Include typst-preview.el in your load-path, and put this in your init
file:

(require 'typst-preview)

;; Usage

Run typst-preview-mode and typst-preview-start in a typst buffer.

;; Tips

+ You can customize settings in the typst-preview group.
