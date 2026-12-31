```
 o8o  oooo   o8o               .
 `"'  `888   `"'             .o8
oooo   888  oooo   .oooo.o .o888oo     88
`888   888  `888  d88(  "8   888       88
 888   888   888  `"Y88b.    888   8888888888
 888   888   888  o.  )88b   888 .     88
o888o o888o o888o 8""888P'   "888"     88
```

This package inspired by Emac's imenu-list provides a richer outline sidebar.
It adds hierarchical folding, sorting, Git modification indicators, improved
styling and better indexing for elisp, org and treesitter java. For
navigating large files, ilist-plus make the outline substantially more
informative and interactive. Stock imenu-list gives you a flat, ordered by
position index; this package turns it into a more dynamic outline by
leveraging hierarchy and folding strategies, so the side window tracks where
you are and how deep you are without extra effort.

## Samples
![Before - with just imenu-ilist](./before.png)
   This shows what imenu-list looks like by itself.

![After - with ilist-plus](./after.png) This shows what ilist-plus changes
   immediately. Note: the new hierarchy based on the elisp header comments
   and autofolding.

![More Details](./demo3.png) One of the ascii tree styles and some additional
!feature callouts.

![Folding Behavior](./demo2.gif)
   The dynamic folding behavior.

## UI
* Collapsible arrow icons and several ascii tree formatting styles.
* menu entry sorting (alphabetical/postion etc.)
* custom mode-line formatting
* a new face for highlighting the current location
* default autofolding levels. For example: autofold every node deeper than 2
* levels on initial open.
* auto unfolding for the current node the cursor is located at.

## Semantics
* Integration with diff-hl to visually show which entries are modified.
* Expanded hierarchical indexing for elisp that parse header/subheader
* comments and organize based on that.
* Expanded hierarchical indexing for treesitter java mode
* perf optimization for org mode.

## Requirements
1. Recommended: modus-themes loaded with a theme active —
modus-themes-get-color-value is called at defface time for ilist-plus-hl-face
and ilist-plus-modified-face.

2. Recommended: a fg-hl-imenu entry in modus-themes-common-palette-overrides
     — without it the highlight face falls back to the `highlight' face.

3. Optional: diff-hl package + global-diff-hl-mode enabled, for the
VC-modified highlighting to work

## Backwards Compatibility
* The lastest implementation no longer extends imenu-list and instead fully
* replaces it.
* To keep an existing imenu-list configuration, see
* `ilist-plus-imenu-list-compat`.

## Installing
1. Install this package using `use-package`
```
 (use-package ilist-plus
   :vc (:url "https://github.com/benleis1/ilist-plus"))
```
2. Turn on `ilist-plus-mode` (a global minor mode) to install its
   mode-line format and hooks,
```
(ilist-plus-mode 1)
```
3. Hookup the elisp and/or java indexers (ilist-plus-elisp-index and
  ilist-plus-java-ts-index) in a hook with a default autofold depth.

```
(add-hook 'emacs-lisp-mode-hook
                (lambda ()
            	      (setq-local ilist-plus-autofold-depth 2)
                   (setq-local imenu-create-index-function 'ilist-plus-elisp-index)))
```
4. Enable `ilist-plus-mode`, then turn on the side window by calling
`ilist-plus-toggle`. Every frame has its own outline buffer,
   `*IListPlus[N]*`, that tracks, folds and toggles independently of the
   other frames.

## Customization
* The tree style is set via the custom variable `ilist-plus-tree-style`.
* Window and update behavior: `ilist-plus-position`, `ilist-plus-size`,
  `ilist-plus-focus-after-activation`, `ilist-plus-auto-resize`,
  `ilist-plus-update-current-entry`,
  `ilist-plus-auto-update`, `ilist-plus-idle-update-delay`,
  `ilist-plus-after-jump-hook` and
  `ilist-plus-update-hook`.
* Set `ilist-plus-imenu-list-compat` to non-nil to have ilist-plus read the
  matching `imenu-list-*` options (and hooks, and the `imenu-list` entry
  faces) when they are defined. Off by default.

* Set fg-hl-imenu to some color in a modus palette override to set the
foreground color for the current entry


## Key bindings
Bindings active in the `*IListPlus[N]*` buffers
(`ilist-plus-major-mode-map`). Rows marked `*` are bindings that stock
imenu-list does not have.

| Key              | Command                      | Description   |
|------------------|------------------------------|---------------|
| `RET` / `mouse-2`| `ilist-plus-ret-dwim`        | Jump to the entry at point                            |
| `SPC`            | `ilist-plus-display-dwim`    | Display the entry without leaving the Ilist buffer    |
| `TAB` *          | `ilist-plus-toggle-at-point` | Toggle fold/unfold of the entry at point               |
| `f` *            | `ilist-plus-toggle-fold-all` | Toggle the whole tree between fully unfolded and the autofold depth |
| `s` *            | `ilist-plus-switch-sort`     | Switch sort strategy (alphabetical / position / by-type) |
| `n`              | `next-line`                   | Move to the next entry                                 |
| `p`              | `previous-line`               | Move to the previous entry                             |
| `g`              | `ilist-plus-refresh`         | Refresh the index                                      |
| `q`              | `ilist-plus-quit-window`     | Close this frame's Ilist window                        |
| `mouse-1` *      | `quit-window`                 | Click the Ilist mode-line to close the window          |

## Demo video
[Link](https://www.youtube.com/watch?v=NU2WcX4dDiU)
