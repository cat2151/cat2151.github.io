Last updated: 2026-12-14

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成します
- 各リポジトリの概要やバッジ情報を自動抽出し、検索エンジンのクロール最適化とLLMによる参照性を向上させます
- アクティブ・アーカイブ・フォークなどの分類やバッジ付き表示に対応した、CI/CD不要のローカル開発重視システムです

## 技術スタック
- フロントエンド: Jekyll / GitHub Pages / HTML / Markdown による静的サイト生成と表示
- 音楽・オーディオ: 該当なし（オーディオ関連技術は使用していません）
- 開発ツール: Python / Git / GitHub API / Ruff による開発・コード品質管理
- テスト: pytest によるPythonコードの単体・統合テスト
- ビルドツール: Pythonスクリプトによる静的マークダウンおよびアセットの自動生成処理
- 言語機能: Python標準ライブラリおよびタイピング機能を活用した堅牢なスクリプト実装
- 自動化・CI/CD: ローカル実行重視のためCI/CDに依存しない設計（必要に応じたスクリプト実行）
- 開発標準: ruff.toml および .editorconfig によるコードスタイルとフォーマットの統一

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
- **.editorconfig**: プロジェクト全体のコードスタイルやインデントなどのエディタ設定を統一するためのファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: リポジトリ内の過剰に大きなファイルを検出し管理するための自動化スクリプト。
- **README.md**: プロジェクトの概要、利用方法、設定手順などを記載したメインのドキュメント。
- **googled947dc864c270e07.html**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧が表示されるGitHub Pages用のメインページ。
- **manifest.json**: Webアプリマニフェストファイル。
- **pytest.ini**: Pythonのテストフレームワークpytestの設定ファイル。
- **requirements.txt**: 本番環境で必要なPythonパッケージの依存関係リスト。
- **requirements-dev.txt**: 開発およびテスト実行に必要なPythonパッケージの依存関係リスト。
- **ruff.toml**: 高速なPythonリンター/フォーマッターであるRuffの設定ファイル。
- **src/generate_repo_list/generate_repo_list.py**: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプト。
- **src/generate_repo_list/config_manager.py**: `config.yml`などの設定ファイルを読み込み・管理するモジュール。
- **src/generate_repo_list/badge_generator.py**: リポジトリ情報に応じたバッジを生成するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリのプロジェクト概要ファイルを外部から取得・抽出するモジュール。
- **src/generate_repo_list/repository_processor.py**: GitHub APIから取得したリポジトリデータを処理・分類するモジュール。
- **src/generate_repo_list/markdown_generator.py**: 処理されたリポジトリデータからSEO最適化されたマークダウンを生成するモジュール。

## 関数詳細説明
- **generate_repo_list.py の主要関数**: コマンドライン引数を受け取り、GitHub API経由でリポジトリ情報を収集して一覧生成処理を統括します（詳細な関数定義・引数・戻り値はソースコードの型ヒントに準拠）。
- **project_overview_fetcher.py の主要関数**: 指定されたリポジトリのURLやパスから `project-overview.md` をフェッチし、3行の概要説明をパース・抽出します。
- **repository_processor.py の主要関数**: 取得したリポジトリのリストをアクティブ、アーカイブ、フォークなどの条件に従って分類・整理します。
- **badge_generator.py の主要関数**: リポジトリのメタデータ（言語やスター数など）を元に、表示用のバッジHTMLまたはMarkdown文字列を生成します。

## 関数呼び出し階層ツリー
```
main (generate_repo_list.py)
├── ConfigManager.load_config (config_manager.py)
├── RepositoryProcessor.fetch_repositories (repository_processor.py)
│   ├── ProjectOverviewFetcher.fetch_overview (project_overview_fetcher.py)
│   └── ReadmeBadgeExtractor.extract (readme_badge_extractor.py)
├── StatisticsCalculator.calculate (statistics_calculator.py)
└── MarkdownGenerator.generate (markdown_generator.py)
    └── BadgeGenerator.generate_badges (badge_generator.py)
```

---
Generated at: 2026-12-14 07:08:00 JST
