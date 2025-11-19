# 為替データ分析ハンズオン

Snowflakeを使用した為替データ分析のハンズオンプロジェクトです。

## 概要

このプロジェクトでは、Snowflakeの公開データセットを使って為替データの分析方法を学びます。
Streamlitを使った可視化やSnowflake Cortex AIを使った分析も含まれています。

## 内容

- **setup.sql**: Snowflakeのデータベース・スキーマ・Git統合の設定
- **fx_handson.ipynb**: 為替データ分析のハンズオン用Jupyter Notebook
- **fx_handson_app.py**: Streamlit in Snowflakeで動作する為替分析ダッシュボード
- **environment.yml**: Snowflakeパッケージの依存関係設定

## 使用方法

### 1. 初期設定

Snowflakeで以下のSQLを実行して環境を準備します：

```sql
-- setup.sqlの内容を実行
```

### 2. Notebookでのハンズオン

Snowflake NotebooksでJupyter Notebookを開き、ハンズオンを進めます。

### 3. Streamlitアプリの起動

Streamlit in Snowflakeでダッシュボードアプリを起動します。

## 機能

### 為替分析システム (fx_handson_app.py)

- 単一通貨ペアの詳細分析
- 複数通貨ペアの比較分析
- テクニカル指標（RSI, MACD, ボリンジャーバンド等）
- AI市場分析（Snowflake Cortex）

## データソース

- **Snowflake Public Data**: FX_RATES_TIMESERIES
- 複数の通貨ペアの為替レート履歴データ

## 必要な環境

- Snowflake アカウント
- Snowflake Notebooks
- Streamlit in Snowflake

## ライセンス

このプロジェクトはハンズオン用の教材です。

