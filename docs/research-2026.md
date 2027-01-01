# ParaFigure research notes (2026)

Date: 2027-01-01. Branch: `dev`. Scope: investigation and documentation only. No production code changes.

This repo’s “HPO” means **hyperparameter optimization**, not Human Phenotype Ontology.

Bilingual pair: [research-2026.zh-TW.md](research-2026.zh-TW.md). Project overview: [README.md](../README.md), [README.zh-TW.md](../README.zh-TW.md).

## Current state

Flutter web app that draws a parallel-coordinates figure from TSV text (`lib/text2fig.dart`, `lib/painter.dart`) and exports PNG via `dart:html`. `lib/main.dart` hardcodes title, 4 parameter columns, and sort column 6. `lib/data.dart` is an empty string. GitHub language may be reported as C++ because of Flutter desktop scaffolding; the app code is Dart. No `LICENSE`. Platform folders are Flutter scaffolding; no secrets or hardcoded hosts were found there.

## Line-by-line findings (unimplemented)

### Data and parse

- `lib/data.dart:3-5` — `data` is an empty triple-quoted string. The committed app has no rows to plot.
- `lib/text2fig.dart:43` — `widget.resource.split('\n')` on empty data yields `['']`.
- `lib/text2fig.dart:45` — `lines[0].split('\t').sublist(0, widget.numParameter)` then requests 4 header names from a one-field empty header. `sublist` throws `RangeError`.
- `lib/text2fig.dart:52-54` — Rows shorter than the parameter count are skipped silently.
- `lib/text2fig.dart:70-76` — Parameter values are sorted numerically if every value parses as `double`, otherwise lexicographically. Mixed columns fall back without warning.
- `lib/text2fig.dart:81-83` — Rows with fewer columns than `sortColIndex` (6) are skipped.
- `lib/text2fig.dart:86-87` — Uses `cols[i]` for `i < numParameter` after only checking `cols.length < sortColIndex`. Safe only while `sortColIndex >= numParameter`.
- `lib/text2fig.dart:90` — `combinations[double.parse(cols[widget.sortColIndex - 1])] = classes`. The metric `double` is the map key. Duplicate scores overwrite earlier trials. Non-numeric metrics throw.
- `lib/text2fig.dart:93` — Sorts remaining entries by metric. Draw order is score order, not input order.
- `lib/main.dart:24-27` — Title, `numParameter: 4`, and `sortColIndex: 6` are hardcoded. `numLayer` stays at the default `0` (`text2fig.dart:26`).

### Painter

- `lib/painter.dart:81` — `paramNameInterval = verticalInterval / (paramNames.length - 1)`. A constant column (`length == 1`) divides by zero. An empty parameter list divides by `-1`.
- `lib/painter.dart:137-142` — Same `numArgs - 1` division when placing polyline vertices.
- `lib/painter.dart:126` — `cutoffIndex = combinations.length / numLayer`. With default `numLayer == 0` this is unused because of the `cutoffLayer == 0` branch, but a caller who sets `numLayer` still depends on it.
- `lib/painter.dart:153-154` — Opacity uses `index / combinations.length` when `numLayer == 0`. Empty `combinations` divides by zero (`Infinity` opacity). Opacity encodes rank, not the metric value.
- `lib/painter.dart:149-157` — `drawPoints(PointMode.polygon, ...)` with `PaintingStyle.fill` is an unusual combination; fill does not fill the polygon interior as a path would.
- `lib/painter.dart:154` — `withOpacity` is the older colour API.
- `lib/painter.dart:164` — `shouldRepaint` is always `false`, so a later data change would not redraw.
- `lib/painter.dart:27-29` — Border is white on the default white scaffold, so it is invisible.

### Export, tests, metadata, license

- `lib/text2fig.dart:3` — `import 'dart:html' as html` makes the app web-only. Desktop/mobile builds fail at compile time.
- `lib/text2fig.dart:125-141` — PNG export catches errors and only `debugPrint`s them. Failed `toByteData` would throw on `byteData!`.
- `lib/text2fig.dart:117-118` — Save button does not disable while export is running.
- `test/widget_test.dart:14-28` — Leftover counter smoke test. It does not match this app. `pumpWidget(FigHPO())` also hits the empty-data parse path.
- `pubspec.yaml:3` — Description is still `A new Flutter project.`
- `web/index.html:21` and `web/manifest.json:8` — Same placeholder description.
- `android/app/src/main/AndroidManifest.xml` — Template label `parafig`. No secrets.
- No file picker, no axis reorder, no hover labels.
- No `LICENSE` file. Do not invent one in this pass.
- `ios/Runner/Assets.xcassets/LaunchImage.imageset/README.md` is the Flutter launch-asset template (English only). No Simplified Chinese.

## Newer methods / libraries

- Parallel coordinates remain the standard HPO plot: [Optuna `plot_parallel_coordinate`](https://optuna.readthedocs.io/en/stable/reference/visualization/generated/optuna.visualization.plot_parallel_coordinate.html), [Optuna visualization tutorial](https://optuna.readthedocs.io/en/stable/tutorial/10_key_features/005_visualization.html), [W&B parallel coordinates](https://docs.wandb.ai/guides/app/features/panels/parallel-coordinates/).
- Hyperparameter importance: [Hutter et al., ICML 2014, fANOVA](https://proceedings.mlr.press/v32/hutter14.html); [fanova](https://automl.github.io/fanova/); [W&B parameter importance](https://docs.wandb.ai/guides/app/features/panels/parameter-importance/).
- Conditional / multi-objective PCP: [OptunaHub extended PCP](https://hub.optuna.org/visualization/extended_pcp/).

## Candidate next experiments (CPU)

1. Put a small real TSV (≤50 rows) into a local fixture and list parse failures. Do not commit private sweep logs.
2. Recreate the same table with Optuna or Matplotlib PCP and compare readability.
3. If more than ~6 parameters, rank axes with fANOVA before plotting.

## Risks

- Empty sample data makes the public demo look broken.
- Rebuilding a general HPO dashboard duplicates Optuna/W&B.
- Duplicate metric keys silently drop trials.

## What not to do yet

Do not restyle, add a backend, patch production Dart on this research pass, or merge notes to `main`. Do not treat this as a Human Phenotype Ontology tool.
