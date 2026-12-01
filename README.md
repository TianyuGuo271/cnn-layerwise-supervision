# Layerwise Supervision Gains in CNNs

DSAA 2012 Deep Learning course project by Tianyu Guo. The experiments compare
trained and randomly initialized CNNs on CIFAR-10 using linear probes. They
test how feature dimension, network initialization, and probe settings affect
the observed change in decodability across blocks.

## Files

| File | Contents |
| --- | --- |
| [Colab notebook](Colab_experiments_core_extensions_narrow_full_GAP.ipynb) | Main PCA/RP experiments, probe sensitivity checks, narrow CNN, and full-width GAP |
| [results/original.csv](results/original.csv) | 1,050 original-width result rows |
| [results/narrow.csv](results/narrow.csv) | 30 narrow-width PCA-64 result rows |
| [results/gap.csv](results/gap.csv) | 20 original-width GAP result rows |

The CSV files preserve the raw result records from the experiment archives.
Accuracies are fractions. For random projection, average the projection repeats
within each CNN seed before computing paired contrasts or cross-seed summaries.
The GAP records also occur in the original-width archive and are included here once.

## Run in Google Colab

1. Open the notebook in Colab, select a GPU runtime, and mount Google Drive.
   Set `BASELINE_ROOT` to a writable Drive location.
2. Run all cells with `STAGE = 'core'` and `MODE = 'full'`. This stage trains
   five original-width CNNs, runs the core PCA-64 probes, and then runs GAP using
   the original-width checkpoints and split indices.
3. Run all cells again with `STAGE = 'extensions'`, then with `STAGE = 'narrow'`.
   Use the same baseline root so the notebook can find the saved checkpoints and
   split indices. The narrow stage uses a separate output directory.

The archived CSV files can be inspected without running the notebook.
Model checkpoints, intermediate caches, and training logs are stored by the
notebook when it runs and are separate from the archived CSVs here.
