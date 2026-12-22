Publish Emacs buffers or regions to brewpage.app, a simple pastebin service.
After publishing, the generated URL is copied to the kill ring and displayed
in the minibuffer for easy sharing.

Usage:
  M-x brewpage-publish-region    - Publish selected region
  M-x brewpage-publish-buffer    - Publish entire buffer
  M-x brewpage-copy-manage-link  - Copy the last page's private
                                   management link (edit or delete it)

Pages are unlisted by default: only people with the link can open them.
To list pages in the public BrewPage gallery, where anyone and search
engines can find them:
  (setq brewpage-public t)
