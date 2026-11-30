# owenzidar.com

Static personal website (9 pages: Home, Bio, CV, Research, Teaching, Book, Press, Other, Contact).
Style: Raj Chetty's site (centered name, text nav, featured work) and Henrik Kleven's site (condensed headings, rounded photo, CV button, icon row, press clippings grid).

## How to edit

1. Edit the page body in `src/<page>.html` (plain HTML; the top two comments set the page title and description).
2. Run `python3 build.py`. This wraps each body in the shared header, nav, and footer and writes `index.html`, `bio.html`, etc. to this folder.
3. Open `index.html` in a browser to check.

Never edit the root `*.html` files directly; `build.py` overwrites them. Nav items and order live in the `NAV` list in `build.py`. Styles are in `assets/css/style.css`.

To update the CV: replace `files/OwenZidarCV.pdf` (no rebuild needed).

## Publishing (live since Oct 6, 2026)

- Hosted on **GitHub Pages**: repo `github.com/omzidar/owenzidar.com` (public, branch `main`, root folder). `CNAME` file = `owenzidar.com`; HTTPS enforced.
- Domain registered at **GoDaddy** (account 51283181, omzidar@gmail.com; paid through Apr 2, 2027, auto-renew). DNS: four A records `@` -> 185.199.108/109/110/111.153; CNAME `www` -> `omzidar.github.io`. GoDaddy forwarding to scholar.princeton.edu was removed.
- GitHub CLI lives at `~/.local/bin/gh` (logged in as omzidar).
- `_archive_princeton/` is git-ignored and never uploaded.

`build.py` also writes `404.html`, `sitemap.xml`, `robots.txt`, share-preview tags (images: `assets/img/og-default.jpg`, `og-book.jpg`), and forwarding pages for old Princeton paths (`/publications`, `/bio`, `/cv`, `/classes`, `/discussions`, `/other-writing`, `/press`, ...).

To publish an edit: change `src/<page>.html`, run `python3 build.py`, then
`git add -A && git commit -m "update" && git push` (live about a minute later).

## Where things came from (Oct 6, 2026)

- Papers, appendices, data, replication zips, discussion slides, and all course materials were downloaded from zidar.princeton.edu into `files/` so links keep working after the Princeton site goes away.
- `_archive_princeton/` (not for upload) holds a full copy of the old site's pages plus files left off the new site: the old CV, the 2020-21 RA posting, and the RA task data (two CPS zips, 100 MB and 129 MB).
- Book coverage comes from the Sept 26 Substack "Media Round Up" and the Sept 17 press email. Press-card images are the articles' own preview images, saved in `assets/img/press/`.

## Status (Oct 7, 2026)

Pages: Home, Bio / CV, Research, Book, Teaching, Press, Other, Contact (nav order set in `build.py`).
Recent decisions: blue links, title-case nav; Henrik-style home (no CV/Book buttons; icons = NBER, Substack, X, LinkedIn, Email; Scholar/Wikipedia/Bluesky removed); book description = one sentence; praise trimmed to 9 short quotes; Book page coverage trimmed to a "Selected coverage" list with the NYT Oct 2 story first under News; Press page = clippings only (full coverage-by-paper list saved in `_archive_princeton/press_coverage_by_paper.html`); early working papers, Booth courses, student/RA lists, CV summary, keynotes removed.

Oct 7: added share previews, OZ favicon, 404 page, sitemap/robots, old-Princeton-path forwarding pages, bolder Featured Work charts; Bio/CV merged (headshot download = 300dpi); service roles moved to Bio; Search Console verified (URL-prefix https://owenzidar.com/, sitemap submitted).

Oct 7 (later): Book page now has a 'Book talks, fall 2026' list (19 events; linked so far: Labyrinth, Princeton 9/28, CAP, SPIA DC, AEI, Duke, Dartmouth, Yale Law, Harvard Stone, MIT, Berkeley, NTA) — add links for Hyde Park Labs, HKS/Furman, Chicago ETA, Wharton, Swarthmore, UCLA, Haas as hosts post them. TV/podcasts list: CNN Smerconish, Fox Kilmeade, Bloomberg Businessweek, Odd Lots, At the Money, Wall Street Week, Marketplace, Erin Talks Money, Rational Reminder. Press page research grid leads with one top story per paper (WaPo/NYT TCJA, Economist top wealth, Bloomberg Capitalists [text card], WaPo JPE, WSJ JEP/cap gains/health/TPE). Removed: Fortier PR contact, Chartbook/No Mercy/PAW/MarketWatch/Tax Foundation cards, NBER 2015 interview, Booth Review podcast, MIT panel.

Oct 19: added higher-profile coverage from Fortier's Oct 15 wrap report (`books/ZZ-main street millionaires/marketing/fortier/Everywhere Millionaire Final PR Report.pdf`): Book page gets an Amazon Editors' Pick / Next Big Idea line, PW, National Review, The Week, WSJ (Ensign, ~Oct 1), Atlantic Work in Progress, Barron's, Inc., Marginal Revolution, Fox One Nation, WaPo McArdle podcast; Press page gets WSJ + Atlantic text cards. Left off on purpose: Krugman's Oct 13 post (argues mega-billionaires matter more), Eric-only spots (Capitalisn't, Motley Fool, Keen On, Schwab), Yahoo Finance (who appeared is unclear), and lower-tier/syndicated items.

Nov 19: CV replaced with the Nov 10 version; Commentary gets the NYT Oct 29 op-ed (published headline "There's a Much Better Way to Make Rich People Pay Their Share"; the CV wording differs); Bio service list gets AER: Insights Board of Editors (start year 2026 assumed; not yet on the AEA editors page).

Nov 19 (later): new Videos page (`src/videos.html`, nav after Press), titled "Selected Interviews and Talks". Interviews: Odd Lots (lead), Bloomberg TV Oct 30, CNN Smerconish, Fox One Nation, Fox 5 DC. Talks: Princeton, AEI (starts at 17:04), CAP. YouTube videos are embedded; the two Fox videos have no embeddable player, so they are still-image tiles that link out (stills in `assets/img/videos/`). YouTube embeds show "Error 153" when a page is opened as a local file; they work on the live site. Press page: added the Fortune Oct 31 Prop 13 story to the research grid.

Nov 19 (third pass): Videos page adds Bloomberg Wall Street Week (interviews; Businessweek was added then cut because it is audio over a waveform), MIT Stone Center and a self-hosted SPIA DC clip (talks). The SPIA clip is `files/video/spia-dc-2026.mp4` (7 MB, 73 s): Lavin clip 52, square-cropped from the vertical phone video and set on a blurred 16:9 backdrop; poster in `assets/img/videos/spia-dc.jpg`.

Nov 19 (fourth pass): Videos page: added Rational Reminder #428 so Interviews is a full-width lead plus six; Talks now uses the same two-column layout (Princeton full width, then AEI, CAP, MIT, SPIA DC); closing line removed.

Nov 19 (fifth pass): Videos page: Rational Reminder removed; Odd Lots moved from the full-width lead to the last Interviews tile, so Interviews is six equal tiles (Bloomberg TV, CNN, Fox One Nation, Fox 5 DC, Wall Street Week, Odd Lots). A Nov 2 Good Day New York segment could not be found online.

Nov 30: CV replaced with the December 2026 version. Book page award line now reads "Named a book of the year by The New Yorker and The Economist" (from the CV). The edit was made by hand in both `src/book.html` and `book.html`, with no rebuild. Same day, also by hand in src and root: Home and Bio say the book was named a Book of the Year by The New Yorker and The Economist and add a "His writing has appeared in..." line (Bio links it to Commentary); Home puts the book sentence in its own paragraph; Bio lists the AER: Insights board as "From 2027" (the CV PDF was re-saved to say 2027 - present and swapped in). The writing line was then cut from Home (kept on Bio). CV items left off the site on purpose (lean lists): the retitled Kuziemko paper "Hidden Americans" and the other working papers without public drafts.

## Open items

- [ ] JEP 2024 is 38(3): 61-88 per Crossref; the CV says 1-30 and "lead article". The site uses 61-88.
- [ ] Old press links that were dead now point to the Wayback Machine (only in the archived coverage-by-paper list).
- [ ] GoDaddy `www` CNAME still pointed at ghs.google.com as of Oct 6, 4:10pm; change to `omzidar.github.io` and save.
- [ ] Ask Princeton IT to redirect zidar.princeton.edu (all paths, path-preserving) to owenzidar.com.
