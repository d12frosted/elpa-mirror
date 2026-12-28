The evil twin of your keyboard: two keys, struck as one, do a single
deed.  `evil-twin' marries `key-chord' to `evil' the right way so:

  - a chord fires only in the evil states you bound it to;
  - in every other state (e.g. insert) key-chord adds ZERO latency,
    because no chord starts with those keys there;
  - nothing depends on state-transition hooks, so nothing gets "stuck".

Usage:

  (require 'evil-twin)
  (evil-twin-mode 1)
  (evil-twin-define "fj" #'previous-buffer)
  (evil-twin-define "fl" #'next-buffer)
  ;; restrict to specific states:
  (evil-twin-define "gc" #'evil-commentary '(normal visual))
  ;; or summon a whole brood of twins at once:
  (evil-twin-define-many
   '(("ow" . delete-other-windows)
     ("sl" . split-window-right)))

By default chords are bound in `evil-twin-default-states', which is the
normal and motion states -- the same states most evil navigation commands
live in.
