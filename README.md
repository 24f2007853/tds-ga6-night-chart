# TDS GA6: exact revenue from an interactive chart

- `report.json`: assignment ID and whole-dollar revenue for each date code.
- `extract.txt`: the Python/Playwright script that produced it, with rerun instructions.

The chart page embeds each exact value as a small PNG of pixel-font digits. The script
decodes those digits by exact glyph matching and checks each against its plotted height.
