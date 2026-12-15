           ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
             ELSPELL — HUNSPELL-COMPATIBLE SPELL CHECKER IN
                            PURE EMACS LISP
           ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


      [!NOTE] This package includes LLM-generated code.

Elspell is a rewrite of Hunspell/Nuspell in pure Emacs Lisp.  It is
nearly fully compatible with Hunspell and typically achieves 10% to 30%
of the native C++ library performance.

This package only supplies a spellchecking API.  For an actual user
interface, see [jit-spell].

You will also need some Hunspell dictionaries (`*.aff' and `*.dic'
files).  They are probably already installed on your system or available
from the package manager.  Alternatively, you can get dictionaries from
the [LibreOffice dictionaries] repository and place them in one of the
directories listed in `elspell-dictionary-path', for instance
`~/.local/share/hunspell/'.


[jit-spell] <https://elpa.gnu.org/packages/jit-spell.html>

[LibreOffice dictionaries] <https://github.com/LibreOffice/dictionaries>


1 Motivation
════════════

  Currently, the options for accessing a spellchecker from Emacs are:

  • Talking to an external program (GNU Aspell, Hunspell, etc.) through
    a subprocess, via the `ispell -a' pipe interface.  This is what good
    old ispell.el, Flyspell and jit-spell traditionally use.
  • Compiling a third-party dynamic module that links against a
    spellchecking library, which is what [jinx] does.

  The problem with the `ispell -a' interface is that one cannot opt out
  of computing correction suggestions for every incorrect word, which is
  three orders of magnitude slower than just checking whether a word is
  correct.  This makes it a poor fit for on-the-fly checking of a whole
  buffer, where most of the work should be cheap yes/no checks and
  suggestions are only needed when the user actually asks for them.

  Dynamic modules solve the performance problem, but require every user
  to have a working compiler toolchain and the development headers of
  the spellchecking library.

  Other conceivable approaches are:
  • Linking Emacs itself against a spellchecking library.  This seems to
    have been ruled out, judging by the fact that it never happened.
  • A foreign function interface (FFI) in Emacs, which would allow
    calling Hunspell or a similar library directly.  Such a feature has
    been rejected by the Emacs maintainers.
  • A small helper program, talking to Emacs over a pipe with a better
    protocol than `ispell -a'.  This can be done, and with prebuilt
    binaries for every OS it could potentially "just work".

  Apart from that, a pure Emacs Lisp implementation is really the only
  option left for a good spellchecking experience that works out of the
  box, with no distribution hurdles.

  Moreover, this package is an interesting experiment in how far Emacs
  Lisp can be pushed.  It performs better than I would have guessed.


[jinx] <https://github.com/minad/jinx>


2 Compatibility with Hunspell
═════════════════════════════

  We aim to be compatible with the widely available Hunspell dictionary
  format and, within reasonable bounds, with Hunspell's behavior.  Among
  our benchmark dictionaries, while testing on a classical text of each
  language, we
  • fully agree with Hunspell on German (DE), English (US) and
    Portuguese (BR), and
  • diverge on 0.56% of words in Korean and 0.09% of words in Hungarian.

  Some key discrepancies currently are:
  • We use Emacs's built-in casing logic, which, depending of your
    configuration, may disagree with Hunspell's handling of ı (dotless
    i) and İ in Turkic languages.
  • We reject words like STRAßE (that's all caps with a lowercase sharp
    s inside), while Hunspell accepts it.
  • The `COMPLEXPREFIXES` feature is unsupported.
  • Phonetic suggestion are not implemented.

  Of the 82 dictionaries available in Debian, we can load and use 79;
  one, Central Kurdish, uses `COMPLEXPREFIXES`, and two, Bengali and
  Mongolian, seems to some malformed rules.


3 Benchmarks
════════════

  Here we provide some comparisons between Hunspell and Elspell running
  with native compilation and simple bytecode compilation.  Times are
  the average per word.  The first rows exclude garbage collection,
  while "with GC" includes the time consumed by GC with its default
  settings.

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   CHECK      Hunspell      Elspell, native  Elspell, bytecode  Dictionary size (aff/dic) 
  ────────────────────────────────────────────────────────────────────────────────────────
   en_US      0.59 µs (1×)  2.6 µs (4.5×)    4.0 µs (6.8×)      50/79,013                 
   (with GC)                4.3 µs (7.3×)    5.7 µs (9.6×)                                
   ko         4.6 µs (1×)   19 µs (4.1×)     27 µs (6.0×)       98,577/101,597            
   (with GC)                28 µs (6.2×)     37 µs (8.1×)                                 
   pt_BR      4.6 µs (1×)   34 µs (7.4×)     63 µs (13.6×)      25,829/312,368            
   (with GC)                37 µs (8.1×)     66 µs (14.3×)                                
   de_DE      4.9 µs (1×)   8.9 µs (1.8×)    15 µs (3.1×)       473/75,711                
   (with GC)                15 µs (3.0×)     21 µs (4.3×)                                 
   hu_HU      10 µs (1×)    50 µs (4.9×)     81 µs (7.9×)       24,542/96,940             
   (with GC)                73 µs (7.1×)     104 µs (10.2×)                               
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  For suggesting corrections, the gap with Hunspell is larger.  Since
  corrections are typically used in interactive context, this matters
  less for usability.

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   SUGGEST  Hunspell     Elspell, native  Elspell, bytecode 
  ──────────────────────────────────────────────────────────
   en_US    12 ms (1×)   51 ms (4.2×)     74 ms (6.0×)      
   ko       104 ms (1×)  554 ms (*)       556 ms (*)        
   pt_BR    61 ms (1×)   222 ms (3.6×)    299 ms (4.9×)     
   de_DE    29 ms (1×)   188 ms (6.4×)    284 ms (9.7×)     
   hu_HU    8.6 ms (1×)  155 ms (18.0×)   183 ms (21.3×)    
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  There is a 500 ms timeout (GC excluded) when computing suggestions;
  the results for Korean mean that we reach that timeout on practically
  every word.


4 Development
═════════════

  The Makefile has targets for the usual development tasks:

  • `make' byte-compiles the package.
  • `make hunspell nuspell' fetches the reference versions of those
    programs.
  • `make tests' runs the test suite, which includes the Hunspell tests.
  • `make compare' checks that Elspell and Hunspell find the same
    misspelled words in Emacs's `etc/HELLO' (or `COMPARE_FILE'), for
    every dictionary distributed in Debian.
  • `make bench' runs the benchmarks shown above, on classic texts
    downloaded from Project Gutenberg and Wikisource.
