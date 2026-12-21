# catcreature.github.io

The public home and privacy pages for catcreature's apps, served by GitHub Pages at
<https://catcreature.github.io/>.

It exists because Google's OAuth consent screen will not let an app be published without an
**Application home page** and an **Application privacy policy** URL on a domain you control, and
because `github.io` is a domain whose root can only be served from a repository with this exact
name — which is also where a Google Search Console verification file has to sit.

| Path | Page |
|---|---|
| `/` | one-line index of the apps |
| `/yt-calendar/` | YT Calendar's home page (the OAuth "Application home page") |
| `/yt-calendar/privacy.html` | YT Calendar's privacy policy (the OAuth "privacy policy" link) |
| `/yt-coach/` | YT Coach's home page (the OAuth "Application home page") |
| `/yt-coach/privacy.html` | YT Coach's privacy policy (the OAuth "privacy policy" link) |
| `/style.css` | one stylesheet for all of it |

Rules for anything added here:

- **No scripts, no web fonts, no third-party anything.** A privacy policy that loads a tracker is
  not a privacy policy, and these pages say they load nothing.
- **Plain static HTML.** No build step, no framework: what is in the repo is what is served.
- **A page must be true about the app it describes.** If what an app reads, keeps or sends ever
  changes, its policy changes in the same commit, and the date at the top of the policy changes too.
- **No email addresses or other personal details on these pages**, which are public and indexed.
  Contact goes through this repository's issues, or the support email Google already shows on the
  app's own consent screen.
- A Google Search Console verification file (`google<token>.html`) belongs in the root, next to
  `index.html`.
