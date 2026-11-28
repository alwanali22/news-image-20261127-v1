# ONE FRIDAY, ONE WORLD

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/alwanali22/news-image-20261127-v1/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/alwanali22/news-image-20261127-v1/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.13](https://img.shields.io/badge/python-3.13-blue.svg)](https://www.python.org/)

A one-page newspaper that sums up Friday 27 November 2026 in a single
1024x1024 image — 36 dated stories across 8 regions, with real file photos
of the day's three leads (Kuwait drone strike, Gaza strikes, the Macy's
parade that never marched), a stat bar, a UTC timeline, a numbered world
map, and a DATE CHECK box that names what was deliberately left out.

Entry for the [make.fun](https://make.fun/bounty/news-image-20261127)
`news-image-20261127` bounty.

## Run

```sh
python3 main.py
```

Writes `output/entry.png` (or `$MAKEFUN_OUTPUT_DIR/entry.png` when set).
Pure Python standard library, no network, deterministic: two runs produce
byte-identical output.

## How it is made

- `main.py` draws the whole newspaper in code: a hand-written 5x7 bitmap
  font, flat vector illustrations for the ten mid stories, and a simplified
  world map with numbered pins 1-13.
- The three lead photographs are real file photos from Wikimedia Commons,
  shipped as raw RGB inside gzip files under `assets/` (never as blobs in
  the source): a NASA satellite view of Kuwait (public domain), Gaza
  damage by APAimages (CC BY-SA 3.0), and the Macy's balloon inflation by
  Rhododendrites (CC BY-SA 4.0). Captions on the image say "file photo".
- All figures come from the day's reporting; every story is dated Friday
  27 November 2026 in at least one time zone. See the DATE CHECK box in
  the image for what was left out on purpose.

## License

MIT — see [LICENSE](LICENSE).
