Last updated: 2026-12-22

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成します。
- 各リポジトリの概要やバッジ情報を抽出し、SEO最適化された見やすいリポジトリ一覧ページを構築します。
- 検索エンジンのクロール性を高めることで、LLMなどの外部ツールからのリポジトリ参照をスムーズにサポートします。

## 技術スタック
- フロントエンド: Jekyll / Markdown / GitHub Pages による静的サイト生成とホスティング
- 音楽・オーディオ: 該当なし（オーディオ関連技術は不使用）
- 開発ツール: Python, Ruff (コードスタイル・リンター), Git
- テスト: pytest (Python向けテストフレームワーク)
- ビルドツール: なし（Pythonスクリプトによる直接生成・ビルド処理）
- 言語機能: Python標準ライブラリおよび型ヒント等のモダンな言語仕様
- 自動化・CI/CD: ローカル開発重視（GitHub Actions等の高度なCI/CD構成は不使用）
- 開発標準: ruff.toml によるコードフォーマット・品質管理規約の統一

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
- **googled947dc864c270e07.html**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **README.md**: プロジェクトの概要、利用方法、課題と対策を記したメインのドキュメント。
- **index.md**: 生成されたリポジトリ一覧が表示されるJekyll用のトップページファイル。
- **requirements.txt**: 本番環境で必要なPythonパッケージの依存関係定義。
- **requirements-dev.txt**: 開発およびテスト実行に必要なPythonパッケージの依存関係定義。
- **ruff.toml**: コードのリンターおよびフォーターであるRuffの設定ファイル。
- **pytest.ini**: テストツールpytestの設定ファイル。
- **src/generate_repo_list/generate_repo_list.py**: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプト。
- **src/generate_repo_list/config_manager.py**: 設定ファイル（config.yml）の読み込みと管理を行うモジュール。
- **src/generate_repo_list/repository_processor.py**: GitHub APIからのデータ取得やリポジトリ情報の加工を行うモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報からSEO最適化されたMarkdownを生成するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリのプロジェクト概要ファイルを外部から取得・抽出するモジュール。
- **src/generate_repo_list/badge_generator.py**: リポジトリ用のステータスや言語のバッジを生成するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEからバッジ情報を抽出するモジュール。
- **src/generate_repo_list/date_formatter.py**: 日付データのフォーマット処理を行うモジュール。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関する情報を管理するモジュール。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリに関する統計情報を算出するモジュール。
- **src/generate_repo_list/template_processor.py**: テンプレートファイルとデータの結合処理を行うモジュール。
- **src/generate_repo_list/url_utils.py**: URLの検証や整形などのユーティリティ関数を提供するモジュール。

## 関数詳細説明
*注: コードベース内の詳細な各関数ごとのシグネチャ（引数・戻り値）の自動検出情報が提供されていないため、各モジュールが担う大まかな機能単位の説明となります。*
- **メイン実行処理 (`generate_repo_list.py`)**: コマンドライン引数（ユーザー名、出力先、上限数など）を受け取り、一連のリポジトリ一覧生成プロセスを統括します。
- **設定管理処理 (`config_manager.py`)**: YAML形式の設定ファイルや文字列リソースを安全に読み込み、アプリケーション全体へ提供します。
- **リポジトリ処理 (`repository_processor.py`)**: GitHub APIを通じてユーザーのリポジトリ群を走査し、アクティブ状況やフォーク状態、メタデータを整理します。
- **概要取得処理 (`project_overview_fetcher.py`)**: 指定されたリポジトリの特定のMarkdownパスにアクセスし、3行の概要部分を安全にスクレイピング・抽出します。
- **Markdown生成処理 (`markdown_generator.py`)**: 処理済みのリポジトリデータを受け取り、Jekyll形式に適したMarkdownのテキスト構造を組み立てて出力します。

## 関数呼び出し階層ツリー
```
[関数呼び出し階層を特定できる詳細なAST情報が提供されていないため、モジュール間の依存関係フローとして表現]
CLI実行 (generate_repo_list.py)
 ├── ConfigManager (config_manager.py)
 ├── RepositoryProcessor (repository_processor.py)
 │    ├── ProjectOverviewFetcher (project_overview_fetcher.py)
 │    └── ReadmeBadgeExtractor (readme_badge_extractor.py)
 └── MarkdownGenerator (markdown_generator.py)
      └── TemplateProcessor / DateFormatter / UrlUtils
```

---
Generated at: 2026-12-22 07:06:49 JST
