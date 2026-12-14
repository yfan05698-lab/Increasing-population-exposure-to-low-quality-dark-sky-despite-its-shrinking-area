# Increasing human exposure to low-quality dark sky despite its shrinking area

Research code • v1.0.0-rc1 • 14 December 2026

The study covers 2012–2023, a fixed domain of 198 countries and 10,944 cities, and intervention scenarios for 2050. Dark sky quality (DSQ) combines nighttime lights, aerosol optical depth and cloud conditions. A cell is classified as low quality when DSQ ≤ 0.8990.

## Run the offline verification

Download the release, extract it, and open a terminal in the directory containing this README. With Python 3.11 already installed, no package installation, network access, GPU or external files are needed. Leave assertions enabled.

```sh
python -B verify.py
python -B reproduce.py
```

The second command runs a worked cell example and recalculates figure statistics from the supplied derived inputs. Expect a few seconds on an ordinary computer. A successful run prints `PASS` and writes `results/headline.json` and CSV files. Use `python -B reproduce.py --out my_results` to change the output location. Rerunning replaces files with matching output names. The reference is [expected/headline.json](expected/headline.json).

Optional entry points

```sh
python -B pixel_demo.py
Rscript --vanilla evidence.R
python -B prepare.py new_worktree --list
```

The first command shows a synthetic cell calculation. The second uses base R to recompute the evidence summaries in [expected/evidence.csv](expected/evidence.csv) and writes `results/evidence.csv`. The third lists the destination of each research script and checks its digest. All three work offline. Tested on 64-bit Windows with Python 3.11.7 and R 4.5.1. The R calculation typically takes a few seconds.

## Numerical checkpoints

| Analysis | Result | Output under results/ |
|---|---|---|
| 20 spatial partitions | mean test ROC AUC 0.954343, weights 0.649586 / 0.198923 / 0.151491 | model_weights.csv |
| Fig. 1 | 40,426,375.25 to 38,184,956.50 km² on common endpoint support | headline.json, fig1_turnover.csv |
| Fig. 2 | 74,101,435,754 person-years of exposure, 82.4326% | fig2_cumulative_fig3_trends.csv, fig2_regions.csv |
| Fig. 3 | +95.721 million people and +0.33935 percentage points per year | fig3_annual.csv, fig2_cumulative_fig3_trends.csv |
| Fig. 4 | +5,177,661,300 person-years associated with population change, 6.9873% | fig4_counterfactual.csv, fig4_support_check.csv |
| Fig. 5a–c | 384.337 million fewer people exposed under integrated governance, including 111.146 million under integrated governance alone | fig5_intersections.csv, fig5_groups.csv |
| Fig. 5d | 172 cities, including 158 small cities, reach 50% of the city-specific single-action reduction on 3.8602% of eligible area | fig5_priority_curve.csv |
| Extended Data Figs. 1–5 | turnover, annual areas, age profiles, slope classes and 196 defined country ratios | ED1_* to ED5_* |
| Extended Data Fig. 6 | mutually exclusive intersections and the integrated-only share of 28.9188% | example/combinations.csv, fig5_intersections.csv |
| Supplementary analyses | 81 single-action rankings, 93 priority settings and five evidence summaries | S33_*.csv, evidence.csv |

## Choose a starting point

- **Check published calculations** with [reproduce.py](reproduce.py), [extended.py](extended.py) and [evidence.R](evidence.R). The inputs in [example](example/) are study aggregates, including per-city results. Only [pixel_demo.py](pixel_demo.py) uses invented cells.
- **Inspect the original workflow** with the [stage guide](docs/WORKFLOW.md) and [script index](workflow.csv). Research scripts in [src](src/) are organised by analysis stage. Use [prepare.py](prepare.py) to reconstruct their working paths before editing or running them.
- **Locate data and interpret variables** in the [data guide](docs/DATA.md), [input inventory](docs/data_sources.csv) and [locked classification settings](config/thresholds.json).

## Reproduction scope

The offline checks start with split-level summaries, area and exposure tables, unit-level trends and scenario reductions. They verify calculations and numerical consistency. Reproducing the satellite processing, original spatial model fits, raster overlays, field-data validation and finished maps also requires the external inputs, intermediate products and stage-specific configuration listed in the guides. The complete raster pipeline has not been rerun from this distribution. The archived research sources include Windows-specific scripts and comments in English and Chinese.

## Attribution and reuse

Cite the associated study and identify the exact release or commit used. This review candidate carries no new software licence grant. Third-party data, software and publications retain their own terms. No raw observation archives or access credentials are bundled.
