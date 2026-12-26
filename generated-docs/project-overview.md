Last updated: 2026-12-27

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成するシステムです。
- 各リポジトリの概要やバッジ、分類情報を整理して表示し、検索エンジンのクロール最適化とLLMによる参照を効率化します。
- ローカル開発を重視した構成で、Pythonスクリプトによる柔軟なカスタマイズとテスト実行環境を備えています。

## 技術スタック
- フロントエンド: Jekyll / GitHub Pages / Markdown (静的サイト生成とページ表示)
- 音楽・オーディオ: 該当なし（オーディオ関連の技術は使用されていません）
- 開発ツール: Ruff / EditorConfig (コードスタイルの自動修正およびコードフォーマットの統一)
- テスト: Pytest (Pythonコードの単体・統合テストの実行)
- ビルドツール: 該当なし（ビルド・パースはPython標準およびスクリプト内で処理）
- 言語機能: Python 3 (コアスクリプトの実装言語)
- 自動化・CI/CD: GitHub Actions (リポジトリ管理やワークフロー対応)
- 開発標準: リポジトリ内の設定ファイル（`pytest.ini`, `ruff.toml`）に基づく品質・統一ルール管理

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
- **`.editorconfig`**: エディタ間でのコーディングスタイルやインデント等の基本ルールを統一するための設定ファイル。
- **`.github_automation/check_large_files/`**: 大容量ファイルのチェックや管理に関する自動化スクリプトおよび設定を格納するディレクトリ。
- **`_config.yml`**: Jekyllサイト全体の基本設定やメタデータを定義する設定ファイル。
- **`assets/`**: ファビコンなどの静的アセット画像を格納するディレクトリ。
- **`debug_project_overview.py`**: プロジェクト概要取得機能の動作確認・デバッグ用のスクリプト。
- **`generated-docs/`**: 自動生成されるドキュメントファイルを格納するディレクトリ。
- **`googled947dc864c270e07.html`**: Google Search Console等の所有権確認用HTMLファイル。
- **`index.md`**: GitHub Pagesのトップページとして表示されるマークダウンファイル（リポジトリ一覧が出力される）。
- **`issue-notes/`**: 開発時のIssueに関するメモやノートを格納するディレクトリ。
- **`manifest.json`**: Webアプリのマニフェストファイル。
- **`pytest.ini`**: Pytestの実行オプションや設定を定義するファイル。
- **`requirements.txt`**: 本番環境で使用するPythonパッケージの依存関係リスト。
- **`requirements-dev.txt`**: 開発およびテスト環境で使用するPythonパッケージの依存関係リスト。
- **`robots.txt`**: 検索エンジンクローラーのアクセス制御を定義するファイル。
- **`ruff.toml`**: Ruffによるコードリント・自動フォーマットの設定ファイル。
- **`src/generate_repo_list/`**: リポジトリ一覧の自動生成ロジック本体を格納するパッケージディレクトリ。
  - `badge_generator.py`: バッジを生成するモジュール。
  - `config.yml`: プロジェクト概要取得などの技術的パラメータを設定するYAMLファイル。
  - `config_manager.py`: 設定ファイルを読み込み・管理するモジュール。
  - `date_formatter.py`: 日付表示のフォーマットを整えるモジュール。
  - `generate_repo_list.py`: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプト。
  - `language_info.py`: プログラミング言語に関する情報を処理・マッピングするモジュール。
  - `markdown_generator.py`: 取得した情報をもとにMarkdown文書を構築するモジュール。
  - `project_overview_fetcher.py`: 各リポジトリからプロジェクト概要を自動取得するモジュール。
  - `readme_badge_extractor.py`: READMEからバッジ情報を抽出するモジュール。
  - `repository_processor.py`: リポジトリデータを処理・分類するモジュール。
  - `seo_template.yml`: SEO最適化用のテンプレート設定ファイル。
  - `statistics_calculator.py`: 統計情報（リポジトリ数や言語割合など）を計算するモジュール。
  - `strings.yml`: 画面表示用のメッセージや文言を管理するYAMLファイル。
  - `template_processor.py`: テンプレートとデータを結合して出力用の文字列に変換するモジュール。
  - `url_utils.py`: URLの構築や検証を行うユーティリティモジュール。
- **`test_project_overview.py`**: プロジェクト概要機能に関するテストスクリプト。
- **`tests/`**: システム全体の単体テスト・統合テストスクリプト群を格納するディレクトリ。

## 関数詳細説明
*提供された情報内では、各関数の具体的な引数や戻り値の個別詳細定義がソースコードレベルで完全に指定されていないため省略します。各モジュール（`generate_repo_list.py`, `project_overview_fetcher.py`, `repository_processor.py`等）は、GitHub APIからのデータ取得、設定の読み込み、Markdownの組み立て、リポジトリの分類・統計計算等の役割を分担して実行します。*

## 関数呼び出し階層ツリー
```
[関数呼び出し階層データなし]
```

---
Generated at: 2026-12-27 07:06:50 JST
