# LOWPASS

A daily trivia game in pixel art. Each question sets a range or a limit. Name something as close to an edge as you can in 30 seconds, then watch your aircraft fly to it.

Open `index.html` in a browser. Everything is in that one file: no build step, no external requests.

## Not launched yet

Daily missions are off until `LIVE` in `index.html` holds a start date (`'YYYY-MM-DD'`). Until then the game serves practice missions, as many as you like, from a separate shuffle, so no real daily question is given away. The first real day is mission 1 and starts everyone with a clean best score; LP and aircraft are kept.

## Daily mission

Five questions, seeded from the local date, the same for everyone. The fifth pays double. You have one life. A wrong answer or running out of time costs a life, and losing the last ends the flight. The first correct answer of a mission adds one extra life, once: a rival cuts in and is shot down.

## Questions

Fifteen subjects: films, video games, TV shows, famous people, countries, songs, albums, movie lengths, TV episode counts, historical events, landmarks, companies, books, bands and animal ages. They are dealt like cards in three-day blocks, so each comes up once every three days and never two days running. A question does not repeat within a 30-day run, and each has at least a few well known answers. The styles are:

- a plain range or limit
- a decade or century
- a first letter
- a group, such as "a Spielberg movie" or "an African country"
- a pattern in the name, such as a one-word title or a number in the title
- a clue to work out, such as "between the founding of Instagram and Euphoria"

## Scoring

| Distance from an edge | Points |
| --- | --- |
| Best answer | 1,000 |
| So close | 800 |
| Great | 600 |
| Good | 400 |
| Safe | 200 |
| Out of range or out of time | 0 and a life |

Each step is a fair share of the range or of the well known answers, whichever is kinder: So close covers at least the nearest eighth of them, Great the nearest quarter or so, Good the nearest half. An answer that looks far off in years or metres still scores well when few could beat it, and the result says how many could. The top step always reaches at least the best headline answer. An unusual answer earns a Niche pick or Deep cut badge and its own sound.

Finishing a daily mission without losing a life adds 500. Points are also paid as LP, which buys aircraft.

## Aircraft

37, from the 1934 Martin B-10 to the F-47, priced from 800 LP to 100,000 LP for the SR-71. Locked ones show as silhouettes. They change looks, sounds and escapes only, never the odds. Threats follow the era: flak for the oldest, a boosted 1960s missile, a corkscrewing short-range one, then a fast pair. Airliners meet storms instead.

While a question is up, the ground goes by at a pace set by the aircraft's real top speed. Rivals shadow you and peel off, a tanker or escort may join, and the SR-71, U-2 and X-15 are chased by a missile that cannot keep up. After a correct answer a rival is shot down; aircraft without weapons are covered by a friendly fighter. The sky also has balloons, airships, rocket launches, storms, meteors and aurora. All of this is scenery apart from the one extra life, and it is off when the device asks for reduced motion.

The F-47's real shape is not public, so its drawing is a guess.

## Leaderboard

There is no board until launch. The shared daily board needs the storage of the hosted Claude artifact. Opened as a plain file, the game shows this device's own recent days instead.

## Data

- Populations: World Bank, 2025 (Taiwan and Vatican City: Wikidata)
- Films, structures and events: Wikidata, with headline entries checked against Wikipedia. Films count from their first release anywhere.
- People, games, shows, companies and groups: Wikidata, December 2026. The headline entries were picked from the best known and reviewed by hand; the longer lists are as Wikidata has them.
- Songs, albums, books, bands, running times and episode counts: Wikidata, with headline entries checked against Wikipedia, December 2026. Songs count from their release as Wikipedia dates it; books from first publication
- Animal ages: AnAge build 15, Human Ageing Genomic Resources, CC BY 3.0. These are records, not averages
- International goals: Wikipedia, December 2026 (Zico: RSSSF)

The `tags-*` lists hold the groups. The `DB` array holds the headline entries the questions are built from. The `more-*` lists widen which typed answers are accepted. Changing `DB` changes the daily missions, so avoid it mid-day.

## Font

Jersey 15, embedded under the SIL Open Font License.
