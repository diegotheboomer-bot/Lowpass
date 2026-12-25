# LOWPASS

A daily trivia game in pixel art. Each question sets a range or a limit. Name something as close to an edge as you can in 30 seconds, then watch your aircraft fly to it.

Open `index.html` in a browser. Everything is in that one file: no build step, no external requests.

## Daily mission

Five questions, seeded from the local date, the same for everyone. The fifth pays double. You have three lives. A wrong answer or running out of time costs one and your aircraft has to escape; losing the third ends the flight.

## Questions

Nine subjects: films, video games, TV shows, famous people, companies, historical events, footballers, landmarks, and countries by population. A day uses five different ones: three from films, TV, games, people and countries, and two from the rest. It normally has five different styles:

- a plain range or limit
- a decade or century
- a first letter
- a group, such as "a Spielberg movie" or "an African country"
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

The steps are spread evenly inwards from each edge, so the middle of a range is worth least. The top step always reaches at least the best headline answer. An unusual answer earns a Niche pick or Deep cut badge and its own sound.

Finishing a daily mission without losing a life adds 500. Points are also paid as LP, which buys aircraft.

## Aircraft

37, from the 1934 Martin B-10 to the F-47, priced from 800 LP to 100,000 LP for the SR-71. Locked ones show as silhouettes. They change looks, sounds and escapes only, never the odds. Threats follow the era: flak for the oldest, a boosted 1960s missile, a corkscrewing short-range one, then a fast pair. Airliners meet storms instead.

While a question is up, the ground goes by at a pace set by the aircraft's real top speed. Fighters and gunships meet rivals, airliners and transports get an escort, and the SR-71, U-2 and X-15 are chased by a missile that cannot keep up. This is scenery and never touches the score or lives; it is off when the device asks for reduced motion.

The F-47's real shape is not public, so its drawing is a guess.

## Leaderboard

The shared daily board needs the storage of the hosted Claude artifact. Opened as a plain file, the game shows this device's own recent days instead.

## Data

- Populations: World Bank, 2025 (Taiwan and Vatican City: Wikidata)
- Films, structures and events: Wikidata, with headline entries checked against Wikipedia. Films count from their first release anywhere.
- People, games, shows, companies and groups: Wikidata, December 2026. The headline entries were picked from the best known and reviewed by hand; the longer lists are as Wikidata has them.
- International goals: Wikipedia, December 2026 (Zico: RSSSF)

The `tags-*` lists hold the groups. The `DB` array holds the headline entries the questions are built from. The `more-*` lists widen which typed answers are accepted. Changing `DB` changes the daily missions, so avoid it mid-day.

## Font

Jersey 15, embedded under the SIL Open Font License.
