# Ramo Labs website

Live at https://devtechcrew.github.io/ (GitHub Pages, from `main`). It is the one home for every Ramo Labs game page, privacy policy and `app-ads.txt`. Since 2026-12-03, new policy pages go here, not on `parth152004.github.io` or `puff-crew-privacy`.

| Game | Game page | Privacy policy |
|---|---|---|
| Depot Rush | `/depotrush/` | `/depotrush/privacy.html` (also at `/privacy.html` for older links) |
| Gummy Siege | `/gummysiege/` | `/gummysiege/privacy.html` |
| Puff Crew | `/puffcrew/` | `/puffcrew/privacy.html` |
| Ferro | `/ferro/` | `/ferro/privacy.html` |
| Huddle (private, not on Play; not listed on the home page) | `/huddle/` | `/huddle/privacy.html` (the Google sign-in consent screen links here) |

- **`app-ads.txt`** sits at the root and covers every game, because they all use one AdMob publisher (`pub-3623975265781826`). Each app's Play Console **developer website** must be `https://devtechcrew.github.io` for AdMob to find it.
- **Adding a game:**
  1. Create a folder with `index.html`, `privacy.html` and `icon.png`. Copy an existing folder; pages use `../style.css`.
  2. Add the game to the list on the root `index.html`.
- **Changing a policy:**
  1. Edit the page here.
  2. Keep it matching the game's Play Console Data safety answers.
  3. Push. The site updates in about a minute.
