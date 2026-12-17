# An in-memory cache for Denote

An optional, in-memory cache that can speed up all sorts of Denote
operations, such as for retrieving backlinks and finding the path to a
given Denote identifier. Enable `denote-data-mode` and the rest will
happen in the background. Re-enable the mode if you ever need to
rebuild the cache.

If you are happy with your current use of Denote, you do not need
`denote-data`.

This package can open up new possibilities for package developers. Its
data can be used to display a graph or other visuals, to perform
`completion-at-point-functions`, and more.

`denote-data` implements what is described in the manual of Denote
about abstractions that can extend how Denote retrieves relevant data:
<https://protesilaos.com/emacs/denote#h:175b3b5f-4490-4cb0-81d7-26652cf08e79>.

## Sample configuration

```elisp
(use-package denote-data
  :ensure t
  :init
  ;; Here add any symbols you have modified which you want the cache to be aware of.
  (setq denote-data-asynchronous-build-variables-extra nil)
  :config
  (denote-data-mode 1))
```

## Sources

+ Package name (GNU ELPA): `denote-data`
+ Git repository: <https://github.com/protesilaos/denote-data>
+ Backronym: DENOTE ... Data Assiduously Transferred Asynchronously.
