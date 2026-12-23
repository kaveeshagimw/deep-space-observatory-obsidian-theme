# Images

| File | Purpose |
| --- | --- |
| `screenshot.png` | **512x288.** The community directory listing image. Regenerate it with `scripts/screenshot.ps1`. |
| `gallery-reading.png` | Dark: kicker, log strip, headings, prose. Also the source of `screenshot.png` (`-Top 50`). |
| `gallery-tables.png` | Dark: table, checklist. |
| `gallery-callouts.png` | Dark: lists, minor headings, station callouts. |
| `gallery-red-light.png` | Dark, red-light accent band. |
| `gallery-light.png` | Light: kicker, log strip, prose, table. |
| `gallery-light-tables.png` | Light: table, checklist. |
| `gallery-graph.png` | Dark: graph view on the polar grid. |
| `gallery-light-graph.png` | Light: graph view on the polar grid. |

Raw captures (`Screenshot *.png`) are git-ignored; only the renamed copies are
committed.

## Taking them

1. Copy `docs/showcase.md` into a vault and open it in Obsidian with this theme.
2. Switch to Reading view with `Ctrl+E`.
3. Capture the window with `Win+Shift+S` and save as the gallery files above.
4. Rebuild the listing image:

   ```powershell
   .\scripts\screenshot.ps1
   ```
