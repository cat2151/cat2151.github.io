Last updated: 2026-12-13

# Project Overview

## プロジェクト概要
- GitHub APIを使用してユーザーのリポジトリ情報を自動的に取得するシステムです。
- 取得した情報から、検索エンジンに最適化されたJekyll/GitHub Pages用のマークダウンファイルを生成します。
- 各リポジトリの概要やバッジ、分類情報をまとめて一覧ページ（index.md）として出力します。

## 技術スタック
- フロントエンド: [該当なし（JekyllおよびGitHub Pagesによる静的サイト生成）]
- 音楽・オーディオ: [該当なし]
- 開発ツール: [Ruff（コードスタイル自動修正・リントツール）]
- テスト: [pytest（Pythonのテストフレームワーク）]
- ビルドツール: [該当なし（静的サイト生成のため不要）]
- 言語機能: [Python（データ処理およびリポジトリ一覧生成スクリプト）]
- 自動化・CI/CD: [該当なし（ローカル開発重視の構成）]
- 開発標準: [EditorConfig（エディタ間のコーディングスタイル統一）]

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
- **.github_automation/check_large_files/check-large-files.toml**: 大容量ファイルのチェックツールに関する設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: リポジトリ内の大きすぎるファイルを検知・管理するためのスクリプト。
- **.gitignore**: Git管理から除外するファイルやディレクトリを指定するファイル。
- **LICENSE**: プロジェクトの利用ライセンス（MITライセンス）を記載したファイル。
- **README.md**: プロジェクトの概要や使い方を説明するドキュメント。
- **_config.yml**: Jekyllサイト全体の設定を行うファイル。
- **assets/**: ファビコンなどの静的アセット画像を格納するディレクトリ。
- **debug_project_overview.py**: プロジェクト概要取得機能をデバッグ・検証するためのスクリプト。
- **generated-docs/**: 自動生成されたドキュメント類を格納するディレクトリ。
- **googled947dc864c270e07.html**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧が表示されるJekyll用のメインマークダウンファイル。
- **issue-notes/**: 開発時のIssueに関するメモやノートを格納するディレクトリ。
- **manifest.json**: Webアプリマニフェストファイル。
- **pytest.ini**: pytestの動作設定を行うファイル。
- **requirements-dev.txt**: 開発およびテスト環境用のPython依存パッケージ一覧。
- **requirements.txt**: 本番環境用のPython依存パッケージ一覧。
- **robots.txt**: 検索エンジンのクローラーに対するアクセス制御を設定するファイル。
- **ruff.toml**: Pythonのコードリント・フォーマットツール「Ruff」の設定ファイル。
- **src/generate_repo_list/**: リポジトリ一覧生成システムのコアロジックを格納するパッケージディレクトリ。
  - **badge_generator.py**: リポジトリ用のバッジを生成するモジュール。
  - **config.yml**: プロジェクト概要取得などの動作パラメータを定義する設定ファイル。
  - **config_manager.py**: 設定ファイルの読み込みや管理を行うモジュール。
  - **date_formatter.py**: 日付のフォーマット変換を行うモジュール。
  - **generate_repo_list.py**: CLIのエントリーポイントとなるリポジトリ一覧生成メインスクリプト。
  - **json_ld_template.json**: 構造化データ（JSON-LD）用のテンプレートファイル。
  - **language_info.py**: プログラミング言語に関する情報を処理するモジュール。
  - **markdown_generator.py**: 取得した情報からマークダウンを構築するモジュール。
  - **project_overview_fetcher.py**: 各リポジトリの概要ファイルを外部から取得するモジュール。
  - **readme_badge_extractor.py**: READMEからバッジ情報を抽出するモジュール。
  - **repository_processor.py**: リポジトリデータを処理・加工するモジュール。
  - **seo_template.yml**: SEO対策用のテンプレート設定ファイル。
  - **statistics_calculator.py**: リポジトリの統計情報を計算するモジュール。
  - **strings.yml**: 画面表示用の文言やメッセージを管理するファイル。
  - **template_processor.py**: 各種テンプレートの置換や処理を行うモジュール。
  - **url_utils.py**: URLの生成や検証を行うユーティリティモジュール。
- **test_project_overview.py**: プロジェクト概要機能単体のテストスクリプト。
- **tests/**: 各種機能の単体テストおよび結合テストスクリプトを格納するディレクトリ。

## 関数詳細説明
*(※提供されたデータに具体的な関数定義・詳細の抽出情報が含まれていないため、記載を省略します)*

## 関数呼び出し階層ツリー
```
[関数間の呼び出し関係を特定できる詳細な情報が提供されていないため、ツリーを省略します]
```

---
Generated at: 2026-12-13 07:07:56 JST
