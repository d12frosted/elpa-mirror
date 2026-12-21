A small facade over the `fd-fairy' dynamic module, providing
`fd-fairy-process-make': a process-like object for a connected AF_UNIX
SOCK_STREAM socket that can send and receive file descriptors as ancillary
data.

Architecture: the module owns the socket and a reader thread.  The reader
pushes events onto a queue and writes one coalesced byte to a pipe process
created here.  The pipe process's filter runs on Emacs's main thread, drains
the queue, and calls the user's filter or inserts into the process buffer.
Lisp is never called from the reader thread.

Usage:

  (setq proc (fd-fairy-process-make
              :name "wl"
              :service "/run/user/1000/wayland-0"
              :filter (lambda (proc bytes fds) ...)))
  (fd-fairy-process-send proc bytes (list fd-handle))
  (fd-fairy-process-accept proc 0.1)
  (fd-fairy-process-close proc)

The filter receives (PROC BYTES FDS), where FDS is the list of fd handles
received in the same read, in arrival order.  This is the one deliberate
deviation from `make-network-process' filters.

See DESIGN.org for the full design.
