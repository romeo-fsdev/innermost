# Innermost — website

The official site for **Innermost**, a hand-crafted 2D psychological adventure.
Moony follows a mysterious message into a three-floor building whose locked
ghosts speak, think, and know exactly what to say. To reach the exit, she must face
**Doubt**, **Regret** and **Fear** — and keep walking.

Built with plain HTML, CSS and a little vanilla JavaScript — no build step, no
dependencies. Art, icons and the Sistina typeface are pulled from the game's UI kit.

## Pages

| Page | What's there |
| --- | --- |
| `index.html` | Landing hero + screenshots |
| `story.html` | The message, the building and the three floors |
| `characters.html` | Moony, the three ghosts, and the doors they guard |
| `credits.html` | Credits and font attribution |

## Run locally

Any static server works:

```bash
python3 -m http.server 8087
# then open http://localhost:8087/
```

> Open it through a server rather than `file://` — browsers block the custom
> webfont over the `file://` protocol.

## Structure

```
innermost/
├── index.html
├── story.html
├── characters.html
├── credits.html
├── style.css
├── script.js
└── assets/
    ├── fonts/        Sistina (woff2, woff)
    ├── img/          hero, characters, ornaments, icon
    └── screenshots/  in-game screenshots (screenshot1-4.jpg)
```

## Notes

- Story and character copy follow the game's narrative design: three floors,
  three ghosts (**Doubt**, **Regret**, **Fear**) guarding the locked doors, and Moony's internal
  journey toward the exit.
- The hero wordmark recreates the concept's **I · nnermos · T** cartouche: the
  flanking capitals come from the Sistina face, joined by the game's
  `ornamental.png` filigree.
- The **Play Now** button is built from the game's own `normal rec` and
  `shiny rec` UI frames — normal at rest, shiny on hover/keyboard focus.
- The button links to `https://romeo-fsdev.itch.io/innermost`.
  Update it in `index.html` and `credits.html` once the final itch.io URL exists.
- The site respects `prefers-reduced-motion` and works without JavaScript.
- **Font credit:** Sistina LT via [OnlineWebFonts](https://www.onlinewebfonts.com),
  licensed under CC BY 3.0. This attribution also appears in the site footer.
