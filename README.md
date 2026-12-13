# N-SMAR-PINN

Code accompanying *A physics-informed nonlinear SMAR framework for spatially transferable root-zone soil moisture retrieval*.

## Download and run

Download [N-SMAR-PINN-reproducibility-v0.1.zip](N-SMAR-PINN-reproducibility-v0.1.zip) and extract it. From the extracted `N-SMAR-PINN/` directory, run the following with Python 3.12:

```sh
python -m pip install -r requirements.txt
python -m examples.infer_synthetic
```

The CPU example uses archived N-SMAR-PINN weights with synthetic daily inputs. It needs no data downloads and is intended to demonstrate the model interface.

The archive contains the N-SMAR recurrence and parameter network, training and gridded inference scripts, model weights and their feature scalers, station and segment assignments, and selected evaluation tables. It distinguishes the primary 10–60 cm retrieval from the separately trained 0–100 cm benchmark and provides checkpoints for the geographic folds.

See [data_sources.md](data_sources.md) for original data providers and product identifiers, and [workflows.md](workflows.md) for the available commands and required inputs. The files and directories referenced by those guides are inside the archive.

This first version focuses on the model and materials needed to inspect the study's main evaluation designs. Obtain third-party input data from the original providers. The complete CONUS raster archive and some auxiliary routines for regenerating manuscript analyses and figures are outside the current package. Additional workflows and documentation will be added in future updates.
