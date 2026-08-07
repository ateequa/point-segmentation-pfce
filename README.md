# Point-supervised segmentation — LoveDA

## Files

| File | What |
|---|---|
| `main.ipynb` | Main notebook — run this |
| `REPORT.md` | Technical report |
| `requirements.txt` | Python dependencies |
| `figures/` | Saved prediction figures |
| `loveda_raw/` | LoveDA Val data |

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Data

Download [LoveDA Val.zip](https://zenodo.org/records/5706578/files/Val.zip?download=1), extract into `loveda_raw/`:

```
loveda_raw/
  Val/
    Urban/
      images_png/
      masks_png/
    Rural/
      images_png/
      masks_png/
```

Or use the existing symlink if running from this repo.

## Run

```bash
jupyter notebook assessment.ipynb
```

Run all cells top to bottom. Takes ~10 min on MPS (Mac GPU).
