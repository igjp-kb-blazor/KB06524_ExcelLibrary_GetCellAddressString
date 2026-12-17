# [Excel ライブラリ] 特定のセルのアドレスをA1形式で取得する。

Ignite UI for Blazor の Excel ライブラリ (`IgniteUI.Blazor.Documents.Excel`) で、特定のセルのアドレスを A1 形式の文字列として取得するサンプルです。
静的メソッド `WorksheetCell.GetCellAddressString` に、行 (`WorksheetRow`)、列のインデックス、参照形式 (`CellReferenceMode.A1`) などを渡すと、アドレスの文字列が返ります。
このサンプルは、新しいワークブックの 0 行 0 列のセルのアドレスを取得して、画面に表示します (結果は "A1")。

詳しい解説は、KB 記事「[[Excel ライブラリ] 特定のセルのアドレスをA1形式で取得する。](https://kb.jp.infragistics.com/?p=6524)」を参照してください。

## ポイント

- [App.razor](App.razor): `WorksheetCell.GetCellAddressString(worksheet.Rows[0], 0, CellReferenceMode.A1, false, true, true)` を呼び出して、結果を表示しています。

## 実行方法

.NET SDK が必要です (`KB6524-SampleApp1.csproj` のターゲットフレームワークは net11.0)。以下のコマンドで実行できます。

```powershell
dotnet run
```

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
