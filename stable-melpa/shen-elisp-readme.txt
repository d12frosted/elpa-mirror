This is an implementation of the Shen programming language in
Elisp.  It supports Shen 43.9 on Emacs 25.1 and later.

The end goal is to provide:
1. an easy way to play with Shen with Emacs; nothing else.
2. a first-class development experience when writing Shen on Emacs,
3. ability to call Emacs Lisp function from Shen and Shen code from
   Emacs Lisp.

* Features
The *shen/repl* Emacs Lisp function that starts a Shen REPL inside Emacs.
It has the following features:

1. If shen-mode is available, the shen-elisp REPL buffer is fontified.
2. Supports tab-completion of function names.
3. It supports comments and expressions typed across multiple lines.
4. Shen<-->Elisp FFI support:
   - Call Emacs Lisp function from Shen
     - Pre-register an Emacs Lisp function with the *shen-export-elisp* macro
       in your Emacs Lisp code and then call that function with the same name
       prefixed with ~elisp.~.
     - Call any Emacs Lisp function with the *elisp.call*
   - Call Shen functions from Emacs Lisp with *shen-funcall*
5. Interrupt a long running expression in *shen/repl* by typing C-g
6. Stop the *shen/repl* by typing C-d at an empty prompt or C-c C-d
   otherwise.
