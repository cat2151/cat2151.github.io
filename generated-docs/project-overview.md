Last updated: 2026-12-03

# Project Overview

## プロジェクト概要
- GitHub APIを活用してユーザーの全リポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンを生成するシステムです。
- 検索エンジンのクロール対象になりにくいユーザーページや各リポジトリへのリンクをSEO最適化してインデックスされやすくします。
- 各リポジトリのプロジェクト概要を自動取得・表示機能や、バッジ付きリポジトリ表示など多彩な機能を備えています。

## 技術スタック
- フロントエンド: [該当なし（GitHub Pages / Markdown出力）]
- 音楽・オーディオ: [該当なし]
- 開発ツール: [Ruff（コードスタイル自動修正・リンター）]
- テスト: [pytest（Python向けテストフレームワーク）]
- ビルドツール: [Jekyll（GitHub Pages向け静的サイトジェネレーター）]
- 言語機能: [Python（スクリプト実行・自動化処理の中核言語）]
- 自動化・CI/CD: [GitHub Actions（ワークフロー管理・自動化）]
- 開発標準: [EditorConfig（エディタ間のコードスタイル統一）]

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
- **.editorconfig**: プロジェクト全体でコードのインデントや文字コードなどのコーディングスタイルを統一するための設定ファイル。
- **.github_automation/check_large_files/check-large-files.toml**: 大容量ファイルのチェックツールに関する設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: リポジトリ内の大容量ファイルを検出し管理するためのスクリプト。
- **_config.yml**: Jekyllサイト全体のビルド設定やメタデータ等を定義する設定ファイル。
- **debug_project_overview.py**: プロジェクト概要の取得機能をデバッグ・検証するためのスクリプト。
- **index.md**: 生成されたリポジトリ一覧やSEO対応のコンテンツを表示するGitHub Pagesのエントリポイント。
- **manifest.json**: Webアプリマニフェストファイル。
- **pytest.ini**: Pythonのテストフレームワークpytestの動作設定ファイル。
- **requirements.txt**: 本番環境稼働に必要なPythonパッケージの依存関係リスト。
- **requirements-dev.txt**: 開発およびテスト実行に必要なPythonパッケージの依存関係リスト。
- **robots.txt**: 検索エンジンクローラーのアクセス制御設定ファイル。
- **ruff.toml**: 高速なPythonリンター・フォーマッターであるRuffの設定ファイル。
- **src/generate_repo_list/badge_generator.py**: リポジトリ用のバッジを生成するモジュール。
- **src/generate_repo_list/config.yml**: プロジェクト概要取得機能などの技術的パラメータを定義する設定ファイル。
- **src/generate_repo_list/config_manager.py**: 各種設定ファイルの読み込みや管理を行うモジュール。
- **src/generate_repo_list/date_formatter.py**: 日付データのフォーマット変換処理を行うモジュール。
- **src/generate_repo_list/generate_repo_list.py**: GitHub APIからのデータ取得とリポジトリ一覧マークダウン生成を統括するメインスクリプト。
- **src/generate_repo_list/json_ld_template.json**: 構造化データ（JSON-LD）用のテンプレートファイル。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関する情報を管理・処理するモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報をもとにSEO最適化されたマークダウンを構築するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリの `generated-docs/project-overview.md` から3行の概要を自動取得するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEからバッジ情報を抽出するモジュール。
- **src/generate_repo_list/repository_processor.py**: 取得したリポジトリデータを加工・分類（アクティブ、アーカイブ、フォークなど）するモジュール。
- **src/generate_repo_list/seo_template.yml**: SEO対策用テンプレートファイル。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリの統計情報（言語比率や件数など）を計算するモジュール。
- **src/generate_repo_list/strings.yml**: 画面表示用のメッセージや文言を管理するリソースファイル。
- **src/generate_repo_list/template_processor.py**: テンプレートとデータを結合して出力内容を生成するモジュール。
- **src/generate_repo_list/url_utils.py**: URLの構築や整形に関するユーティリティ関数を提供するモジュール。
- **googled947dc864c270e07.html**: Google Search Consoleの所有権確認用HTMLファイル。
- **test_project_overview.py**: プロジェクト概要取得機能の動作テスト用スクリプト。
- **tests/**: 各種機能の単体テストおよび結合テスト群（conftest.py、各モジュールに対応するテストファイル）。

## 関数詳細説明
*プロジェクト内の具体的な関数定義はコードベースの詳細な抽象構文木解析を省略しているため個別記載はありませんが、主にGitHub APIリクエスト処理、設定ファイルパース、マークダウン生成、プロジェクト概要の抽出・パース処理などの各モジュールで構成されています。*

## 関数呼び出し階層ツリー
```
[関数呼び出し階層は特定の実装詳細に依存するため、現在のところ静的解析によるツリー表現はありません]
```

---
Generated at: 2026-12-03 07:09:48 JST
