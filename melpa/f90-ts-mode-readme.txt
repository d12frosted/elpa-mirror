f90-ts-mode is a major mode for editing Fortran 90/2003 (and newer) source
files, based on Emacs's built-in tree-sitter support (requires Emacs 29+)

Changelog (recent):
[12-2026]
 - Indentation and smart end completion for code behind openmp sentinels
   fixed.  This requires rather possibly extensive blanking and restoring
   of sentinels (parsed as comments) to make the code after sentinels
   visible to the tree-sitter parser, indentation and completion machinery.
 - Joining within continued openmp statements fixed.  Openmp statements are
   plain comments, hence some corner cases are not dealt with properly,
   see `f90-ts--join-action-openmp-amp-pos' for known problems.
 - Protection for toc side panel against window deletion added.
 - Performance issue in smart end completion queries fixed.  With the fix
   the indentation test cases run 4x faster.
 - `f90-ts-toc' prepared for moving into a separate package independent of
   fortran and usable with other languages as well.  This includes:
   * TOC buffer from \"F90-TS TOC\" to \"tree-toc\" renamed
   * TOC implementation refactored to decouple language and tree-sitter
     layer from toc implementation.
   * Abstract concepts which generalise to other languages introduced (like
     expanded span as a generalisation to doc comments).
   * Language backends of the toc loaded only on demand, see the option
     `f90-ts-toc-backend-features'.  It lists the Fortran backend by default.
     `f90-ts-mode' does not know about the toc backends any more, and the
     Fortran backend declares the functions of `f90-ts-mode' it uses
     instead of requiring them.
   * Many minor details fixed or improved.
   * Some defcustom and defface variables renamed, removed and changed,
     for example:
     + `f90-ts-toc-contains-label' renamed to
       `f90-ts-toc-fortran-contains-label',
     + `f90-ts-toc-show-variables' and
       `f90-ts-toc-show-interface-procedures' removed,
     + `f90-ts-toc-abbreviate-labels' changed to `f90-ts-toc-label-style',
       and `f90-ts-toc-short-labels' integrated into language backend.
  - Text scaling within toc buffer added. This decouples the column width
    provided by `f90-ts-toc-buffer-width' (in normal text size) from the
    text size used for the toc text.  The scale factor is provided by
    `f90-ts-toc-text-scale-ratio' and can be customized.
  - Customizable toc separators added (example: a special comment line
    separating the implementation of different derived types within the
    same module, see `f90-ts-toc-fortran-separators'.
  - The whole TOC tree made properly foldable.  This replaces awkward
    options for variables and interfaces.
  - Single char symbol option for entry kinds in TOC added, see
    `f90-ts-toc-fortran-labels' and `f90-ts-toc-label-style'.
  - Flymake diagnostics markers added to TOC side panel.
  - History tracking via registers (`jump-to-register') and markers added
    to TOC side panel.
  - Project-aware `xref' provided references added to TOC side panel.
  - Filter option added to TOC side panel.

[11-2026]
  - Alignment of rhs-operands in operator expressions added.
  - Support for tree-sitter core 0.22.6 (for example used by Debian) added.
    The bugs within the core library and particularly this version are a
    nightmare and some workarounds might be pretty slow.  See
    `f90-ts--indent-full-reparse' for more details.
    Please report any problems!
  - Alignment rules added for:
    * rhs alignment of operands in operator expressions
    * io item lists,
    * result keyword for functions,
    * extent_specifier for array ranges,
    * do concurrent statement,
    * use, public and private statements and
    * procedure and generic binding lists.
  - Indentation for old-style labelled do loops added.
  - Syntax highlighting for keywords goto and continue, and for label
    references added.
  - Header in TOC buffer added which shows the name of the associated buffer.
  - Abbrev expansion at start of `f90-ts-indent-and-complete-line' added.
    In particular, TAB-based indentation and completion functions also check
    for abbrev expansion.
  - Function `f90-ts-install-grammar' added to provide a pinned grammar
    tested against this version.
  - Mode adjusted to finally merged grammar variant of the string_literal
    patch set.  Update grammar to avoid broken setup!
  - Mode adjusted to grammar changes concerning
    "block_label_start_expression".
  - Support for abbreviations through abbrev-mode and transient menu added.
    New abbrevs can be added via defcustom `f90-ts-extra-abbrevs'.
  - Alignment rules for case statements of select case blocks added.
  - Alignment rules for trailing comments within continued lines as well as
    those following a statement added.

[10-2026]
  - Extend/reduce variants for mark region operations based on siblings
    (first, last, previous, next) added.
  - Package f90-ts-nav replaced by improved f90-ts-toc providing a side
    panel with a table of content of a f90 buffer, see `MANUAL.md' for
    details.  This optional package requires its own use-package statement.
  - Alignment rules for improved indentation of variable declarations with
    initialisation added.
  - Infinite loop caused by `f90-ts-indent-delete-trailing-whitespace' fixed.
    This happened if region ended at last line without a trailing newline.
  - Right-align-at-comma options for array literals added,
    see `f90-ts-indent-array-align'.
  - Changes required by updates to the proposed string_literal branch added.
  - Support for new keyword "non_recursive" added (requires new grammar).
  - Support for new grammar version with a different tree structure in some
    type related statements (allocate, select type) added.  Both new and old
    grammar CST variants are supported.
  - Prefix of ERT test names shortened `f90-ts-mode-test--' (no distinction
    between std and extra anymore).
  - Transient menu restructured and decomposed.
  - Support for hideshow and outline added.

Features:
  - Almost all statements up to F2023
  - Syntax highlighting, including syntactically incorrect code
  - Indentation of lines, regions, multiline statements and structure blocks
  - Alignment for multiline statements with rotation and other options
  - Smart end completion
  - Configurable leading ampersand and statement label positions
  - Breaking and joining of continued lines
  - Fill and rebalance operations for lines or regions (with rightmost
    breakpoint selection or interactive break and join session)
  - Region selection based on tree-sitter nodes
  - (Un)commenting regions with configurable prefixes and indentation rules
  - Special comments like doc strings and separators
    (syntax highlighting and indentation options)
  - Keyword highlighting in comments (like TODO, Remark etc.)
  - OpenMP and preprocessor directives
  - Coarray keywords and statements
  - Imenu and a Fortran menu in the menu bar
  - Navigation (defun, things, Xref)
  - TOC side panel to show interactive table of content for a f90-ts buffer
    (optional package)
  - LSP server support (tested with: fortls, eglot, lsp-mode, flymake, eldoc) and
    integration with TOC (references and diagnostic)
  - Hideshow and outline support (support for external treesit-fold is
    pending)

Features can be found by the fortran menu or a transient popup bound
to the key C-c C-f.

Installation requires the tree-sitter Fortran grammar, which can be found at
  https://github.com/stadelmanma/tree-sitter-fortran

Basic setup with use-package:

  (use-package f90-ts-mode
    :mode ("\\.f90\\'" . f90-ts-mode))

See the README and MANUAL at https://github.com/mscfd/emacs-f90-ts-mode
for full documentation on options, keybindings, etc.

Bugs and features:
  https://github.com/mscfd/emacs-f90-ts-mode/issues

Notes:
- Emacs 31.1: supports 0.26, and the mode runs in both configurations.
- Emacs 30.x: should be linked against tree-sitter 0.25.x at runtime.
              Version 0.22.6 is supported as well, but has a major bug in
              the incremental reparse function, avoided by some extra full
              reparsing runs.
- Emacs 29.x: the mode runs with tree-sitter 0.20.8.  But some potentially
              expensive workarounds are required to avoid bugs.

For details see MANUAL at https://github.com/mscfd/emacs-f90-ts-mode
