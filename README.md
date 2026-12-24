# LOWPASS

A daily trivia game in pixel art. Name something whose real number fits between the min and the max, then watch your aircraft fly to it. The closer to an edge, the more you score.

Open `index.html` in a browser. Everything is in that one file: no build step, no external requests.

## Modes

- **Daily mission:** five questions, seeded from the local date, the same for everyone. The fifth has an optional space climb with a tighter range and double points.
- **Endless:** ranges tighten as you go.

Both give you three lives. A wrong answer costs one and your aircraft has to escape; losing the third ends the flight.

## Scoring

| Result | Where | Points |
| --- | --- | --- |
| Safe | Middle of the range | 100 |
| Close | Near an edge | 300 |
| Edge | Right next to an edge | 700 |
| Perfect | At least as close to that edge as the best headline answer | 1,500 |
| Too high or too low | Outside the range | 0 and a life |

Finishing a daily mission without losing a life adds 500. Points are also paid as LP, which buys aircraft.

## Aircraft

Fifteen, from the 1934 Martin B-10 to the F-47. They change looks, sounds and escapes only, never the odds. Threats follow the era: flak for the oldest, a boosted 1960s missile, a corkscrewing short-range one, then a fast pair. Airliners meet storms instead. The F-47's real shape is not public, so its drawing is a guess.

## Leaderboard

The shared daily board needs the storage of the hosted Claude artifact. Opened as a plain file, the game shows this device's own recent days instead.

## Data

- Populations: World Bank, 2025 (Taiwan and Vatican City: Wikidata)
- Films, structures and events: Wikidata, with headline entries checked against Wikipedia. Films count from their first release anywhere.
- International goals: Wikipedia, December 2026 (Zico: RSSSF)

The `DB` array holds the headline entries that set each range. The `more-*` lists only widen which typed answers are accepted. Changing `DB` changes the daily missions, so avoid it mid-day.

## Font

Jersey 15, embedded under the SIL Open Font License.
