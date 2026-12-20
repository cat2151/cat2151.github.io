Last updated: 2026-12-21

# Project Overview

## プロジェクト概要
- GitHub APIを使用してユーザーのリポジトリ情報を自動的に取得し、JekyllベースのGitHub Pages用にSEO最適化されたマークダウン一覧を生成します。
- 各リポジトリの `generated-docs/project-overview.md` から3行のプロジェクト説明を自動取得して一覧に組み込みます。
- 生成されたリポジトリ一覧ページにより、検索エンジンのインデックス登録を促進し、LLM等の外部ツールによるリポジトリ参照を効率化します。

## 技術スタック
- フロントエンド: [該当なし（バックエンドのPythonスクリプトによるマークダウン生成システムのため記述を省略）」
- 音楽・オーディオ: [該当なし]
- 開発ツール: [Ruff (高速なPythonコードチェッカーおよびフォーマッター)]
- テスト: [pytest (Python向けの強力で柔軟なテストフレームワーク)]
- ビルドツール: [Jekyll (GitHub Pages用の静的サイトジェネレーター)]
- 言語機能: [Python (スクリプトのコアロジックおよびテストの実装言語)]
- 自動化・CI/CD: [GitHub Actions (ローカル実行重視の構成のためCI/CD不要な設計)]
- 開発標準: [EditorConfig (コードフォーマットの統一)、toml (設定管理)]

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
- **.editorconfig**: エディター間でコードスタイルやインデントなどのコーディング規約を統一するための設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: リポジトリ内の大きすぎるファイルを検知・管理するための自動化スクリプト。
- **.gitignore**: Gitのバージョン管理から除外するファイルやディレクトリを指定するファイル。
- **LICENSE**: 本プロジェクトの利用条件や著作権を示すMITライセンスファイル。
- **README.md**: プロジェクトの概要、利用方法、設定手順などを記載したメインのドキュメント。
- **_config.yml**: GitHub Pages（Jekyll）のサイト全体の設定を行う設定ファイル。
- **assets/**: ファビコンなどの静的アセット画像を格納するディレクトリ。
- **debug_project_overview.py**: プロジェクト概要取得機能の動作確認やデバッグを行うためのスクリプト。
- **generated-docs/**: 自動生成されたドキュメントや関連ファイルを格納するディレクトリ。
- **googled947dc864c270e07.html**: Google Search Consoleなどのサイト所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧が出力されるGitHub Pagesのトップページ。
- **issue-notes/**: 開発時の課題やメモに関する記録を格納するディレクトリ。
- **manifest.json**: PWA対応やメタデータ定義のためのWebアプリマニフェストファイル。
- **pytest.ini**: テストフレームワーク `pytest` の実行環境やオプションを指定する設定ファイル。
- **requirements-dev.txt**: 開発およびテスト環境で使用するPythonパッケージの依存関係一覧。
- **requirements.txt**: 本番環境で使用するPythonパッケージの依存関係一覧。
- **robots.txt**: 検索エンジンのクローラーに対するアクセス制御ルールを定義するファイル。
- **ruff.toml**: 高速なPythonリンター・フォーマッターである `Ruff` の設定ファイル。
- **src/generate_repo_list/generate_repo_list.py**: GitHub APIからの情報取得やマークダウン生成を統括するメインのエントリーポイントスクリプト。
- **src/generate_repo_list/badge_generator.py**: リポジトリ情報に基づいたバッジを生成するモジュール。
- **src/generate_repo_list/config_manager.py**: 設定ファイル（config.yml）の読み込みや管理を行うモジュール。
- **src/generate_repo_list/date_formatter.py**: 日付フォーマットの変換や整形を行うモジュール。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関する情報を取得・管理するモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリデータを元にマークダウンファイルを構築するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリの概要ファイルをリモートから取得・抽出するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEからバッジ情報を抽出するモジュール。
- **src/generate_repo_list/repository_processor.py**: リポジトリデータのフィルタリングや加工処理を行うモジュール。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリの統計情報（言語比率や件数など）を計算するモジュール。
- **src/generate_repo_list/template_processor.py**: SEOやJSON-LDなどのテンプレートを処理するモジュール。
- **src/generate_repo_list/url_utils.py**: URLの生成や検証などのユーティリティ関数を提供するモジュール。
- **test_project_overview.py**: プロジェクト概要取得機能に対する単体テストファイル。
- **tests/**: 各種モジュールの動作を検証するためのテストスイートを格納するディレクトリ。

## 関数詳細説明
※プロジェクト全体の実装における主要な関数の一般的な役割を記載します（ソースコードの網羅的定義の代わりとして各モジュールの責任範囲に基づく）。
- **main (generate_repo_list.py)**:
  - 役割: スクリプトの実行エントリーポイント。引数の解析、GitHub API経由でのリポジトリ情報取得、マークダウンファイルへの出力処理を統括する。
  - 引数: コマンドライン引数（--username, --output, --limit等）
  - 戻り値: なし（ファイル出力）
- **fetch_project_overview (project_overview_fetcher.py)**:
  - 役割: 指定されたリポジトリの `generated-docs/project-overview.md` を取得し、3行の概要説明を抽出する。
  - 引数: リポジトリ情報、設定情報
  - 戻り値: 抽出された3行の文字列リスト、またはエラー時のフォールバック値
- **generate_markdown (markdown_generator.py)**:
  - 役割: 処理されたリポジトリリストや統計情報を元に、出力用のマークダウンテキストを組み立てる。
  - 引数: リポジトリデータのリスト、統計情報
  - 戻り値: 生成されたマークダウン形式の文字列

## 関数呼び出し階層ツリー
```
main (generate_repo_list.py)
├── load_config (config_manager.py)
├── fetch_repositories (repository_processor.py)
│   └── fetch_project_overview (project_overview_fetcher.py)
├── calculate_statistics (statistics_calculator.py)
└── generate_markdown (markdown_generator.py)
    ├── generate_badge (badge_generator.py)
    └── format_date (date_formatter.py)
```

---
Generated at: 2026-12-21 07:08:35 JST
