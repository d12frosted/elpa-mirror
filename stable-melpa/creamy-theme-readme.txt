Creamy is a warm, minimal theme that gives a colour to few things only:
keywords, strings, comments and docstrings.  This package has two of them:

- `creamy', black ink on cream paper
- `creamy-dark', cream ink on a warm black

To use one, add this to your init file:

  (load-theme 'creamy t)

If you did not install it with a package manager, add its directory to
`custom-theme-load-path' first:

  (add-to-list 'custom-theme-load-path "/path/to/emacs-creamy-theme/")

From Emacs 29, once installed as a package, `theme-choose-variant'
switches between the two.
