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
- `playtest/chick-rush.html` — Chick Rush, the Lakota Ranch chicken-farming game (Phaser, NES style). **Editing this file updates the game on the playtest page** (live within about 5 minutes).
- `playtest/chick-rush-embed.html` — the snippet pasted once into a code block on the private /playtest page; it loads the game file above.
