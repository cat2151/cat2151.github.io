Last updated: 2026-12-31

# Project Overview

## プロジェクト概要
- GitHub APIを使用してユーザーのリポジトリ情報を自動取得し、SEO最適化されたJekyllベースのGitHub Pages用リポジトリ一覧ページを生成します。
- 各リポジトリの `project-overview.md` から3行説明を自動取得・集約し、検索エンジンでのインデックス性とLLMの参照効率を向上させます。
- バッジ付与やアクティブ・アーカイブ・フォークによる分類機能を備え、ローカル開発重視でCI/CD不要のシンプルな構成で動作します。

## 技術スタック
- フロントエンド: [該当情報なしのため省略、Jekyll / GitHub Pages による静的HTML表示]
- 音楽・オーディオ: [該当なし]
- 開発ツール: [Python, Ruff (コードスタイル・自動修正), pytest (テスト実行)]
- テスト: [pytest (単体テスト・統合テストフレームワーク)]
- ビルドツール: [Python 標準パッケージ管理 (pip), requirements.txt / requirements-dev.txt]
- 言語機能: [Python 3系 (スクリプト記述、標準ライブラリの活用)]
- 自動化・CI/CD: [該当なし（CI/CD不要のローカル開発重視）]
- 開発標準: [EditorConfig (コードフォーマット統一), Ruff設定 (ruff.toml)]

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
│   ├── __init__.py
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
- **.editorconfig**: エディター間でコードスタイルやインデントなどの基本設定を統一するための設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: リポジトリ内の巨大ファイルを検出・管理するための自動化スクリプト。
- **README.md**: プロジェクトの概要や利用方法、クイックテストの実行手順などを記載したドキュメント。
- **_config.yml**: GitHub Pages（Jekyll）のサイト全体の設定ファイル。
- **debug_project_overview.py**: プロジェクト概要取得機能の動作確認やデバッグを行うためのスクリプト。
- **googled947dc864c270e07.html**: Google Search Consoleのサイト所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧やプロジェクト情報が表示されるメインのマークダウンファイル。
- **pytest.ini**: Pythonのテストフレームワーク `pytest` の動作設定ファイル。
- **requirements.txt**: 本番環境および実行に必要なPythonパッケージの依存関係定義ファイル。
- **requirements-dev.txt**: 開発およびテスト実行に必要なPythonパッケージの依存関係定義ファイル。
- **robots.txt**: 検索エンジンのクローラーに対するアクセス制御ルールを定義するファイル。
- **ruff.toml**: 高速なPython用Linter/FormatterであるRuffの設定ファイル。
- **src/generate_repo_list/generate_repo_list.py**: GitHub APIからの情報取得とリポジトリ一覧生成を統括するメインのエントリポイントスクリプト。
- **src/generate_repo_list/badge_generator.py**: リポジトリのステータスや言語に応じたバッジを生成するモジュール。
- **src/generate_repo_list/config_manager.py**: アプリケーション設定ファイル（config.yml）の読み込みと管理を行うモジュール。
- **src/generate_repo_list/date_formatter.py**: リポジトリの更新日時などの日付フォーマットを整えるモジュール。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関するメタ情報や識別処理を行うモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報や統計データからMarkdown形式のテキストを生成するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリから `generated-docs/project-overview.md` を取得して3行説明を抽出するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEからバッジ情報を抽出するためのモジュール。
- **src/generate_repo_list/repository_processor.py**: 取得したGitHubリポジトリのデータを処理・分類・フィルタリングするモジュール。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリ全体の統計情報（言語の割合や総数など）を計算するモジュール。
- **src/generate_repo_list/template_processor.py**: テンプレートファイルと動的データを組み合わせて文書を構築するモジュール。
- **src/generate_repo_list/url_utils.py**: URLの構築や検証などのユーティリティ関数を提供するモジュール。
- **test_project_overview.py**: プロジェクト概要取得機能に関するテストスクリプト。
- **tests/**: 各種機能の単体テストおよび統合テストを格納するディレクトリ。

## 関数詳細説明
*※提供された情報内において個別の関数シグネチャの詳細な抽出結果が定義されていないため、主要モジュールが担う機能ベースでの詳細説明となります。*
- **リポジトリ情報生成処理 (`generate_repo_list.py`)**: コマンドライン引数（ユーザー名、出力先、制限数など）を解析し、GitHub API経由でリポジトリデータを取得・整形してファイルへ出力する機能。
- **プロジェクト概要取得処理 (`project_overview_fetcher.py`)**: 指定されたリポジトリのドキュメントにアクセスし、設定されたセクション（プロジェクト概要）の3行説明を安全に抽出・キャッシュする機能。
- **Markdown生成処理 (`markdown_generator.py`)**: 収集したリポジトリ一覧、バッジ、統計情報を基に、SEO最適化されたマークダウン文字列を組み立てる機能。

## 関数呼び出し階層ツリー
```
[関数呼び出し階層に関する詳細なコールグラフ情報は未定義のため省略]
```

---
Generated at: 2026-12-31 07:07:53 JST
