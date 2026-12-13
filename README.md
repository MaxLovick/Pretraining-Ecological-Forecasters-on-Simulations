# Pretraining Ecological Forecasters on Simulations

I tested whether custom physics-and-ecosystem simulations can overcome real-world time-series data scarcity by pretraining forecasting models on synthetic time series data before fine-tuning on real field observations. Evaluated on 15,844 out-of-sample weekly forecasts across 83 U.S. NEON and VERA sites, simulation pretraining delivers ~4x real-world data efficiency, predictable compute scaling (`R² = 0.98–0.99`), and a 25.1% reduction in forecast error (`0.251` skill) relative to the historical seasonal average.

📄 Full Report: [Pretraining Ecological Forecasters on Simulations (PDF)](./Pretraining_Ecological_Forecasters_on_Simulations.pdf)

---

## Key Results

Accuracy is measured as forecasting skill relative to predicting the historical seasonal average (`0.00` = matches seasonal average; `0.25` = 25% error reduction). All scores are evaluated on unseen data from November 2025 to November 2026 across all 18 NEON and VERA variables.

| Forecasting System Stage (Test Year: Nov 2025 – Nov 2026) | Mean Skill | Gain |
| --- | ---: | ---: |
| Single model trained on real data only (Large, 578k, fair training length) | 0.185 | — |
| Single simulation-pretrained model (Large, 578k, 100% real data) | 0.204 | +0.020 |
| Single simulation-pretrained model (XL, 2.2M, 100% real data) | 0.209 | +0.005 |
| 13-model ensemble (8 pretrained incl. 3 XL + 5 real-data-only) | 0.222 | +0.013 |
| + Blended with seasonal averages & recent 2-year trends | 0.235 | +0.013 |
| **+ Public weather forecasts on the 3 weather variables (final system)** | **0.251** | **+0.016** |

The final system reaches **0.251 overall skill** and **0.253 across the 15 ecological variables**, beating the seasonal average on every measured quantity.

### Real-World Data Efficiency (~4x)

Across every real training data fraction tested (`6%`, `25%`, `50%`, `100%`), simulation pretraining improves real-world forecast skill by `+0.018` to `+0.022`. A simulation-pretrained model fine-tuned on 25% of real data (`0.190`) outperforms a model trained on 100% of real data alone (`0.185`).

![Real-world data efficiency curve](./figures/fig1_data_efficiency.png)

### Pretraining Compute Scaling

Across two orders of magnitude of pretraining compute (`model size × training steps`), real-world forecast skill climbs log-linearly before reaching a clear plateau: +0.0027 per doubling when fine-tuned on 6% of real data (`R² = 0.98`) and +0.0036 per doubling on 25% of real data (`R² = 0.99`).

![Pretraining compute scaling curves](./figures/fig2_scaling_curves.png)


### Performance Across All 18 Real-World Variables

![Per-variable forecast skill across NEON and VERA](./figures/fig3_variable_skill.png)

---

## Simulated Environment & Evaluation Methodology

### The Simulator
- Custom physics and ecosystem simulation written in C modeling atmosphere, rainfall, ocean mixing, soil chemistry, microbes, plants, and animals under strict conservation of matter and energy.
- Each virtual planet runs for five years before data is collected so that the planet can settle into natural seasonal cycles, then logs 4 simulated years of daily observations across 35 environmental and biological measurements with zero sensor gaps or calibration drift.
- Over 10 days of compute, 17 virtual planets generated 48 million daily observations across 13 broad pretraining categories.

### Forecaster & Zero-Leakage Test Pipeline
- **Models:** Four neural network scales — Small (`46k`), Medium (`158k`), Large (`578k`), and XL (`2.2M`) — ingesting up to 64 historical observations, missing-data masks, time of year, variable category, and strictly historical seasonal averages to output full probability distributions over the next 35 time steps (days for daily series, weeks for weekly series).
- **Real Benchmarks:** 83 U.S. field sites (47 NEON land sites, 34 NEON river/lake sites, and 2 VERA freshwater reservoirs) yielding 382 data streams (279 daily, 103 weekly) across 18 variables.
- **Strict Temporal Split:** To prevent test leakage and ensure fair stopping lengths for both pretrained and real data, models were swept from 300 to 20,000 steps on pre-May 2025 data, selected by May–October 2025 validation score (optimal lengths: 1,000–8,000 steps), retrained on all pre-November 2025 data, and scored once on the unseen November 2025 – November 2026 test year.

---

## Limits, Next Steps & Source Code

Once pretraining hits the current plateau, longer training, finer map grids, and additional planets leave accuracy unchanged—pointing to two structural bottlenecks: (1) the forecaster currently predicts one variable at a time rather than modeling cross-variable causality, and (2) coarse spatial grid cells smooth out local weather extremes.

**Next steps:**
- Revise the forecaster to model multiple correlated variables jointly.
- Upgrade simulation resolution, geology/weather dynamics, and explicit evolving genomes.
- Build a coupled multi-agent RL economic layer on top of the ecological layer to study simulation-pretrained economic world models.
