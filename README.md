# ParaFigure

High-resolution parallel-coordinates figure generator for hyperparameter optimisation (HPO) results. Here HPO means hyperparameter optimization, not Human Phenotype Ontology.

繁體中文： [README.zh-TW.md](README.zh-TW.md)

Research notes and the 2026 line-by-line audit (investigation only; production code is unchanged):

- English: [docs/research-2026.md](docs/research-2026.md)
- 繁體中文: [docs/research-2026.zh-TW.md](docs/research-2026.zh-TW.md)

## Download

```bash
git clone https://github.com/ConnectionOuOb/ParaFigure.git
cd ParaFigure
git checkout dev
```

Daily research work lives on `dev`. Do not treat `main` as the research branch.

## Usage

1. Install the Flutter SDK (Android Studio is optional).
2. Run on Chrome:

```bash
flutter pub get
flutter run -d chrome
```

The committed sample table in `lib/data.dart` is empty, so the app as checked in cannot draw a figure. Export uses `dart:html` and works only on web.

`lib/main.dart` hardcodes the title `NCBI BLAST blastp Speed`, four parameter columns, and sort column 6.

## License

No `LICENSE` file is present. Reuse terms are undefined. This README does not invent a license.
