# Changelog

All notable changes to Deep Space Observatory are recorded here. Versions follow
[semantic versioning](https://semver.org); each version is a git tag and a
GitHub release.

## 1.1.0

- The graph view as a sky survey: star-white notes joined by constellation
  lines in the band colour, nebulae and background stars over the polar
  grid, a reticle and a survey label. Hovering a note lights its links and
  neighbours. Style Settings: line strength, and a plain sky.
- A Buy Me a Coffee link, in the README and as the manifest's `fundingUrl`.

## 1.0.1

- Drop `text-decoration-color` on links, which the community directory's
  review flags as partially supported. Links still glow on hover.
- `check.ps1` now fails on the text-decoration longhands.

## 1.0.0

First version.

- Dark scheme (control room) and light scheme (printed star atlas), both
  derived from one palette.
- Instrument grid behind notes; polar grid behind the graph view.
- Observation log: a title kicker, and the properties `entry`, `sector`,
  `epoch` and `date` gathered into one log line.
- Glowing active states for the open file, active tab, checkboxes, inputs and
  suggestions.
- Instrument-style tables, code wells, callouts and tags.
- Station callouts: `log`, `observation`, `target`, `telemetry`, `signal`,
  `anomaly`, `orbit`.
- Style Settings: accent band (cyan, violet, red light), glow strength, grid
  size, kicker text, log strip, image frames, status beacon, fonts, monospace
  headings.
- Styling for Dataview, Tasks, Kanban and Calendar; mobile and print passes.
