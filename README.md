# Codeer.LowCode.Bindings.Blazor-ApexCharts

[Elaphos](https://www.nuget.org/packages/Codeer.LowCode.Blazor) (NuGet: `Codeer.LowCode.Blazor`) に [Blazor-ApexCharts](https://github.com/joadan/Blazor-ApexCharts) ベースのチャートコンポーネントを追加するライブラリです。
モジュール上のフィールドを系列として束ね、`SearchCondition` で取得した子モジュールデータをそのままチャートにバインドできます。

- ライセンス: MIT
- 対象フレームワーク: .NET 8 (Designer は `net8.0-windows`)
- NuGet:
  - [`Codeer.LowCode.Bindings.Blazor-ApexCharts`](https://www.nuget.org/packages/Codeer.LowCode.Bindings.Blazor-ApexCharts)
  - [`Codeer.LowCode.Bindings.Blazor-ApexCharts.Designer`](https://www.nuget.org/packages/Codeer.LowCode.Bindings.Blazor-ApexCharts.Designer)
  - [`Codeer.LowCode.Bindings.Blazor-ApexCharts.SeleniumDrivers`](https://www.nuget.org/packages/Codeer.LowCode.Bindings.Blazor-ApexCharts.SeleniumDrivers) (UI テスト用)

## 目次

- [インストール](#インストール)
- [使用方法](#使用方法)
- [カスタムコントロール](#カスタムコントロール)
- [スクリプト API](#スクリプト-api)
- [Selenium ドライバ](#selenium-ドライバ)
- [Example](#example)

## インストール

### 1. パッケージのインストール

LowCodeApp 側の各プロジェクトに、用途別に NuGet からパッケージをインストールしてください。

| プロジェクト | パッケージ |
| --- | --- |
| `LowCodeApp.Client.Shared` | `Codeer.LowCode.Bindings.Blazor-ApexCharts` |
| `LowCodeApp.Server` | `Codeer.LowCode.Bindings.Blazor-ApexCharts` |
| `LowCodeApp.Designer` | `Codeer.LowCode.Bindings.Blazor-ApexCharts.Designer` |
| Selenium のテストプロジェクト (使う場合のみ) | `Codeer.LowCode.Bindings.Blazor-ApexCharts.SeleniumDrivers` |

### 2. 初期化コードの追加

以下の3か所に初期化コードを追加します。

#### LowCodeApp.Client.Shared

`Services/AppInfoService.cs` の `AppInfoService` コンストラクタに以下を追加します。
`ApexChartField` で使用するスクリプト型 (`AnnotationAxis` / `ChartAnnotation`) を登録します。

```csharp
ApexChartsClientInitializer.Initialize(this);
```

#### LowCodeApp.Server

`Program.cs` に以下を追加します。アセンブリのロードのみを行います。

```csharp
ApexChartsServerInitializer.Initialize();
```

#### LowCodeApp.Designer

`App.xaml.cs` の起動処理に以下を追加します。
スクリプト型登録に加え、`ChartSeries` プロパティの編集ダイアログ (WPF UserControl) を Designer に登録します。
Claude Code でデザインを作るときに読まれるフィールドの説明 (Designer パッケージに埋め込み) もここで登録されます。

```csharp
ApexChartsDesignerInitializer.Initialize(BlazorRuntime);
```

> `BlazorRuntime` を渡さない `Initialize()` 単体オーバーロードは Obsolete です。引数ありの方を使ってください。スコープ付き CSS の読み込みに必要です。

## 使用方法

Designer のフィールド追加メニューから、用途に応じて次の3種のフィールドを配置できます。

1. データ取得元の `Module` を `SearchCondition.ModuleName` で指定
2. X軸のカテゴリにする `CategoryField` (必要に応じて `CategoryFormat`) を指定
3. `Series` (横棒チャート / 通常チャート) または `SeriesField` (Donut/Pie/PolarArea) で値となる数値フィールドを指定
4. ラジアルチャートは `SeriesType` を `Donut` / `Pie` / `PolarArea` のいずれかに設定 (既定の `Bar` のままだと縦棒で描画されます)
5. チャートは配置したセルの高さいっぱいに描画されるので、行に十分な高さを設定

Designer 上のプロパティ名・フィールド名は日本語で表示されます (「チャート」「横棒チャート」「ラジアルチャート」など)。対応は各ページのプロパティ表を参照してください。

`SearchCondition.ModuleName` が未設定の場合、デザインモードでは "ModuleName is not set" バナーが表示されます。

## カスタムコントロール

このライブラリでは次の3種類のフィールドが提供されます。詳細は各ページを参照してください。

| フィールド | 用途 | 詳細 |
| --- | --- | --- |
| `ApexChartFieldDesign` | Bar / Line / Area / Heatmap / Scatter などの一般的なチャート (複数系列・型混在可) | [docs/ApexChart.md](docs/ApexChart.md) |
| `ApexHBarChartFieldDesign` | 横棒 (Horizontal Bar) チャート | [docs/ApexHBarChart.md](docs/ApexHBarChart.md) |
| `ApexRadialChartFieldDesign` | Donut / Pie / PolarArea | [docs/ApexRadialChart.md](docs/ApexRadialChart.md) |

行をまとめて数えるグラフ (月別の売上・状態別の件数・担当ごとの合計の上位など) には、DB 側で集計する集計チャート 3 種を使います。集計用の QueryField モジュールは要りません。

| フィールド | 用途 | 詳細 |
| --- | --- | --- |
| `ApexAggregateChartFieldDesign` | 集計チャート (棒 / 折れ線 / 面 / ヒートマップ。系列を項目の値で分けられる) | [docs/ApexAggregateChart.md](docs/ApexAggregateChart.md) |
| `ApexAggregateHBarChartFieldDesign` | 集計横棒チャート (ランキング向き) | 同上 |
| `ApexAggregateRadialChartFieldDesign` | 集計円チャート (円 / ドーナツ / ポーラー) | 同上 |

`CanCustomize` をオンにすると、利用者が画面の「集計のカスタマイズ」ボタンで集計を自分用に変えられます (ブラウザに保存)。

集計チャートには `Codeer.LowCode.Blazor` 1.3.39 以降と、アプリ (ホスト) 側の集計 API の結線が必要です (1.3.39 以降のテンプレートで作ったアプリは結線済み。それより前のアプリは [集計 API の結線](https://github.com/Codeer-Software/Codeer.LowCode.Blazor.Manual/blob/main/JP/user_code/aggregate_api.md) を参照)。

3種に共通するプロパティ (`SearchCondition` / `DisplayName` / `CategoryField` / `CategoryFormat` / `SeriesFractionDigits` / `ShowLegend`) は [docs/ApexChart.md](docs/ApexChart.md#共通プロパティ) にまとめています。

## スクリプト API

`ApexChartField` (3種のフィールドはすべてこの実装) はスクリプトから操作できます。
リロード・追加検索条件・アノテーション（基準線）を扱えます。

詳細は [docs/Scripting.md](docs/Scripting.md) を参照してください。

簡単な例:

```csharp
void DetailLayoutDesign_OnAfterInitialization()
{
    var a = new ChartAnnotation();
    a.Axis = AnnotationAxis.X;
    a.Value = 300;
    a.Color = "#ff0000";
    a.Label = "threshold";
    a.IsDashed = true;
    ApexChart5.AddAnnotation("threshold", a);
}
```

## Selenium ドライバ

`Codeer.LowCode.Bindings.Blazor-ApexCharts.SeleniumDrivers` は、3 種のチャートを Selenium の UI テストから読むためのドライバです。
`Codeer.LowCode.Blazor.SeleniumDrivers` と組み合わせて使います。

| フィールド | ドライバ |
| --- | --- |
| `ApexChartFieldDesign` | `ApexChartFieldDriver` |
| `ApexHBarChartFieldDesign` | `ApexHBarChartFieldDriver` |
| `ApexRadialChartFieldDesign` | `ApexRadialChartFieldDriver` |

集計チャート 3 種も描画は同じなので、同じ形のドライバ (`ApexChartFieldDriver` / `ApexHBarChartFieldDriver` / `ApexRadialChartFieldDriver`) で読めます。

他のフィールドのドライバと同じく、`ElementFinder` から暗黙変換で取得できます。主なメンバー:

| メンバー | 内容 |
| --- | --- |
| `IsRendered` / `Canvas` | 描画済みか / チャートの描画領域 |
| `Title` | `DisplayName` (チャートのタイトル)。未設定なら空文字 |
| `HasLegend` / `Legend` / `LegendTexts` | 凡例の有無 / 凡例の項目 (`Text` / `SeriesName` / `IsCollapsed` / `Click()`) / 凡例の文言 |
| `Series` | 描画された系列 (`Name` / `PointCount` / `Points` / `Values`)。系列名の空白は ApexCharts により `x` に置き換えられます |
| `TotalPointCount` | 全系列のデータ点の合計 (円系は 1 スライス = 1 系列) |
| `XAxisLabels` / `YAxisLabels` | 軸ラベルの文言 |
| `AnnotationLabels` | アノテーション (基準線) のラベル文言 |

## Example

`Example/` 配下に、各チャート種を一通り配置した動作確認用 LowCode アプリが含まれています。

- `Example/DesignData/App/Modules/Chart.mod.json` — 各チャート種の `DesignData` サンプル
- `Example/DesignData/App/Modules/Chart.mod.cs` — `AddAnnotation` を用いたスクリプト例
- `Example/DesignData/apexchart_sample_v2.db` — 動作用 SQLite サンプル (`C:\Codeer.LowCode.Blazor.Local\Data` に置きます)

ホスト (`LowCodeApp.Server` ほか) は Codeer.LowCode.Blazor.Starter の Cookie 認証のテンプレートと同じもので、このリポジトリのライブラリをプロジェクト参照しています。
ソリューションを開き、`LowCodeApp.Designer` または `LowCodeApp.Server` を起動して挙動を確認できます (ログインは admin / admin)。
