# Running the models

Run commands from the repository root. See [data_sources.md](data_sources.md) for input providers. Local inputs and generated outputs can be kept under `inputs/` and `work/`.

## Trained weights

- `checkpoints/primary/` contains the N-SMAR-PINN and SMAR-PINN weights for the 10–60 cm primary retrieval, including the checkpoints used for CONUS inference.
- `checkpoints/deep_profile/` contains the separately trained seed-42 models for the 0–100 cm profile benchmark with collocated SMAP L4 surface wetness.
- `checkpoints/geographic/` contains the geographic fold weights and the corresponding random split refit (F0). Match each checkpoint with its own scaler and fold preprocessing JSON.

The model checkpoints retain the archived tensors, feature order and model configuration. Machine-specific file locations were removed. The static feature scalers are also provided in JSON. For a finite input after the applicable imputation and clipping, the standardized feature is `(value - mean) / scale`. See `checkpoints/SHA256SUMS.txt` for file checksums.

## Station training

The archived model training code expects prepared station CSVs. It reads the deposited retained segments and station splits. Put the daily site CSVs in `inputs/station_pool/`, matching the `File` basenames in `data/splits/main_segments.csv`, or set `NSMAR_POOL_DIR` to the corresponding directory.

```sh
python train_tc_nsmar_fg_on_stable_v1_light_split.py
python Spatial_block_validation/scripts/run_spatial_validation.py --fold F1_NA_West
```

The first command writes to `work/nsmar_training/`, unless `NSMAR_TRAIN_OUTPUT` is set. The original site partition has 449 training, 96 validation and 97 test sites. The geographic analysis uses preassigned roles and fits preprocessing on the active training partition. Some archived segments could not be loaded in the geographic analysis, so the active station totals can differ from the full assignment list. The geographic fold table and the matched-record comparison in `results/` summarize different evaluation supports.

The separate depth benchmark training entry point is:

```sh
python stage5_depth_matched_station_benchmark/train_depth_matched_model.py --model tc --surface-source smap --seed 42 --root inputs/deep_profile
```

It requires the depth benchmark's prepared station CSVs and its corresponding segment report under `02_reports/`. The deposited `deep_profile_segments.csv` records the retained sequence identifiers and dates. The target is thickness-weighted 0–100 cm root-zone relative saturation. Supplementary Fig. S1 uses the same trained N-SMAR-PINN checkpoint and evaluation records across all initial states. The first 30 days are omitted from scoring.

## Gridded inference

The gridded scripts use the primary checkpoint. For a prepared annual NPZ and station static-feature reference CSV, run:

```sh
python -m stage4_gridded_tc_nsmar_smap_l4.run_gridded_transfer --model tc --input-npz inputs/conus_2017.npz --station-static-reference inputs/station_static.csv --out work/conus_2017.npz --device cpu --skip-parameters
```

The package also includes separate Earth Engine exports for SMAP L4, ERA5-Land and the static grid, GeoTIFF-to-NPZ converters, and the model input builder. Invoke each script as a module with `--help` for its options. The annual retrieval uses the SMAP L4 root-zone initial state and subsequently propagates the recurrence with surface wetness and environmental drivers. See [data_sources.md](data_sources.md) for the product bands and original collections.

## Evaluation tables

- `fig6_geographic_fold_metrics.csv`: pooled held-out station-day metrics for each of the five geographic folds.
- `section4_2_matched_split_metrics.csv`: comparison on common evaluation records.
- `fig8_deep_profile_pooled_metrics.csv`: five model/product results over 34,526 common station-days from 26 held-out sites.
- `fig_s1_initialization_pooled_metrics.csv`: same 26 sites and days under three initialization strategies.

Errors and signed bias are in dimensionless relative saturation. The repository provides a self-contained inference example and selected tables for verification. Rebuilding all station inputs from the raw provider archives and regenerating all manuscript figures requires data preparation and ancillary workflows beyond the included example.
