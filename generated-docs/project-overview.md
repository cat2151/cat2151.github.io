Last updated: 2026-12-28

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成するシステムです。
- 各リポジトリからプロジェクト概要やバッジ情報を抽出し、SEO最適化された一覧ページを構築します。
- 検索エンジンのクロール性を向上させ、LLMがリポジトリ情報を効率的に参照できるように設計されています。

## 技術スタック
- フロントエンド: [該当なしのため省略またはJekyll/Markdownベースの静的サイト構造]
- 音楽・オーディオ: [該当なし]
- 開発ツール: `ruff`（コードスタイル・リント自動修正）、`pytest`（テストフレームワーク）
- テスト: `pytest` を使用した単体テストおよび統合テスト環境
- ビルドツール: PythonスクリプトによるMarkdown自動生成ビルドプロセス
- 言語機能: Python（スクリプト処理、API連携、データパース）
- 自動化・CI/CD: ローカル開発重視（GitHub Actions等の大規模なCI/CDに依存しない設計）
- 開発標準: `.editorconfig` や `ruff.toml` によるコード品質・統一ルールの維持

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
- **`.editorconfig`**: エディタ間でのコーディングスタイル（インデント等）を統一するための設定ファイル。
- **`.github_automation/check_large_files/`**: 大容量ファイルの混入を防ぐための自動化スクリプトおよび設定を格納するディレクトリ。
- **`src/generate_repo_list/generate_repo_list.py`**: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプト。
- **`src/generate_repo_list/badge_generator.py`**: リポジトリのステータスや言語に応じたバッジを生成するモジュール。
- **`src/generate_repo_list/config_manager.py`**: 設定ファイル（`config.yml`）の読み込みや管理を行うモジュール。
- **`src/generate_repo_list/date_formatter.py`**: 日付やタイムスタンプのフォーマット処理を行うモジュール。
- **`src/generate_repo_list/language_info.py`**: プログラミング言語の判定や関連情報を管理するモジュール。
- **`src/generate_repo_list/markdown_generator.py`**: 取得したリポジトリ情報からSEO最適化されたMarkdownファイルを構築するモジュール。
- **`src/generate_repo_list/project_overview_fetcher.py`**: 外部リポジトリの `generated-docs/project-overview.md` から3行説明を取得するモジュール。
- **`src/generate_repo_list/readme_badge_extractor.py`**: 各リポジトリのREADMEからバッジ情報を抽出するモジュール。
- **`src/generate_repo_list/repository_processor.py`**: GitHub APIからのデータ取得とリポジトリ情報の加工を制御するモジュール。
- **`src/generate_repo_list/statistics_calculator.py`**: リポジトリ全体の統計情報（言語比率や総数など）を計算するモジュール。
- **`src/generate_repo_list/template_processor.py`**: テンプレートファイルと動的データを組み合わせて出力形式に変換するモジュール。
- **`src/generate_repo_list/url_utils.py`**: URLの生成やバリデーションなどのユーティリティ関数を提供するモジュール。
- **`googled947dc864c270e07.html`**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **`index.md`**: 生成されたリポジトリ一覧が表示されるGitHub Pages用のメインページ。
- **`pytest.ini`**: pytestの動作設定を行う設定ファイル。
- **`requirements.txt`**: 本番環境で使用するPythonパッケージの依存関係定義ファイル。
- **`requirements-dev.txt`**: 開発およびテスト環境で使用するPythonパッケージの依存関係定義ファイル。
- **`ruff.toml`**: 高速なPython用Linter/FormatterであるRuffの設定ファイル。

## 関数詳細説明
*(提供されたプロジェクト情報内において、具体的な各関数の詳細なソースコード定義が明記されていないため、ハルシネーション防止の観点から詳細説明は省略または共通設計に基づくプレースホルダーとします)*
- **主要スクリプトの関数群**: GitHub APIのリクエスト処理、設定のロード、Markdownのレンダリング、各ファイルからの情報抽出などを分業して実行する関数群で構成されています。

## 関数呼び出し階層ツリー
```
[情報不足のため、実際の関数呼び出し階層ツリーの生成を省略します]
```

---
Generated at: 2026-12-28 07:06:05 JST
