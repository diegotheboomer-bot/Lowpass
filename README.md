# LOWPASS

A daily calibration game. Name something whose real number fits between the terrain and the radar, then watch your aircraft fly to it. The closer you cut it, the more you score.

Open `index.html` in a browser. Everything is in that one file: no build step, no external requests.

## Modes

- **Daily mission:** five questions, seeded from the local date, the same for everyone. The fifth has an optional Icarus climb with a tighter corridor and double points.
- **Endless arcade:** corridors tighten as you go. The run ends at your first shootdown or crash.

## Scoring

| Result | Where | Points |
| --- | --- | --- |
| Cruise (CRZ) | Middle 60% | 100 |
| Close call (CLS) | Outer 20% | 300 |
| Razor (RZR) | Outer 5% | 700 |
| Ghost (GST) | No database entry is closer to that edge | 1,500 |
| Splashed (SAM), Impact (CFIT) | Outside the corridor | 0 |

Finishing a daily mission without a loss adds 500.

## Aircraft

P-51D, F-86, F-4, SR-71, F-16, F-22 and F-47. They change the drawing, cockpit colours and trail only, never the odds. The F-47's real shape is not public, so its drawing is an interpretation.

## Data

- Populations: World Bank, 2025
- Film years, landmark heights, historical dates, aircraft figures: Wikipedia
- International goals: Wikipedia, December 2026 (Zico: RSSSF)

Edit the `DB` array in `index.html` to change entries. Doing so also changes the daily missions, so avoid it mid-day.

## Fonts

Saira Stencil One, Barlow Condensed, B612 and JetBrains Mono, embedded under the SIL Open Font License.
