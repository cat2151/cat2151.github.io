Last updated: 2026-12-05

# Project Overview

## プロジェクト概要
- GitHub APIを使用してユーザーのリポジトリ情報を自動取得し、検索エンジンにインデックスされやすいJekyllベースのGitHub Pages用リポジトリ一覧ページを生成するシステムです。
- 各リポジトリの `generated-docs/project-overview.md` からプロジェクトの3行説明やバッジ情報を自動取得・抽出して集約します。
- ローカル実行を重視したPythonスクリプト構成により、CI/CDに依存せず手元で簡単にSEO最適化されたMarkdownを生成できます。

## 技術スタック
- フロントエンド: [情報なしのため省略]
- 音楽・オーディオ: [情報なしのため省略]
- 開発ツール: `ruff` (高速なPython用コードスタイルチェッカー・リンター)
- テスト: `pytest` (Python用テストフレームワーク)
- ビルドツール: `Jekyll` / GitHub Pages (静的サイトジェネレーターおよびホスティング環境)
- 言語機能: Python (スクリプトおよびコアロジックの実装言語)
- 自動化・CI/CD: GitHub Actions (リポジトリの自動化ワークフロー管理)
- 開発標準: `.editorconfig` (エディタ間でコードスタイルを統一するための設定)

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
- **.editorconfig**: 異なるエディタ間でのコードのインデントや文字コードなどのコーディングスタイルを統一するための設定ファイル。
- **.github_automation/check_large_files/check-large-files.toml**: 大容量ファイルのチェックツールに関する設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: リポジトリ内の大容量ファイルを検出し管理するための自動化スクリプト。
- **.gitignore**: Gitのバージョン管理から除外するファイルやディレクトリを指定する設定ファイル。
- **LICENSE**: 本プロジェクトのオープンソースライセンス（MIT License）を定義するファイル。
- **README.md**: プロジェクトの概要、使い方、設定方法などを記載したドキュメント。
- **_config.yml**: Jekyllサイト全体の基本設定やパラメータを定義するファイル。
- **assets/**: ファビコンなどのサイトで使用する静的リソースを格納するディレクトリ。
- **debug_project_overview.py**: プロジェクト概要の取得機能をデバッグ・検証するためのスクリプト。
- **generated-docs/**: 自動生成されたドキュメントを格納するディレクトリ。
- **googled947dc864c270e07.html**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧が表示されるJekyll用のメインマークダウンファイル。
- **issue-notes/**: 開発時のIssueに関するメモやノートを格納するディレクトリ。
- **manifest.json**: PWAやブラウザ拡張機能などで使用されるWebアプリマニフェストファイル。
- **pytest.ini**: テストフレームワーク `pytest` の動作設定ファイル。
- **requirements-dev.txt**: 開発およびテスト時に必要なPythonパッケージの依存関係一覧。
- **requirements.txt**: 本番実行時に必要なPythonパッケージの依存関係一覧。
- **robots.txt**: 検索エンジンのクローラーに対するアクセス制御ルールを定義するファイル。
- **ruff.toml**: 高速なリンター `ruff` のコードスタイルやルールに関する設定ファイル。
- **src/generate_repo_list/**: リポジトリ一覧の自動生成に関するコアロジックを格納するパッケージディレクトリ。
  - **badge_generator.py**: リポジトリのステータスや言語に応じたバッジを生成するモジュール。
  - **config.yml**: プロジェクト概要の取得機能などの技術的パラメータを定義する設定ファイル。
  - **config_manager.py**: 設定ファイルの読み込みや管理を行うモジュール。
  - **date_formatter.py**: 日付のフォーマット変換処理を行うモジュール。
  - **generate_repo_list.py**: GitHub API呼び出しからMarkdown出力までの全体の流れを統括するエントリーポイントスクリプト。
  - **json_ld_template.json**: 構造化データ（JSON-LD）生成用のテンプレートファイル。
  - **language_info.py**: プログラミング言語に関する情報を管理・提供するモジュール。
  - **markdown_generator.py**: 取得したリポジトリ情報からMarkdown形式のドキュメントを組み立てるモジュール。
  - **project_overview_fetcher.py**: 各リポジトリからプロジェクト概要（3行説明）をリモート取得するモジュール。
  - **readme_badge_extractor.py**: READMEからバッジ情報を抽出し解析するモジュール。
  - **repository_processor.py**: リポジトリデータのフィルタリングや加工処理を行うモジュール。
  - **seo_template.yml**: SEO対策用のメタデータテンプレートファイル。
  - **statistics_calculator.py**: リポジトリ全体の統計情報を計算するモジュール。
  - **strings.yml**: アプリケーション内で使用される表示メッセージや文言を管理するファイル。
  - **template_processor.py**: 各種テンプレートの置換や生成処理を担うモジュール。
  - **url_utils.py**: URLの構築や検証などのユーティリティ関数を提供するモジュール。
- **test_project_overview.py**: プロジェクト概要取得機能の単体テストスクリプト。
- **tests/**: システム全体の各モジュールに対するテストコードを格納するディレクトリ。

## 関数詳細説明
*※提供されたプロジェクト情報内に具体的な関数定義の個別シグネチャ（引数・戻り値の詳細）の記述が含まれていないため、関数ごとの詳細な個社説明は省略します。本システムは `generate_repo_list.py` を起点として、GitHub APIからのデータ取得、設定管理、Markdown生成、プロジェクト概要の非同期/キャッシュ取得などの各モジュールが協調して動作する設計になっています。*

## 関数呼び出し階層ツリー
```
[関数呼び出し階層を特定できる詳細な静的解析情報が提供されていないため、ツリーの生成を省略します]
```

---
Generated at: 2026-12-05 07:06:39 JST
