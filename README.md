# Deep Space Observatory

A theme for [Obsidian](https://obsidian.md) that looks like an astronomical research station. It uses deep navy, muted cyan and violet, and a fine instrument grid. Labels are small, uppercase and monospaced. Tables and graphs are styled like the printouts and readouts of a control room.

Deep Space Observatory is free and always will be. If it has made your vault a nicer place to think, you can [buy me a coffee](https://buymeacoffee.com/kaveeshaonobsidian). It helps me keep this theme working as Obsidian changes, and make the next one.

<a href="https://www.buymeacoffee.com/kaveeshaonobsidian"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="217" height="60"></a>

![Deep Space Observatory](./images/gallery-reading.png)

![Deep Space Observatory in light mode](./images/gallery-light.png)

<details>
<summary>More screenshots</summary>

**Tables and checklists**

![Tables and checklists](./images/gallery-tables.png)

**Station callouts**

![Station callouts](./images/gallery-callouts.png)

**Red light, for dark adaptation**

![Red light mode](./images/gallery-red-light.png)

**Graph view on its polar grid**

![Graph view](./images/gallery-graph.png)

**Light mode: tables and checklists**

![Light mode: tables and checklists](./images/gallery-light-tables.png)

**Graph view in light mode**

![Graph view in light mode](./images/gallery-light-graph.png)

</details>

## What it looks like

- **The control room at night.** Pale starlight text on deep navy, tuned for long reading in the dark.
- **A fine instrument grid** behind every note, fixed to the pane like a viewfinder's reticle. Graph view gets a polar grid instead.
- **Notes as observation logs.** Each title carries a small uppercase kicker, and your properties read as a log line: `ENTRY 024 · SECTOR 03 · 2026-12-23`. See [The observation log](#the-observation-log).
- **Glowing active states.** The open file, the active tab, checked boxes, focused inputs and the selected command all light up in the accent.
- **Tables as instrument printouts.** Monospace uppercase headers over a lit rule, hairlines between rows, tabular figures, and registration marks at the corners.
- **Callouts as instrument panels**, plus station callouts for observing work: `[!log]`, `[!observation]`, `[!target]`, `[!telemetry]`, `[!signal]`, `[!anomaly]`, `[!orbit]`.
- **Three accent bands:** cyan, violet, and a red-light mode that turns the whole interface dim red, the way observatories protect night vision.
- **A light mode**, done as the station's printed star atlas: navy ink on pale paper.
- Styled throughout: file explorer, tabs, command palette, properties, tags, search, graph view, canvas and the empty tab. Covers Dataview, Tasks, Kanban and Calendar, with passes for mobile and print.

## The observation log

Add any of these properties to a note and they gather at the top of its properties block as one log line:

```yaml
---
entry: "024"
sector: "03"
date: 2026-12-23
---
```

The recognised keys are `entry`, `sector`, `epoch` and `date`. Any other property keeps its usual row below the log line.

Quote numbers that have leading zeros (`"024"`). YAML otherwise reads them as the number 24.

## Installing

**From Obsidian:** Settings → Appearance → Themes → Manage, search for *Deep Space Observatory*, then Install and use.

**By hand:** make a folder named `Deep Space Observatory` in your vault's `.obsidian/themes/`. Put `theme.css` and `manifest.json` from the [latest release](../../releases/latest) in it, then pick the theme under Settings → Appearance.

## Settings

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin to tune the theme. You can:

- choose the accent band (cyan, violet or red light)
- set the glow strength
- set the grid cell size, or hide the grid
- change or hide the title kicker
- turn the log strip off
- remove the image frames
- turn the status bar beacon on or off, and change its text
- change the reading, interface and instrument fonts
- switch on monospace headings for a full console look

The theme works without the plugin and uses its defaults.

## Fonts

The theme bundles no fonts and fetches nothing. It uses the first of these that your system has:

- Reading and interface: **Inter**, IBM Plex Sans, or your system's sans-serif
- Labels, code and readouts: **JetBrains Mono**, IBM Plex Mono, Cascadia Mono, or Consolas

Inter and JetBrains Mono are free, and the theme looks best with them installed.

## Licence

[MIT](./LICENSE)
