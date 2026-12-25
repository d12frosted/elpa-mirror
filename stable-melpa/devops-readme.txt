
`devops.el' adds TARGET syntax to org-babel:

  #+TARGET: web /ssh:web1.example.com:
  #+TARGET: db /ssh:db1.example.com:

  * Check the web server                  :web:
  #+begin_src sh
  hostname
  #+end_src

  #+RESULTS:
  : web1

The package provides features that can be loaded separately:

(require 'devops)
  Run and tangle org-babel blocks on remote machines, chosen by
  heading tag.  Main entrypoint is `devops-mode'.

(require 'devops-drift)
  Detect drift between tangled blocks and the files on each
  target.  Main entrypoint is `devops-drift'.

(require 'devops-lob)
  Tools for `#+call:': per heading, from the files its :TOOLS:
  property names, with `devops-lob-mode' on; or a project's
  tools.org, loaded by hand with `devops-lob-load-project-tools'.

Commands, on the heading at point:

- `devops-tangle'             tangle the heading's blocks to its target
- `devops-visit-file'         open tangled source block in the target
- `devops-open-terminal-dwim' open a terminal at the target
- `devops-run-in-terminal'    run the block in a ghostel terminal
                              at the target
- `devops-drift'              (if loaded) report diff between blocks
                              and tangled files

Links:

- [[target:TAG:PATH]]         PATH under TAG's target: a file, or a
                              page when the target is a URL

If async is enabled (recommended)
- `devops-goto-session'       show the target's shell session
- `devops-restart-session'    kill the target's sessions

Options:

- `devops-enable-session-async'  run blocks in async session pool

For packages that build on it:

- `devops-tangle-at'         tangle a heading, noninteractively
- `devops-tangle-plan'       what a tangle would write, running nothing
- `devops-command-functions' called after each tangle and drift check

Please report issues at
https://github.com/kpassapk/devops.el/issues
