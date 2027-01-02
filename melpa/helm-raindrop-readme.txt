
This package lets you search your Raindrop.io items with Helm.  Items
are cached in a local file that is updated periodically, and you can
search them by title, URL, tag, note, highlight or collection name.

Setup:

  (setq helm-raindrop-access-token "Your app test token")
  (setq helm-raindrop-collections '(("Tech" . "123456")))
  (helm-raindrop-initialize)

Create a test token at https://app.raindrop.io/settings/integrations.
The collection ID is the number in https://app.raindrop.io/my/123456.

Usage: M-x helm-raindrop RET
