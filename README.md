# mado-ja-dict-data

Japanese conversion dictionary data for **Mado Browser**'s VR keyboard, distributed as an
optional on-demand download (the app fetches it when the user enables Japanese kanji input and
can remove it to reclaim storage).

## What this is

`mado-ja-dict.txt` (a GitHub **Release** asset) is a compact, cost-sorted
`reading⇥candidate1⇥candidate2…` lookup built from the permissively-licensed
[Mozc](https://github.com/google/mozc) OSS dictionary via
[`tools/build_ja_dict.py`](https://github.com/rwpersson/Mado-Browser) in the Mado repo.

This repository contains **only** derived dictionary data and its license/attribution — no
application source code.

## License / attribution

Derived from the Mozc dictionary (Google), which combines BSD-3-Clause code, the IPADIC
dictionary (Nara Institute of Science and Technology license), and public-domain parts. The
upstream terms are preserved here:

- `MOZC-LICENSE` — Mozc's top-level license.
- `MOZC-DICTIONARY-README.txt` — Mozc dictionary composition + IPADIC/NAIST terms.
