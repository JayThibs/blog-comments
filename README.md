# blog-comments

The comment threads for [jacquesthibodeau.com](https://jacquesthibodeau.com).

There is no code here. The site is a static export with no server and no
database, so a reply left under a post is stored as a GitHub Discussion in this
repository instead. [giscus](https://giscus.app) is what puts them on the page.

- **To reply to a post**, use the box at the foot of the post rather than
  opening a discussion here. giscus opens the thread on the first reply and
  titles it with the post's path, and a thread opened by hand will not be found.
- **Threads live in Announcements**, which is an announcement-format category, so
  only maintainers can start one. That is deliberate: giscus starts them.
- **`giscus.json` is an allowlist.** The widget only loads on the origins named
  there. Add an origin before serving the site from a new host, or the widget
  refuses to load and the refusal looks like a broken integration.

Issues and pull requests are off. If you want to reach Jacques about something
that is not a post, the site's footer has the ways to.
