# ParaFigure research notes (2026)

Date: 2026-12-31. Branch: `dev`. Scope: investigation only. No production code changes.

This repo’s “HPO” means **hyperparameter optimization**, not Human Phenotype Ontology.

## Current state

Flutter web app that draws a parallel-coordinates figure from TSV text (`lib/text2fig.dart`, `lib/painter.dart`) and exports PNG via `dart:html`. `lib/main.dart` hardcodes title, 4 parameter columns, and sort column 6. `lib/data.dart` is an empty string. GitHub language is reported as C++ because of Flutter desktop scaffolding; the app code is Dart. No LICENSE. Last push: 2024-10-01.

## Findings (unimplemented)

- Empty `data` makes `lines[0]` throw; the committed app cannot draw.
- Parameter axis spacing divides by `paramNames.length - 1`; a constant column crashes.
- `combinations` is keyed by the metric `double`; duplicate scores overwrite trials.
- `sortColIndex` is used as `cols[widget.sortColIndex - 1]` with no bounds check beyond `cols.length`.
- Export is web-only (`dart:html`). Opacity encodes rank, not the metric value.
- No file picker, no axis reordering, no hover labels.

## Newer methods / libraries

- Parallel coordinates remain the standard HPO plot: [Optuna `plot_parallel_coordinate`](https://optuna.readthedocs.io/en/stable/reference/visualization/generated/optuna.visualization.plot_parallel_coordinate.html), [Optuna visualization tutorial](https://optuna.readthedocs.io/en/stable/tutorial/10_key_features/005_visualization.html), [W&B parallel coordinates](https://docs.wandb.ai/guides/app/features/panels/parallel-coordinates/).
- Hyperparameter importance: [Hutter et al., ICML 2014, fANOVA](https://proceedings.mlr.press/v32/hutter14.html); [fanova](https://automl.github.io/fanova/); [W&B parameter importance](https://docs.wandb.ai/guides/app/features/panels/parameter-importance/).
- Conditional / multi-objective PCP: [OptunaHub extended PCP](https://hub.optuna.org/visualization/extended_pcp/).

## Candidate next experiments (CPU)

1. Put a small real TSV (≤50 rows) into a local fixture and list parse failures. Do not commit private sweep logs.
2. Recreate the same table with Optuna or Matplotlib PCP and compare readability.
3. If more than ~6 parameters, rank axes with fANOVA before plotting.

## Risks

- Rebuilding a general HPO dashboard duplicates Optuna/W&B.
- Empty sample data makes the public demo look broken.

## What not to do yet

Do not restyle, add a backend, or merge notes to `main`. Do not treat this as a Human Phenotype Ontology tool.
