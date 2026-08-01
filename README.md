# kotobase-dict

Prebuilt dictionary data downloaded on demand by
[Kotobase Mobile](https://github.com/reydelatorre/KotobaseMobile). Nothing here
ships inside the app — the app fetches a release asset when the user asks for it
in Settings, and deletes it when they remove the dictionary.

## `ja-def.jsonl.gz` — Japanese-Japanese definitions

111,163 Japanese entries, one gzipped JSONL line each:

```json
{"w":"気持ち","p":"noun","k":0,"g":["外界の変化に応じて、内心に生ずる…","身体に感じる快・不快の感覚。"]}
```

| key | meaning |
|---|---|
| `w` | headword |
| `p` | part of speech |
| `k` | sort rank — ordinary words before names and single characters |
| `g` | up to four definitions, in Japanese |

Built from the Japanese Wiktionary extract published by
[kaikki.org](https://kaikki.org/jawiktionary/) with
[`scripts/build-jj-dict.js`](https://github.com/reydelatorre/KotobaseMobile/blob/main/scripts/build-jj-dict.js)
in the app repo. That script keeps Japanese entries only, drops the ones whose
every gloss is a cross-reference rather than a definition, and caps each entry
at four senses — 397 MB down to 4 MB, which is the difference between a download
a phone can take and one it cannot.

## Licence

Wiktionary text is licensed
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
This derived file is distributed under the same licence, as that licence
requires. See `ATTRIBUTION.txt` in each release.
