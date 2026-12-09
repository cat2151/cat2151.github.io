Last updated: 2026-12-10

# Project Overview

## プロジェクト概要
- GitHub APIを使用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成します。
- 各リポジトリのプロジェクト概要やバッジ情報を自動で抽出し、SEO最適化されたインデックスページを作成します。
- 検索エンジンのクロール性を向上させ、LLMがリポジトリ情報をスムーズに参照できるように支援します。

## 技術スタック
- フロントエンド: [該当なし]
- 音楽・オーディオ: [該当なし]
- 開発ツール: [Ruff (コードスタイル設定・自動修正), EditorConfig (エディタ間のコードスタイル統一)]
- テスト: [pytest (Python向けのテストフレームワーク)]
- ビルドツール: [Jekyll (GitHub Pages用の静的サイトジェネレーター)]
- 言語機能: [Python (リポジトリ一覧自動生成システムのスクリプト言語)]
- 自動化・CI/CD: [GitHub Actions / 自動化スクリプト (大容量ファイルチェックなど)]
- 開発標準: [PEP8準拠のコードフォーマット、設定ファイル管理 (YAML, TOML)]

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
- **.editorconfig**: 複数エディタ間でコードのインデントや文字コードなどのスタイルを統一するための設定ファイル。
- **.github_automation/check_large_files/check-large-files.toml**: 大容量ファイルのチェックに関する自動化設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: リポジトリ内の大容量ファイルを検出する自動化スクリプト。
- **README.md**: プロジェクトの概要、利用方法、設定手順などを記載したドキュメント。
- **_config.yml**: Jekyll（GitHub Pages）の全体設定ファイル。
- **index.md**: 生成されたリポジトリ一覧が表示されるトップページのマークダウンファイル。
- **pytest.ini**: Pythonのテストフレームワーク `pytest` の実行環境・動作設定ファイル。
- **requirements.txt**: 本番環境で使用するPythonパッケージの依存関係リスト。
- **requirements-dev.txt**: 開発およびテスト環境で使用するPythonパッケージの依存関係リスト。
- **ruff.toml**: 高速なPython用Linter/Formatterである `ruff` の設定ファイル。
- **src/generate_repo_list/generate_repo_list.py**: リポジトリ一覧の自動生成を実行するメインのエントリーポイントスクリプト。
- **src/generate_repo_list/config_manager.py**: 設定ファイル（config.ymlなど）の読み込みや管理を行うモジュール。
- **src/generate_repo_list/badge_generator.py**: リポジトリのバッジやステータス表示用のHTML/Markdownを生成するモジュール。
- **src/generate_repo_list/date_formatter.py**: 日付やタイムスタンプのフォーマットを整えるユーティリティモジュール。
- **src/generate_repo_list/language_info.py**: プログラミング言語の情報を取得・判定するモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報からSEO最適化されたMarkdownを組み立てるモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリの `project-overview.md` から3行説明を外部取得するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEファイルからバッジ情報を抽出し解析するモジュール。
- **src/generate_repo_list/repository_processor.py**: GitHub API等から取得したリポジトリデータをフィルタリング・整理するモジュール。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリの統計情報（言語比率や件数など）を算出するモジュール。
- **src/generate_repo_list/template_processor.py**: テンプレートファイルとデータをバインドして出力するモジュール。
- **src/generate_repo_list/url_utils.py**: URLの生成や検証を行うユーティリティモジュール。
- **tests/**: 各種機能の単体テストおよび結合テストコードが格納されているディレクトリ。

## 関数詳細説明
*(提供されたプロジェクト情報内において、個別関数の具体的なシグネチャ・引数・戻り値の定義コードが直接抽出されていないため省略します)*

## 関数呼び出し階層ツリー
```
[関数間の呼び出し関係はソースコードの解析データが不足しているため省略します]
```

---
Generated at: 2026-12-10 07:08:28 JST
