# LOWPASS

A daily trivia game in pixel art. Each question sets a goal. Name the closest answer you know in 30 seconds, then watch your aircraft fly to it.

Open `index.html` in a browser. Everything is in that one file: no build step, no external requests.

## Modes

- **Daily mission:** five questions, seeded from the local date, the same for everyone. The fifth pays double.
- **Endless:** the accepted range tightens as you go.

Both give you three lives. A wrong answer or running out of time costs one and your aircraft has to escape; losing the third ends the flight.

## Questions

Six kinds, each across films, countries, footballers, landmarks and history (history has no first-letter kind): between two numbers, exact target, highest without going over, lowest without falling short, match something else ("a movie from the year of this event"), and first letter.

## Scoring

| Result | Points |
| --- | --- |
| Best answer | 1,000 |
| Second best | 800 |
| Great | 600 |
| Good | 400 |
| In range | 200 |
| Out of range or out of time | 0 and a life |

Films and goals step at 0, 1, 2 and 4 away from the goal, history at 0, 2, 5 and 12 years. Populations and heights, and any first-letter question, step by how the well-known answers rank. An unusual answer earns a Niche pick or Deep cut badge and its own sound.

Finishing a daily mission without losing a life adds 500. Points are also paid as LP, which buys aircraft.

## Aircraft

37, from the 1934 Martin B-10 to the F-47, priced from 800 LP to 100,000 LP for the SR-71. Locked ones show as silhouettes. They change looks, sounds and escapes only, never the odds. Threats follow the era: flak for the oldest, a boosted 1960s missile, a corkscrewing short-range one, then a fast pair. Airliners meet storms instead. The F-47's real shape is not public, so its drawing is a guess.

## Leaderboard

The shared daily board needs the storage of the hosted Claude artifact. Opened as a plain file, the game shows this device's own recent days instead.

## Data

- Populations: World Bank, 2025 (Taiwan and Vatican City: Wikidata)
- Films, structures and events: Wikidata, with headline entries checked against Wikipedia. Films count from their first release anywhere.
- International goals: Wikipedia, December 2026 (Zico: RSSSF)

The `DB` array holds the headline entries the questions are built from. The `more-*` lists widen which typed answers are accepted. Changing `DB` changes the daily missions, so avoid it mid-day.

## Font

Jersey 15, embedded under the SIL Open Font License.
