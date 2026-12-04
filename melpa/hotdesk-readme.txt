
hotdesk keeps separate buffer lists for work, personal notes, or
projects in one Emacs session. Save each project as its own desktop
so you can reopen just the ones you need, with their saved buffers
and window layouts.

A frame's label selects its buffer list. Switch labels in one frame,
or give different frames different labels to keep their lists side by
side. Files you visit for the first time join the current frame's list.
Changing the frame's label leaves existing buffer assignments alone.

Try it with the default key bindings:

  1. Enable the mode with M-x hotdesk-mode.
  2. Label the current frame: press C-c C-d !, type work, and press RET.
  3. Visit a file that isn't already open. Press C-x C-b to see it in
     *Buffer List: work*, or use C-x b to switch within the work list.
  4. Change the frame's label to personal with C-c C-d !. The open
     buffer list redraws for personal. Your file stays in the work list.

A buffer can belong to more than one list. To see and edit assignments
across the session, open the grid with C-c C-d g.

Use `hotdesk-export' to save one project and `hotdesk-import' to bring
it into a running session alongside other projects. To save and restore
the whole session with its labels, use Emacs's `desktop-save' and
`desktop-read' with hotdesk enabled.

