Last updated: 2026-12-19

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成するシステムです。
- 各リポジトリの概要やバッジ情報を自動抽出し、SEO最適化されたインデックスページを作成して検索エンジンのクロール性を向上させます。
- ローカル開発を重視したCI/CD不要の構成で、アクティブ・アーカイブ・フォークによるリポジトリの分類やキャッシュ機能も備えています。

## 技術スタック
- フロントエンド: [該当なし（GitHub Pagesのマークダウンおよび静的HTML出力のため記述なし）]
- 音楽・オーディオ: [該当なし]
- 開発ツール: [Ruff（コードスタイル自動修正・リントツール）、Python（主要な実装言語）]
- テスト: [Pytest（単体テスト・統合テストフレームワーク）]
- ビルドツール: [Jekyll（GitHub Pages用の静的サイトジェネレーター）]
- 言語機能: [Python Standard Library（HTTPリクエスト処理、YAML/JSONパースなどの標準機能）]
- 自動化・CI/CD: [CI/CD不要のローカル開発重視設計のため外部CI設定は最小限]
- 開発標準: [Ruff.tomlによるコードフォーマット基準、EditorConfigによるエディタ設定統一]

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
- **.editorconfig**: 複数エディタ間でコードのインデントや文字コードなどのコーディングスタイルを統一するための設定ファイル。
- **.github_automation/check_large_files/check-large-files.toml**: 大容量ファイルの混入をチェックするための自動化スクリプトの設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: 指定サイズを超える大きなファイルがリポジトリに含まれていないかを検査するスクリプト。
- **.gitignore**: Git管理から除外すべき一時ファイルや環境依存ファイルを指定するファイル。
- **LICENSE**: プロジェクトの利用条項を定めるライセンスファイル（MITライセンス）。
- **README.md**: プロジェクトの目的、利用方法、設定手順などを記載したメインのドキュメント。
- **_config.yml**: GitHub Pages（Jekyll）のサイト全体の設定ファイル。
- **assets/**: ファビコンなどの静的アセット画像を格納するディレクトリ。
- **debug_project_overview.py**: プロジェクト概要取得機能を単体でデバッグ・検証するためのスクリプト。
- **generated-docs/**: 自動生成されたドキュメント類を格納するディレクトリ。
- **googled947dc864c270e07.html**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧が表示されるJekyll用のメインマークダウンファイル。
- **issue-notes/**: 開発時の課題やメモに関する記録を格納するディレクトリ。
- **manifest.json**: PWA対応などのためのWebアプリマニフェストファイル。
- **pytest.ini**: Pytestによるテスト実行時の挙動を設定するファイル。
- **requirements-dev.txt**: 開発およびテスト時に必要なPythonパッケージの依存関係リスト。
- **requirements.txt**: 本番実行時に必要なPythonパッケージの依存関係リスト。
- **robots.txt**: 検索エンジンのクローラーに対するアクセス制御ルールを記述したファイル。
- **ruff.toml**: PythonのコードリントおよびフォーマットツールであるRuffの設定ファイル。
- **src/generate_repo_list/**: リポジトリ一覧生成システムのコアロジックを格納するパッケージディレクトリ。
- **src/generate_repo_list/badge_generator.py**: リポジトリのステータスや言語に応じたバッジを生成するモジュール。
- **src/generate_repo_list/config.yml**: プロジェクト概要取得やAPI接続などの技術的パラメータを管理する設定ファイル。
- **src/generate_repo_list/config_manager.py**: 設定ファイル（config.yml）の読み込みと管理を行うモジュール。
- **src/generate_repo_list/date_formatter.py**: リポジトリの更新日時などを一貫した形式にフォーマットするモジュール。
- **src/generate_repo_list/generate_repo_list.py**: コマンドラインからの入力を受け付け、リポジトリ一覧生成プロセス全体を統括するエントリーポイント。
- **src/generate_repo_list/json_ld_template.json**: SEO用の構造化データ（JSON-LD）のテンプレートファイル。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関するメタ情報や表示用データを管理するモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報からSEO最適化されたマークダウン文字列を組み立てるモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリの `generated-docs/project-overview.md` から3行の概要を自動取得するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: README等から既存のバッジ情報を抽出・解析するモジュール。
- **src/generate_repo_list/repository_processor.py**: GitHub APIから取得したリポジトリデータをフィルタリング・分類・処理するモジュール。
- **src/generate_repo_list/seo_template.yml**: SEO対策用のメタタグやテンプレート設定を保持するファイル。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリの統計情報（言語比率や総数など）を計算するモジュール。
- **src/generate_repo_list/strings.yml**: アプリケーション内で使用される表示メッセージや文言を管理するファイル。
- **src/generate_repo_list/template_processor.py**: マークダウンやHTMLのテンプレートにデータを埋め込む処理を行うモジュール。
- **src/generate_repo_list/url_utils.py**: URLの構築や整形、検証を行うユーティリティモジュール。
- **test_project_overview.py**: プロジェクト概要取得機能の動作を検証するためのテストスクリプト。
- **tests/**: システム全体の単体テストおよび統合テストコードを格納するディレクトリ。

## 関数詳細説明
*(※各モジュール内の個別関数の詳細なシグネチャおよび戻り値の静的解析情報が指定されていないため、省略または代表的なエントリーポイントのみ記載します)*
- **generate_repo_list.py のメイン処理**: コマンドライン引数（`--username`, `--output`, `--limit`）を受け取り、設定の読み込み、GitHub APIを介したリポジトリ情報の取得、マークダウンへの出力までの一連のワークフローを統括します。

## 関数呼び出し階層ツリー
```
[関数呼び出し階層を明示的に構築するための静的トレース情報がソースコードから直接抽出されていないため、主要な処理フローの概念的階層を記載します]

generate_repo_list.py (エントリーポイント)
 ├── config_manager.py (設定読込)
 ├── repository_processor.py (リポジトリ情報取得・加工)
 │    ├── project_overview_fetcher.py (各リポジトリの概要取得)
 │    └── badge_generator.py / readme_badge_extractor.py (バッジ処理)
 ├── statistics_calculator.py (統計計算)
 └── markdown_generator.py (マークダウン出力生成)
```

---
Generated at: 2026-12-19 07:05:47 JST
