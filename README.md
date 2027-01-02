# big type

A full-screen typing toy for toddlers. Play it at
[typing.coilyco.dev](https://typing.coilyco.dev/), on a laptop or on a
tablet's on-screen keyboard.

![Typing C-A-T shows the word in huge white letters with a cat emoji above it](docs/screenshot.png)

Type letters and they build up huge, white on black, shrinking to fit as the
line grows. When the letters spell a thing, the thing pops up above them:
C-A-T shows a cat, and carrying on to C-A-R-R-O-T swaps a car for a carrot.
The word list is about 390 objects, animals, foods, vehicles, and bits of
nature. About 260 are drawn with the device's own emoji, and about 130 more
(ladle, windmill, submarine) with vendored line-art SVGs from
[Tabler Icons](https://github.com/tabler/tabler-icons) (MIT). Backspace deletes a letter,
Enter clears the screen, and so does going past 40 letters.

Typing stops at a dead end. A letter is kept only while the word could still
become something on the list, so C-A-R-X keeps CAR and ignores the X. A space
is kept only after a whole word. Emoji typed from the keyboard, and predictive
text that swaps a word for an emoji, never reach the screen. On a phone or
tablet, the first tap opens the on-screen keyboard and keeps it open.

It installs to a home screen as a full-screen app and keeps working offline.

## Run it

The whole app is static files in `site/`, so any local web server runs it.

```bash
just serve-plain   # http://127.0.0.1:18080, Python only, no Docker
just serve         # same port, from the built nginx image
just smoke         # build the image and check what the deploy probes depend on
just test          # pre-commit over every file
```

## Layout

- `site/` - the whole app: `index.html`, the web manifest, the service
  worker, and icons. There is no build step. `site/things/` holds the vendored
  SVGs and their MIT license, and `site/things.js` maps each word to its file.
- `scripts/things-map.json`, `scripts/vendor-things.py` - the word-to-icon
  map and the script that copies those SVGs in. `just vendor-things <checkout>`
  re-runs it against a Tabler Icons checkout at the pinned commit.
- `Dockerfile`, `nginx.conf` - an unprivileged nginx image on port 8080.
- `scripts/stage-site-artifact.sh` - stages the image's web root for the
  `build-site` workflow to upload on every push to main.

The S3 publish lives in `coilyco/deploy`, and the bucket, CloudFront host,
DNS, and TLS in `coilyco/infrastructure` under `aws-project-sites`.

## Where it came from

The page began as a claude.ai artifact. See [docs/origin.md](docs/origin.md).

## License

MIT, see [LICENSE](LICENSE).

## See also

- [AGENTS.md](AGENTS.md) - agent-facing context.
- [docs/FEATURES.md](docs/FEATURES.md) - what ships today.
