Last updated: 2026-12-09

# Project Overview

## プロジェクト概要
- GitHub APIを使用してユーザーのリポジトリ情報を自動的に取得するシステムです。
- 取得した情報と各リポジトリの概要を組み合わせて、JekyllおよびGitHub Pages用のSEO最適化されたマークダウンを生成します。
- 生成されたリポジトリ一覧をウェブサイトに公開することで、検索エンジンのクロール性を高め、LLMなどの外部参照を容易にします。

## 技術スタック
- フロントエンド: [記載なしのため省略]
- 音楽・オーディオ: [記載なしのため省略]
- 開発ツール: Ruff (コードスタイル設定・自動修正), Pytest (テスト実行)
- テスト: Pytest (自動テストフレームワーク)
- ビルドツール: [記載なしのため省略]
- 言語機能: Python (スクリプトおよびロジック実装)
- 自動化・CI/CD: GitHub Actionsによる自動化（関連スクリプト等を含む）
- 開発標準: EditorConfig (コードフォーマットの統一), `.gitignore` (除外設定)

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
- **googled947dc864c270e07.html**: Google Search Consoleなどの所有権確認用HTMLファイルです。
- **README.md**: プロジェクトの目的、使い方、機能を紹介する説明文書です。
- **index.md**: 生成されたリポジトリ一覧を表示するためのJekyll用Markdownファイルです。
- **requirements.txt**: 本番環境で必要なPythonパッケージの依存関係を定義しています。
- **requirements-dev.txt**: 開発およびテスト環境で必要なPythonパッケージの依存関係を定義しています。
- **pytest.ini**: テスト実行ツールPytestの設定ファイルです。
- **ruff.toml**: コードリンターおよびフォーテッターであるRuffの設定ファイルです。
- **src/generate_repo_list/generate_repo_list.py**: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプトです。
- **src/generate_repo_list/config_manager.py**: 設定ファイル（config.yml）の読み込みや管理を行うモジュールです。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリのプロジェクト概要ファイルを外部から取得・抽出するモジュールです。
- **src/generate_repo_list/markdown_generator.py**: 取得したデータからSEO最適化されたマークダウン文書を生成するモジュールです。

## 関数詳細説明
- 情報が提供されていないため、関数の詳細説明は省略します。

## 関数呼び出し階層ツリー
```
（関数呼び出し関係のデータが提供されていないため省略）
```

---
Generated at: 2026-12-09 07:06:49 JST
