1 emacs-lisp-intro-nl
═════════════════════

  Dutch translation of "An Introduction to Programming in Emacs Lisp"


1.1 Generate a PDF file
───────────────────────

  To generate a PDF from the texinfo file:

  ┌────
  │ makeinfo --pdf --force emacs-lisp-intro-nl.texi
  └────

  If you have cloned the Git repository, see the following.


1.2 Created with `po4a'
───────────────────────

  The file `emacs-lisp-intro-nl.texi' is created using `po4a'.  The
  translation is done via the `emacs-lisp-intro-nl.po' file.  `po4a' has
  to be installed to generate the `emacs-lisp-intro-nl.texi from the
  `emacs-lisp-intro-nl.po' file, or to generate a new
  `emacs-lisp-intro-nl.po' file.


1.2.1 Creating a po-file
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌

  The po-file is created with:

  ┌────
  │ po4a-updatepo --format texinfo --master emacs-lisp-intro.texi --po emacs-lisp-intro-nl.po
  └────


1.2.2 Generate a texinfo file
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌

  To generate a texinfo file from the po-file:

  ┌────
  │ po4a-translate \
  │  --format texinfo \
  │  --master emacs-lisp-intro.texi \
  │  --po emacs-lisp-intro-nl.po \
  │  --addendum emacs-lisp-intro-nl.addendum \
  │  --localized emacs-lisp-intro-nl.texi
  └────

  This is what is in the Makefile, just run `make'.

  For more information about po-files, see:
  <https://box.matto.nl/translate-texinfo-files-using-po4a.html>
