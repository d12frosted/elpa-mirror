Enable `consult-jj-embark-mode', then call `embark-act' on a
minibuffer candidate.  Press C-h to see all actions for that target.

Files in `find-file'
- J d: Diff this file
- J =: Compare this file with Ediff
- J f: View this file at a revision

Commits in `consult-jj-log' or `consult-jj-revision'
- d: Diff revisions
- =: Compare revisions with Ediff
- f: List modified files
- h: List modified hunks
- F: View a file at this revision
- e: Edit this commit
- D: Edit this commit's description
- n: Create an empty commit before, after, or on top of this one
- r: Rebase this commit
- s: Squash this commit into another commit
- c f: List conflicted files
- b b: Set a local bookmark at this commit
- p: Push this commit to a Git remote using a bookmark

Files in `consult-jj-view-file-in-revision'
- RET: View this file at the selected revision
- r: Restore this version of the file in the working copy

Files in `consult-jj-modified-files'
- d: Diff this file
- =: Compare this file with Ediff
- h: List modified hunks
- s: Split the commit, keeping this file's changes in the original
- S: Squash this file's changes into another commit
- r: Restore this file by discarding its changes
- c h: List conflicted hunks

Hunks in `consult-jj-modified-hunks'
- s: Split the commit, keeping this hunk in the original
- S: Squash this hunk into another commit
- r: Restore the hunk by discarding its changes

Files in `consult-jj-conflicted-files'
- d: Diff this file
- =: Compare this file with Ediff
- h: List conflicted hunks
- u: Keep the upper side
- l: Keep the lower side
- a: Keep all sides
- r: Restore unresolved conflicts in this file

Hunks in `consult-jj-conflicted-hunks'
- u: Keep the upper side
- l: Keep the lower side
- a: Keep all sides
- r: Restore this unresolved conflict block

Bookmarks in `consult-jj-revision'
- b: Set a local bookmark at this revision
- n: Create a child commit at this bookmark
- F: View a file at this bookmark
- p: Push this bookmark to a Git remote

Remotes in `consult-jj-git-remote'
- p: Push to this Git remote
