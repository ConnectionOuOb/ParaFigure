# ParaFigure

把超參數最佳化（HPO）結果畫成高解析平行座標圖的產生器。這裡的 HPO 指 hyperparameter optimization，不是 Human Phenotype Ontology。

English: [README.md](README.md)

研究筆記與 2026 逐行稽核（只做調查，不改正式程式）：

- English: [docs/research-2026.md](docs/research-2026.md)
- 繁體中文: [docs/research-2026.zh-TW.md](docs/research-2026.zh-TW.md)

## 下載

```bash
git clone https://github.com/ConnectionOuOb/ParaFigure.git
cd ParaFigure
git checkout dev
```

日常研究在 `dev`。請勿把 `main` 當成研究分支。

## 使用方式

1. 安裝 Flutter SDK（Android Studio 非必要）。
2. 在 Chrome 執行：

```bash
flutter pub get
flutter run -d chrome
```

目前提交的 `lib/data.dart` 範例表是空的，因此簽入狀態畫不出圖。匯出使用 `dart:html`，只能在網頁運作。

`lib/main.dart` 寫死標題 `NCBI BLAST blastp Speed`、4 個參數欄、排序欄 6。

## 授權

沒有 `LICENSE` 檔。重用條件不明。本 README 不自行補授權。
