# BulkRNA2 (development review)
Status: Development. This repo is shared for code review.

## How to browse
- Read `app/` for PyQt5 UI and `app/core/r_env.py` for R subprocess wiring.
- R scripts live under `r/downstream/`. The embedded R runtime is excluded.

## Optional dev setup (no shipping)
```bash
conda create -n bulkrna-dev -c conda-forge python=3.10 pyqt=5 pyqtwebengine=5 plotly pandas numpy scipy kaleido -y
conda activate bulkrna-dev
python -m app.launcher



Then commit:

```bash
git add README.md
git commit -m "Add README for code review"
git push

