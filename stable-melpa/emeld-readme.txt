A side-by-side directory comparison tool inspired by Meld.
`emeld-diff' compares two directories; `emeld-git-diff' compares two
git revisions (or a revision against the working tree / index);
`emeld-sidebar' is a treemacs-style file-tree explorer; and
`emeld-dired' is a tree-navigable, Dired-like file manager.

This file is a thin umbrella: it loads the shared core and the feature
modules so that `(require 'emeld)' pulls in everything.

  emeld-core.el    -- struct, scan pipeline, render, mode, faces, filters
  emeld-git.el     -- git revision comparison and history stepping
  emeld-sidebar.el -- treemacs-style file-tree sidebar
  emeld-dired.el   -- tree-navigable, Dired-like file manager
