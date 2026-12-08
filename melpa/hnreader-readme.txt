This package renders hackernews website at https://news.ycombinator.com/ in
an org buffer. Almost everything works. Features that are not supported are
account related features. You cannot add comment, downvote or upvote.

; Dependencies
`promise' and `request' are required.
user must have `org-mode' 9.2 or later installed also.

; Commands
hnreader-news: Load news page.
hnreader-past: Load past page.
hnreader-ask: Load ask page.
hnreader-show: Load show page.
hnreader-newest: Load new link page.
hnreader-best: Load page with best articles.
hnreader-more: Load more.
hnreader-back: Go back to previous page.
hnreader-comment: read an HN item url such as https://news.ycombinator.com/item?id=1

; Customization
hnreader-history-max: max number history items to remember.
hnreader-view-comments-in-same-window: if nil then will not create new window
when viewing comments

; Changelog
0.3.0 2026-12-07 support toptext fix owner and hn-comment as a browser-url-handler
0.2.9 2026-08-24 add user agent
0.2.8 2025-07-02 Show title in all pages
0.2.7 2025-07-01 update title capture for page and item
0.2.6 2024-11-09 update css class capture
0.2.5 2022-11-16 handle all kinds of items
0.2.4 2022-11-16 add reply link
0.2.3 2022-11-14 add reply link
0.2.2 2022-09-27 update css class grab for entry title
0.2.1 2021-10-18 update css class grab for entry title
