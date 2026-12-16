# Daily revenue chart extraction

`report.json` holds the exact whole-dollar revenue for each date on the interactive chart.
An AI agent wrote `extract.txt`, a Python/Playwright script that decodes the digit image
embedded for each point and checks it against the plotted height.

Rerun: save `extract.txt` as `extract.py`, set `CHART_URL` to your own chart link, run `python extract.py`.
