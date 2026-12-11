# Go Viral · Kurdan mini game

A one-page mobile game for the Kurdan Instagram bio. Bounce the lime ball up the feed: lime posts launch you, fake posts crumble, jump on spam bots. Height = followers.

## Put it online with GitHub Pages (about 2 minutes)

1. On github.com, create a new **public** repository, e.g. `go-viral`.
2. Click **Add file → Upload files** and drag in everything from this folder: `index.html`, `logo.png`, `favicon.png`, `og.png`, `README.md` and the `lm` folder (landmark drawings). Click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: main / (root)**, then **Save**.
4. After a minute the game is live at `https://kurdanagency.github.io/go-viral/`.
5. Put that link in the Instagram bio (Edit profile → Links).

## Game modes

Every 1,000 followers the game switches, in a loop:

| Followers | Mode | Controls |
|---|---|---|
| 0–999 | **Jump**: bounce up the feed | hold left/right side · ← → or A / D |
| 1K–1,999 | **Flappy**: fly through stacks of posts (+40 each) | tap · Space / ↑ |
| 2K–2,999 | **Piano**: tap the lime posts in order (+12 each, VIRAL tiles +40) | tap the lane · D F J K |
| 3K… | back to Jump, and the loop repeats, faster each time | |

## What players get

- Works with touch (iPhone, iPad, Android), mouse and keyboard (arrow keys or A / D, Space to play).
- Background music made in the browser: layers join as you climb (daf at 300 followers, the riff at 1K).
- **Story card:** at game over the player gets a 1080×1920 card with their score. "Share to your story" opens the phone's share menu (pick Instagram → Story) and copies `@kurdan.agency` so they can paste it as a mention. Instagram doesn't let a website add the tag by itself, so the handle is also printed on the card.

- **Kurdistan landmarks:** lime line sketches pass by as you climb: Sulaimaniyah (Goizha & the Grand Mosque, and the horse statue at Bardarki Sara), Dukan Lake, Erbil Citadel, Mudhafaria Minaret, Zakho's Delal Bridge, Gali Ali Beg Waterfall, Amedi, Korek cable car and Halgurd peak. The card shows the furthest one reached.
- **Share reward:** sharing to a story unlocks new balls (Gold Shades after 1 share, Heart Eyes after 3). Unlocks are saved on the player's own phone.

## Editing

- The **DM KURDAN** button links to `https://ig.me/m/kurdan.agency`. Search for it in `index.html` to change it.
- Landmark drawings are the PNGs in `lm/` (lime lines on transparent). The list of landmarks is `LM` in `index.html`, and `LM_ART` picks which PNG each one uses.
- Landmarks are in the `LM` list (height in followers, name, city, and the sketch as SVG path data).
- The text on the story card is in the `makeCard` function.
- Ranks are in the `RANKS` list and milestone banners in the `MILES` list inside `index.html`.
- Best scores are saved on each player's own phone only.
