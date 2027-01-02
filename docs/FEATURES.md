# Features

What `big-type` currently ships.

## Inventory

- **Spell-a-thing typing toy** - typed letters build up white on black and
  shrink to fit, and a word from the built-in list of about 260 things pops up
  its emoji picture. Keys that lead to no listed word are ignored, so every
  word on screen is on its way to a thing. Words never break across rows. Works with a physical keyboard and with the on-screen keyboard
  on phones and tablets. See [origin.md](origin.md).
- **Second picture source** - about 130 more words draw a vendored Tabler
  Icons SVG (MIT, pinned in `scripts/things-map.json`) in the page's white, where
  the emoji list has no picture. A word the emoji list holds keeps its emoji.
  The service worker caches the icons for offline play.
- **Installable offline app** - a web manifest for full-screen home-screen
  install, and a network-first service worker so the toy opens with no signal.
- **Site artifact** - `build-site` uploads the unprivileged nginx image's web
  root on every push to main, and `coilyco/deploy` publishes it to S3.

## See also

- [README.md](../README.md) - human-facing intro.
- [AGENTS.md](../AGENTS.md) - agent-facing context.
