<h1 align="center">Esc</h1>

<p align="center">
  Effect Size Calculator: find out how much a statistical result matters, without writing code.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyQt6-41CD52?style=for-the-badge&logo=qt&logoColor=white" alt="PyQt6">
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=black" alt="SciPy">
  <img src="https://img.shields.io/github/license/Hezi777/Esc?style=for-the-badge" alt="MIT license">
</p>

<p align="center">
  <a href="#choosing-a-measure">Choosing a measure</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#tech-stack">Tech stack</a>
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

| Layer | Technology |
|---|---|
| Interface | PyQt6 |
| Data | pandas, NumPy, openpyxl |
| Statistics | SciPy, Pingouin |
| Charts | Matplotlib, Seaborn |

## License

[MIT](LICENSE)
