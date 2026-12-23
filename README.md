# Pell-based honeywords and probability capping

Research artifacts accompanying *Pell-based honeyword generation with system-issued passwords and probability capping*. The work compares Issued-PTH with Issued-PTH-Cap and representative honeyword generators using RockYou-derived data.

## Download research artifacts

[Download the complete reproducibility bundle](https://github.com/baqiluwangzhiwang/pell-honeywords/raw/refs/heads/main/pell-honeywords-reproducibility.zip). Extract it into a local directory and run the commands below from that directory. It contains the source code, results, figures, and corpus preparation instructions. The SHA256SUMS.json file in the archive lists the hashes of its contents.

## Bundle layout

- `python/`: original main experiment, cleaning and plotting scripts.
- `results/top1000000_v33/`: complete archived main-run aggregate CSVs, paper tables, and timing measurements.
- `supplementary/`: supplementary candidate-ranking experiment code, aggregate results, and mathematical checks.
- `cap_validation/`: independent Cap validation and calibration code and result tables.
- `figures/published/`: six vector figure files used in the manuscript (five numbered figures).
- `figures/source/`: editable source artwork; `pell/figures/` provides plotting inputs and Lucide artwork.
- `data/`: corpus preparation instructions, SHA-256 and aggregate corpus statistics.

## Setup and main experiment

Python 3.11 is the recorded main-run version. Install the dependencies with `python -m pip install -r requirements.txt`. For GPU training, use a PyTorch installation appropriate to your CUDA environment. See `results/top1000000_v33/environment_original.txt` for the archived environment report.

Prepare the data as described in the extracted `data/README.md`. From the repository root, use the archival command (a new run tag avoids overwriting archived CSVs):

```bash
python python/pell_honeyword_rockyou_experiment_v4.py --top-n 1000000 --gen-corpus 200000 --deep-corpus 200000 --oracle scheme --res-tag reproduction
```

The exact historical tag was `v33`. The raw experiment contains ten methods; the manuscript reports nine (excluding Issued-PTH-Filter). The original run includes a supplementary legacy Oracle score, which is excluded from the manuscript's reported nine attacker heatmaps. The five seeds are 11, 23, 47, 71, and 89; candidate-set sizes are 4, 10, 20, and 50. The split is 1200/300/600 accounts per seed, method and k. LSTM/CNN run only at k=20. The model uses empirical frequencies and gamma=1. ASCII 33–126 excludes space; the archived environment reports an older cleaned-row count. The exact current corpus is documented in data/corpus_manifest.json. PCFG/Markov train on the full top-million weighted pool; the historical environment file's shorthand is not a precise description. The neural background stage uses 200,000 passwords with randomly constructed labels. This is the recorded training procedure.

The main result CSV includes one row per attacker in each condition. FPP is repeated across attacker rows. Deduplicate by seed/method/k before aggregating FPP. An observed zero is a finite-sample estimate.

## Supplementary evaluation

Using the exact local corpus, first regenerate the model cache by running the main script. Then:

```bash
python supplementary/代码/verify_probabilities.py
python supplementary/代码/run_supplement.py
python supplementary/代码/extend_issued_diagnostics.py
python supplementary/代码/analyze_results.py
```

Supplementary scripts use the original main sampling functions and stored candidate order; their local caches are generated from the corpus. The archived aggregate results are included. Use a separate checkout for fresh runs because these scripts write results in their own directories.

Independent Cap validation (five new seeds, 20,000 accounts per seed):

```bash
python cap_validation/validate_human_holdout.py
```

The holdout metadata records the hash of an earlier main-script revision (42361d2c...). The current frozen source is the later v33 source (c146096d...). The archived validation output and protocol scripts are retained, but the earlier main-source revision was not recovered, so byte-for-byte reproduction of that holdout is unverified. The independent FNP is based on candidate-probability ranking. It is a distinct evaluation from the main experiment's Feature-BEST and Content-P-Diagnostic scores. At k=20, alpha=3, beta=1000, the independent Q-observed validation recorded 44 false alarms among 100,000 accounts.

## Recreate plots from archived aggregate results

```bash
python python/plot_top12_heatmaps_20261103.py
python pell/figures/experiments/compact_20261107/build_compact_figures.py
python python/plot_alarm_threshold.py
python python/plot_generation_cost.py
python python/draw_pell_framework_protocols_20261103.py
```

The architecture figure was edited in Visio; the VSDX and exported PDF are provided. The framework script uses bundled Lucide assets with their upstream license. The plot-building scripts use the archived data and do not retrain attack models. Fonts may vary by operating system. The framework renderer defaults to Windows Times New Roman font files; on other systems set PELL_FONT_REGULAR and PELL_FONT_BOLD to corresponding TrueType files.

The archived main and independent results are preserved as documented research evidence. The original experimental code and recorded raw CSVs are unchanged. The current plot builds and small mathematical checks were run on the archived aggregate results; full training and the large-sample validation were not rerun. Relocated helper scripts use project-relative paths. The paper's underlying probability and experimental settings have been retained.
