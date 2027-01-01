# ParaFigure 研究筆記（2026）

日期：2027-01-01。分支：`dev`。範圍：只做調查與文件，不改正式程式。

本倉庫的「HPO」指**超參數最佳化**（hyperparameter optimization），不是 Human Phenotype Ontology。

雙語對照：[research-2026.md](research-2026.md)。專案說明：[README.md](../README.md)、[README.zh-TW.md](../README.zh-TW.md)。

## 目前狀態

Flutter 網頁程式，把 TSV 文字畫成平行座標圖（`lib/text2fig.dart`、`lib/painter.dart`），並用 `dart:html` 匯出 PNG。`lib/main.dart` 寫死標題、4 個參數欄、排序欄 6。`lib/data.dart` 是空字串。GitHub 語言可能顯示為 C++，是因為 Flutter 桌面樣板；應用程式碼是 Dart。沒有 `LICENSE`。平台資料夾是 Flutter 樣板，沒有找到密鑰或寫死主機。

## 逐行發現（尚未修正）

### 資料與解析

- `lib/data.dart:3-5` — `data` 是空的三引號字串。目前提交的程式沒有可畫的列。
- `lib/text2fig.dart:43` — 空資料 `split('\n')` 得到 `['']`。
- `lib/text2fig.dart:45` — `lines[0].split('\t').sublist(0, widget.numParameter)` 向只有一欄的空表頭要 4 個名稱。`sublist` 會丟 `RangeError`。
- `lib/text2fig.dart:52-54` — 欄數少於參數個數的列被默默跳過。
- `lib/text2fig.dart:70-76` — 若該欄每個值都能解析成 `double` 就數值排序，否則字典序。混合欄會無警告地退回字串排序。
- `lib/text2fig.dart:81-83` — 欄數少於 `sortColIndex`（6）的列會跳過。
- `lib/text2fig.dart:86-87` — 只檢查 `cols.length < sortColIndex`，之後用 `cols[i]`（`i < numParameter`）。只有在 `sortColIndex >= numParameter` 時才安全。
- `lib/text2fig.dart:90` — `combinations[double.parse(cols[widget.sortColIndex - 1])] = classes`。指標 `double` 當 map 鍵。分數重複會覆蓋先前試驗。非數值指標會丟例外。
- `lib/text2fig.dart:93` — 依指標排序。繪製順序是分數順序，不是輸入順序。
- `lib/main.dart:24-27` — 標題、`numParameter: 4`、`sortColIndex: 6` 都寫死。`numLayer` 維持預設 `0`（`text2fig.dart:26`）。

### 繪圖

- `lib/painter.dart:81` — `paramNameInterval = verticalInterval / (paramNames.length - 1)`。常數欄（`length == 1`）會除以零。空參數清單會除以 `-1`。
- `lib/painter.dart:137-142` — 放置折線頂點時同樣除以 `numArgs - 1`。
- `lib/painter.dart:126` — `cutoffIndex = combinations.length / numLayer`。預設 `numLayer == 0` 時走 `cutoffLayer == 0` 分支所以用不到，但若呼叫端設定 `numLayer` 仍依賴它。
- `lib/painter.dart:153-154` — `numLayer == 0` 時透明度用 `index / combinations.length`。空的 `combinations` 會除以零（透明度變成 `Infinity`）。透明度表示名次，不是指標數值。
- `lib/painter.dart:149-157` — `drawPoints(PointMode.polygon, ...)` 搭配 `PaintingStyle.fill` 用法不尋常；fill 不會像 path 那樣填滿多邊形內部。
- `lib/painter.dart:154` — `withOpacity` 是舊的顏色 API。
- `lib/painter.dart:164` — `shouldRepaint` 永遠為 `false`，之後若資料改變不會重畫。
- `lib/painter.dart:27-29` — 邊框是白色，畫在預設白色 Scaffold 上看不見。

### 匯出、測試、中繼資料、授權

- `lib/text2fig.dart:3` — `import 'dart:html' as html` 讓程式只能在網頁跑。桌面／行動建置會在編譯期失敗。
- `lib/text2fig.dart:125-141` — PNG 匯出捕捉錯誤後只 `debugPrint`。`toByteData` 失敗時 `byteData!` 會丟例外。
- `lib/text2fig.dart:117-118` — 匯出進行中不會停用儲存按鈕。
- `test/widget_test.dart:14-28` — 遺留的計數器煙霧測試，與本應用不符。`pumpWidget(FigHPO())` 也會走到空資料解析路徑。
- `pubspec.yaml:3` — 說明仍是 `A new Flutter project.`
- `web/index.html:21` 與 `web/manifest.json:8` — 同樣是樣板說明。
- `android/app/src/main/AndroidManifest.xml` — 樣板標籤 `parafig`。沒有密鑰。
- 沒有選檔、沒有軸排序、沒有懸停標籤。
- 沒有 `LICENSE`。本輪不自行補授權檔。
- `ios/Runner/Assets.xcassets/LaunchImage.imageset/README.md` 是 Flutter 啟動圖樣板（僅英文）。沒有簡體中文。

## 較新方法／函式庫

- 平行座標仍是 HPO 標準圖：[Optuna `plot_parallel_coordinate`](https://optuna.readthedocs.io/en/stable/reference/visualization/generated/optuna.visualization.plot_parallel_coordinate.html)、[Optuna 視覺化教學](https://optuna.readthedocs.io/en/stable/tutorial/10_key_features/005_visualization.html)、[W&B parallel coordinates](https://docs.wandb.ai/guides/app/features/panels/parallel-coordinates/)。
- 超參數重要性：[Hutter et al., ICML 2014, fANOVA](https://proceedings.mlr.press/v32/hutter14.html)；[fanova](https://automl.github.io/fanova/)；[W&B parameter importance](https://docs.wandb.ai/guides/app/features/panels/parameter-importance/)。
- 條件參數／多目標 PCP：[OptunaHub extended PCP](https://hub.optuna.org/visualization/extended_pcp/)。

## 候選下一步實驗（CPU）

1. 用很小的真實 TSV（≤50 列）當本機 fixture，列出解析失敗。不要提交私人 sweep 紀錄。
2. 用 Optuna 或 Matplotlib PCP 重畫同一張表，比較可讀性。
3. 若參數超過約 6 個，先用 fANOVA 排序再畫。

## 風險

- 範例資料是空的，公開示範會看起來壞掉。
- 重做通用 HPO 儀表板會與 Optuna／W&B 重複。
- 指標鍵重複會默默丟掉試驗。

## 暫時不要做

不要重做外觀、不要加後端、本輪研究不要改正式 Dart、不要把筆記合進 `main`。不要把本專案當成 Human Phenotype Ontology 工具。
