Last updated: 2026-12-12

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成します。
- 生成されたページに各リポジトリの概要やバッジ、SEO最適化された情報を付与し、検索エンジンのクロール性を向上させます。
- 各リポジトリの `generated-docs/project-overview.md` から3行のプロジェクト説明を自動取得・統合して表示します。

## 技術スタック
- フロントエンド: [該当なしのため省略]
- 音楽・オーディオ: [該当なしのため省略]
- 開発ツール: [Ruff (コードスタイルチェック・自動修正), Git / GitHub Pages (ホスティング・バージョン管理)]
- テスト: [Pytest (Python用テストフレームワーク)]
- ビルドツール: [Jekyll (静的サイトジェネレーター / Markdown処理)]
- 言語機能: [Python 3 (スクリプトおよびジェネレーターの実装言語), YAML / JSON (設定ファイル・データ定義)]
- 自動化・CI/CD: [GitHub Actions (リポジトリ自動化・ワークフロー管理)]
- 開発標準: [EditorConfig (コードフォーマットの統一), 各種設定ファイル (`pytest.ini`, `ruff.toml` 等による品質維持)]

## ファイル階層ツリー
```
.
├── .editorconfig
├── .github_automation/
│   └── check_large_files/
│       ├── README.md
│       ├── check-large-files.toml
│       └── scripts/
│           └── check_large_files.py
├── .gitignore
├── LICENSE
├── README.md
├── _config.yml
├── assets/
│   ├── favicon-16x16.png
│   ├── favicon-192x192.png
│   ├── favicon-32x32.png
│   └── favicon-512x512.png
├── debug_project_overview.py
├── generated-docs/
├── googled947dc864c270e07.html
├── index.md
├── issue-notes/
│   └── 22.md
├── manifest.json
├── pytest.ini
├── requirements-dev.txt
├── requirements.txt
├── robots.txt
├── ruff.toml
├── src/
│   └── generate_repo_list/
│       ├── __init__.py
│       ├── badge_generator.py
│       ├── config.yml
│       ├── config_manager.py
│       ├── date_formatter.py
│       ├── generate_repo_list.py
│       ├── json_ld_template.json
│       ├── language_info.py
│       ├── markdown_generator.py
│       ├── project_overview_fetcher.py
│       ├── readme_badge_extractor.py
│       ├── repository_processor.py
│       ├── seo_template.yml
│       ├── statistics_calculator.py
│       ├── strings.yml
│       ├── template_processor.py
│       └── url_utils.py
├── test_project_overview.py
└── tests/
    ├── conftest.py
    ├── test_badge_generator_integration.py
    ├── test_check_large_files.py
    ├── test_config.py
    ├── test_date_formatter.py
    ├── test_environment.py
    ├── test_integration.py
    ├── test_markdown_generator.py
    ├── test_project_overview_fetcher.py
    ├── test_readme_badge_extractor.py
    └── test_repository_processor.py
```

## ファイル詳細説明
- **`.editorconfig`**: エディター間でコードスタイル（インデントや文字コードなど）を統一するための設定ファイル。
- **`.github_automation/`**: リポジトリ管理を自動化するためのスクリプトやツール群を格納するディレクトリ。
- **`README.md`**: プロジェクトの概要、利用方法、背景などを記したドキュメント。
- **`_config.yml`**: Jekyllサイト全体の設定ファイル。
- **`assets/`**: ファビコンなどの静的アセット画像を格納するディレクトリ。
- **`debug_project_overview.py`**: プロジェクト概要取得機能をデバッグ・検証するためのスクリプト。
- **`generated-docs/`**: 自動生成されたドキュメント類を格納するディレクトリ。
- **`googled947dc864c270e07.html`**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **`index.md`**: 生成されたリポジトリ一覧が出力されるメインのマークダウンファイル（Jekyll用）。
- **`issue-notes/`**: 開発時のIssueに関するメモやノートを格納するディレクトリ。
- **`manifest.json`**: Webアプリマニフェストファイル。
- **`pytest.ini`**: Pytestの実行環境・オプションを設定するファイル。
- **`requirements.txt`**: 本番環境で必要なPythonパッケージの依存関係リスト。
- **`requirements-dev.txt`**: 開発およびテスト環境で必要なPythonパッケージの依存関係リスト。
- **`robots.txt`**: 検索エンジンクローラー向けのアクセス制御ファイル。
- **`ruff.toml`**: 高速なLinter/FormatterであるRuffの設定ファイル。
- **`src/generate_repo_list/`**: リポジトリ一覧自動生成システムのコアロジックを格納するパッケージディレクトリ。
- **`src/generate_repo_list/generate_repo_list.py`**: GitHub APIからのデータ取得と一覧生成のエントリーポイントとなるメインスクリプト。
- **`src/generate_repo_list/project_overview_fetcher.py`**: 各リポジトリの概要ファイルをフェッチし、3行説明を抽出するモジュール。
- **`src/generate_repo_list/markdown_generator.py`**: 取得したリポジトリ情報からSEO最適化されたマークダウンを生成するモジュール。
- **`src/generate_repo_list/config_manager.py`**: 設定ファイル（`config.yml`）の読み込みと管理を行うモジュール。
- **`src/generate_repo_list/repository_processor.py`**: リポジトリ情報のフィルタリングや加工処理を行うモジュール。
- **`tests/`**: システムの各機能を検証するためのテストコード群を格納するディレクトリ。

## 関数詳細説明
- 情報源のソースコード内に明示的な関数単位の詳細な定義シグネチャ（引数・戻り値の型定義など）が提供されていないため、関数詳細説明は省略します。

## 関数呼び出し階層ツリー
```
（ソースコードからの詳細な関数呼び出し関係の抽出情報が存在しないため、ツリーの生成を省略します）
```

---
Generated at: 2026-12-12 07:08:14 JST
