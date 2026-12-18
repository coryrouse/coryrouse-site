# coryrouse.com — site source

Master copy of the code that runs [coryrouse.com](https://www.coryrouse.com) (a single Squarespace code block), plus the website résumé.

## Files
- `site/coryrouse-site.html` — the homepage itself. **Editing this file updates coryrouse.com** (live within about 5 minutes).
- `site/squarespace-loader.html` — the small loader pasted once into the Squarespace code block; it pulls in the file above.
- `site/Cory_Rouse_Resume.pdf` and `site/Cory_Rouse_Speaker_One-Sheet.pdf` — the résumé and one-sheet linked from the homepage.
- `site/fonts/` — the site's fonts (self-hosted, so visitors' browsers don't contact Google). Licenses are in the same folder.

## How to update the site
1. Ask Claude for the change, or edit `site/coryrouse-site.html` here on GitHub and commit.
2. Wait about 5 minutes, then check www.coryrouse.com on desktop and phone.

No Squarespace step is needed unless the loader itself changes. To undo a change, revert the commit.

## How to update the website résumé
Replace `site/Cory_Rouse_Resume.pdf` here, then update the résumé link in `site/coryrouse-site.html` to the new commit. Before publishing, check it against the public-materials rules (no unannounced projects or internal program names).

## Playtest games (coryrouse.com/playtest)
- `playtest/playtest-loader.html` — pasted ONCE into a code block on the private /playtest page. It pulls in `playtest/playtest-page.html`.
- `playtest/playtest-page.html` — the Playtest page itself: borrows the homepage's styles, header and footer, then shows a card for each game; tapping a card opens the game with Full screen and Send feedback buttons.
- `playtest/games.json` — the game list. **Add an entry here to put a new game on the page** (id, title, blurb, tags, status, file, thumb, aspect).
- `playtest/*.html` — the games themselves (e.g. `chick-rush.html`). Editing a game file updates it on the page within about 5 minutes.
- `playtest/thumbs/` — card images (4:3).
- Direct link to one game: coryrouse.com/playtest#play-<id>, e.g. #play-chick-rush.
