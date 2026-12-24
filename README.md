<h1 align="center">Esc</h1>

<p align="center">
  Effect Size Calculator: find out how much a statistical result matters, without writing code.
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/aed0c7e1-f080-4c19-8d20-785ffd705cd5" width="380" alt="Esc in light mode, with file, preview and analysis settings">
  <img src="https://github.com/user-attachments/assets/4421b4f7-4392-4b59-a13a-f511cd6b7e3e" width="380" alt="Esc in dark mode">
</p>

A p-value tells you whether an effect is likely to be real. An effect size tells you whether it is big enough to care about. Esc is a small desktop app that loads a CSV or Excel file, calculates the effect size, and draws a chart you can export.

## Choosing a measure

| Your two columns | Measure | Charts |
|---|---|---|
| Category and category | Cramér's V | Bar charts, heatmap |
| Two groups and a number | Cohen's d | Box, violin and strip plots |
| Several groups and a number | Eta squared (ANOVA) | Box, violin and strip plots |
| Number and number | Pearson's r | Scatter, regression line, hexbin |

Esc also explains the result in words, previews the first 10 rows of your file, and saves charts as PNG, JPG or PDF. Each step unlocks when the one before it is valid.

## Getting started

You need Python 3.9 or later. It runs on Windows, macOS and Linux.

```bash
git clone https://github.com/Hezi777/Esc.git
cd Esc
pip install -r requirements.txt
python src/3.3.py
```

## Tech stack

Python, PyQt6, pandas, SciPy, Pingouin, Matplotlib and Seaborn.

## License

[MIT](LICENSE)
