# ParaFigure 研究筆記（2026）

日期：2026-12-31。分支：`dev`。範圍：只做調查，不改正式程式。

本倉庫的「HPO」指**超參數最佳化**（hyperparameter optimization），不是 Human Phenotype Ontology。

## 目前狀態

Flutter 網頁程式，把 TSV 文字畫成平行座標圖（`lib/text2fig.dart`、`lib/painter.dart`），並用 `dart:html` 匯出 PNG。`lib/main.dart` 寫死標題、4 個參數欄、排序欄 6。`lib/data.dart` 是空字串。GitHub 語言顯示為 C++，是因為 Flutter 桌面樣板；應用程式碼是 Dart。沒有 LICENSE。最後推送：2024-10-01。

## 發現（尚未修正）

- `data` 為空時 `lines[0]` 會丟例外，目前提交的程式畫不出圖。
- 參數軸間距除以 `paramNames.length - 1`；若某欄只有一個值會崩潰。
- `combinations` 以指標 `double` 當鍵；分數重複會覆蓋試驗。
- `sortColIndex` 以 `cols[widget.sortColIndex - 1]` 取值，除了 `cols.length` 外沒有完整邊界檢查。
- 匯出只能在網頁（`dart:html`）。透明度表示名次，不是指標數值。
- 沒有選檔、沒有軸排序、沒有懸停標籤。

## 較新方法／函式庫

- 平行座標仍是 HPO 標準圖：[Optuna `plot_parallel_coordinate`](https://optuna.readthedocs.io/en/stable/reference/visualization/generated/optuna.visualization.plot_parallel_coordinate.html)、[Optuna 視覺化教學](https://optuna.readthedocs.io/en/stable/tutorial/10_key_features/005_visualization.html)、[W&B parallel coordinates](https://docs.wandb.ai/guides/app/features/panels/parallel-coordinates/)。
- 超參數重要性：[Hutter et al., ICML 2014, fANOVA](https://proceedings.mlr.press/v32/hutter14.html)；[fanova](https://automl.github.io/fanova/)；[W&B parameter importance](https://docs.wandb.ai/guides/app/features/panels/parameter-importance/)。
- 條件參數／多目標 PCP：[OptunaHub extended PCP](https://hub.optuna.org/visualization/extended_pcp/)。

## 候選下一步實驗（CPU）

1. 用很小的真實 TSV（≤50 列）當本機 fixture，列出解析失敗。不要提交私人 sweep 紀錄。
2. 用 Optuna 或 Matplotlib PCP 重畫同一張表，比較可讀性。
3. 若參數超過約 6 個，先用 fANOVA 排序再畫。

## 風險

- 重做通用 HPO 儀表板會與 Optuna／W&B 重複。
- 範例資料是空的，公開示範會看起來壞掉。

## 暫時不要做

不要重做外觀、不要加後端、不要把筆記合進 `main`。不要把本專案當成 Human Phenotype Ontology 工具。
