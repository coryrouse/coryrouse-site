# coryrouse.com — site source

Master copy of the code that runs [coryrouse.com](https://www.coryrouse.com) (a single Squarespace code block), plus the website résumé.

## Files
- `site/coryrouse-site.html` — the homepage itself. **Editing this file updates coryrouse.com** (live within about 5 minutes).
- `site/squarespace-loader.html` — the small loader pasted once into the Squarespace code block; it pulls in the file above.
- `resumes/Cory_Rouse_Resume_Web-1.pdf` — the résumé linked from the site at `/s/Cory_Rouse_Resume_Web-1.pdf`.

## How to update the site
1. Ask Claude for the change, or edit `site/coryrouse-site.html` here on GitHub and commit.
2. Wait about 5 minutes, then check www.coryrouse.com on desktop and phone.

No Squarespace step is needed unless the loader itself changes. To undo a change, revert the commit.

## How to update the website résumé
Replace the file at the existing Squarespace link (`/s/Cory_Rouse_Resume_Web-1.pdf`) so the link keeps working.

## Playtest games (coryrouse.com/playtest)
- `playtest/playtest-loader.html` — pasted ONCE into a code block on the private /playtest page. It pulls in `playtest/playtest-page.html`.
- `playtest/playtest-page.html` — the Playtest page itself: borrows the homepage's styles, header and footer, then shows a card for each game; tapping a card opens the game with Full screen and Send feedback buttons.
- `playtest/games.json` — the game list. **Add an entry here to put a new game on the page** (id, title, blurb, tags, status, file, thumb, aspect).
- `playtest/*.html` — the games themselves (e.g. `chick-rush.html`). Editing a game file updates it on the page within about 5 minutes.
- `playtest/thumbs/` — card images (4:3).
- Direct link to one game: coryrouse.com/playtest#play-<id>, e.g. #play-chick-rush.
