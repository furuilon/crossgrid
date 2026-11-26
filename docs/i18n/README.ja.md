# CrossGrid

[English](../../README.md) · [简体中文](../../README.zh-CN.md) · [コントリビューション](../../CONTRIBUTING.md)

Python プロジェクトが対応を宣言している OS と、GitHub Actions のテスト用ランナーを照らし合わせます。OS によるテストのスキップ条件や、特定の OS に依存する API など、確認が必要なソース上の箇所も報告します。

## インストール

Python 3.11 以上が必要です。CrossGrid のソースディレクトリで実行すると、依存する PyYAML もインストールされます。

```console
python -m pip install .
crossgrid --version
```

## プロジェクトを調べる

対象の Python プロジェクトのルートディレクトリで実行します。

```console
crossgrid . --html crossgrid.html --json crossgrid.json --sarif crossgrid.sarif
```

対応 OS の宣言がない場合は、たとえば `crossgrid . --platform windows --platform linux` と指定できます。出力先にはそれぞれ異なるパスを使います。既存ファイルは既定で上書きされないので、再実行時は別のファイル名を選べます。共有前にはファイル名や検出理由に公開できない情報がないか確認してください。

- `0`：`--fail-on` のしきい値に達する指摘はありません。
- `1`：しきい値に達する指摘があります。既定値は `error` で、`warning` や `review` に変更できます。
- `2`：入力の読み取りやレポートの書き込みでエラーが発生しました。

解析の対象はファイルです。プロジェクトのコードや GitHub Actions は起動しません。ランナーを特定できても、テストが通ったことを示すわけではありません。複雑なマトリックス式や再利用可能なワークフローは解析できない場合があります。テスト結果は対象 OS 上で確認してください。

ライセンスは [MIT](../../LICENSE) です。
