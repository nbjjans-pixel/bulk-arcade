# Bulk Arcade

Easy, calorie-dense recipes for gaining weight, themed on characters from **The Binding of Isaac**, **League of Legends** and **Street Fighter**.

It's a single static page (`index.html`) with no build step and no dependencies apart from Google Fonts.

## Pages

- **Home**: pick a game, plan your day with **Today's build** (a calorie and protein tracker with a rough target calculator), upgrade a plain chicken-and-rice plate in **Ornn's Plate Forge**, browse 12 power-ups and bulking tips
- **#isaac**: Isaac's Basement Kitchen, 13 recipes (Isaac, Magdalene, Cain, Judas, Azazel, The Forgotten, Samson, Keeper, Eden)
- **#league**: The Champion's Item Shop, 13 recipes (Lee Sin, Sylas, Aphelios, Gragas, Braum, Garen, Jinx, Yasuo, Tahm Kench, Darius, Ornn)
- **#street-fighter**: World Warrior Kitchen, 14 recipes (Ken, Cammy, Ryu, Chun-Li, Guile, Zangief, E. Honda, Akuma, Dhalsim, M. Bison)

- **#training**: Training Mode, four bodyweight build paths (Push, Pull, Legs, Core), each five steps from beginner to Demon tier, with stick-figure poses, form cues, a session plan and a level-up rule. Each path has a coach (Zangief, Lee Sin, Chun-Li, Braum), and every level-up unlocks one of 16 character cards that link to that character's recipe. Character emblems are original game-style badges with initials, not official art. Your levels are saved in your browser (`localStorage` key `bulkarcade-train`).

- **#progress**: Demon Arc, a progress tracker: weigh-ins with a weekly-average chart, a check that says whether you are eating enough (based on the last two weeks), push-up tests every two weeks, monthly measurements, a rank from Iron to Challenger built from consistency points, 14 achievements that stay unlocked once earned, and JSON export/import for backups. Saved under the `localStorage` key `bulkarcade-progress`.

On a first visit an arcade-style intro explains the three parts of the site (Eat, Train, Track). It shows once (`localStorage` key `bulkarcade-intro`) and can be replayed from the footer. Pages rise in when you open them, and the big moments get a banner: reaching your calorie target, a training level-up, a rank-up, an achievement and an S-tier plate. The new character card flips in when you scroll to it. With "reduce motion" turned on in the system settings, all of this is shown without movement.

Recipe and character counts on the page are worked out from the `R` array, so adding a recipe there is all it takes.

Each game page has its own visual style, and its roster shows an original game-style badge for every character. Every food illustration is an original inline SVG.

## Run it

Open `index.html` in a browser. To host it, turn on **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).

## Notes

- Calorie and protein numbers are rough per-serving estimates.
- Today's build is saved in your browser with `localStorage`.
- Unofficial fan project, not affiliated with or endorsed by Nicalis, Riot Games or Capcom. Character and game names belong to their owners.
