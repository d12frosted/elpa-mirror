`insta-pocket.el` is an Emacs client for interacting with the
Instapaper API, allowing users to manage their bookmarks, folders,
and reading content directly from Emacs.

This package provides functionalities such as:
- Authenticating with a personal access token.
- Retrieving a list of bookmarks along with their metadata, including
  starred status and tags.
- Adding new URLs to the user's Instapaper account.
- Archiving or unarchiving bookmarks.
- Moving bookmarks between different folders.
- Starring or unstarring bookmarks to mark them for later reference.
- Viewing standard lists and selecting custom folders by ID.

The user interface is built around `tabulated-list-mode`, making it easy
to view and interact with bookmarks in a structured format.
The package authenticates requests to Instapaper API v2 with a bearer
token generated for the user's own account.

To start using `insta-pocket`, generate a personal access token from the
Instapaper Applications page and set it with
`insta-pocket-set-access-token'.

Usage:
- Use `M-x insta-pocket` to launch the Insta Pocket interface.
- Use the key bindings within the mode to interact with bookmarks. For
  instance, "o" to read, "a" to archive, and more.

This package is licensed under the GNU General Public License v3.
