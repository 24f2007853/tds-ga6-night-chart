# Daily revenue extraction

`report.json` holds the exact whole-dollar revenue for each date on an interactive chart.
The chart embeds each exact value as a small digit image. `extract.txt` is the Python/Playwright
script that decodes those images and checks each value against its plotted height.
To rerun: save it as `extract.py`, then `CHART_URL="<your own chart link>" python extract.py`.
