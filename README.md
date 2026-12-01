# Mini-Project 1: From Data Generation to Scientific Analysis

Neuroscience Data Analysis with Python, 2026.

## Contents

```
MiniProject_1/
├── README.md                   this file
├── requirements.txt            Python packages
├── Q1_neural_spikes.ipynb      Q1: simulating and analyzing spike trains
├── Q2_laptop_analysis.ipynb    Q2: exploratory analysis of the laptop dataset
├── laptop-price-dataset.csv    dataset for Q2
├── AI_USAGE.md                 how AI tools were used and verified
└── figures/                    all figures, saved automatically by the notebooks
```

## How to run

Python 3.11 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Open each notebook and choose **Kernel → Restart & Run All**. Both notebooks run from start to end without manual steps:
- Q1 uses fixed random seeds, so every number and figure is reproduced exactly.
- Q2 reads `laptop-price-dataset.csv` from the notebook's folder (or a `data/` subfolder).
- Every figure is written to `figures/` (created if missing).

Tested with Python 3.14, numpy 2.5, pandas 3.0, scipy 1.18 and matplotlib 3.11.

## Q1: Neural spike patterns

**Models** (5 s recording, 2 ms refractory period; spike times are cumulative sums of ISIs, so they are always ordered):

| Neuron | How ISIs are generated | Parameters | Stochastic parts |
|---|---|---|---|
| Regular | 50 ms period + Gaussian jitter | rate 20 Hz, jitter CV 0.05 | jitter, initial phase |
| Irregular | 2 ms + Exponential (Poisson process with dead time) | rate 20 Hz | every ISI |
| Bursting | bursts of max(2, Poisson(5)) spikes ~5 ms apart; Gamma intervals between bursts | 2 bursts/s, CV 0.3, ≥100 ms quiet gap | burst times, burst size, ISIs within bursts |

**Validation:** 4 groups of checks (temporal structure, statistics vs. theory incl. a KS test and a figure, edge cases from 1 ms to 1000 s and at the refractory limit, reproducibility with seeds). All checks are `assert`s, so a wrong model stops the notebook.

**Main result:** mean firing rate cannot tell the neurons apart (regular and irregular both ≈ 20 Hz). The CV of the ISIs (≈ 0.05 / 0.96 / 2.1) and the fraction of ISIs < 10 ms (0% / 15% / 81%) are stable across 100 realizations and separate the three patterns. A rule based only on observed spike times classifies 100% of new 5 s recordings correctly; with 1 s recordings the bursting neuron drops to 85%.

## Q2: Laptop market

**Cleaning:** 1275 rows, no missing values. Fixed inconsistent names (product, CPU, GPU, an encoding error), removed spec text from product names, extracted resolution/IPS/touchscreen/PPI from `ScreenResolution`, mapped 9 operating-system labels to 6 categories (`OS`), and created `Storage type` and `Storage_GB` from `Memory`. Each transformation is checked with `assert`s.

**Questions and findings:**
1. **RAM vs. price** (relationship): Spearman ρ = 0.76; median price roughly doubles when RAM doubles; the link holds within every laptop type.
2. **SSD vs. HDD at the same RAM** (group comparison): SSD laptops cost 1.3× (4 GB) and 1.6× (8 GB) more; Mann-Whitney p < 0.001.
3. **Which specs relate to price** (several characteristics): RAM, resolution and CPU frequency relate most; screen size and weight do not.

**Outliers:** 28 laptops above the IQR limit (mostly gaming/workstation) are real products and are kept; removing them changes correlations and slopes by < 5%. One laptop (EliteBook Folio, 3100 EUR) is flagged as a possible entry error.

**Limitations:** correlations are not causation (high-RAM laptops also have better CPUs, GPUs and screens), the data source and date are unknown, and some groups are small.
