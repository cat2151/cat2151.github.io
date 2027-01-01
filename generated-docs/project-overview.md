Last updated: 2027-01-02

# Project Overview

## プロジェクト概要
- GitHub APIを使用してユーザーのリポジトリ情報を自動取得し、SEO最適化されたJekyll/GitHub Pages用のマークダウンファイルを生成します。
- 各リポジトリの `project-overview.md` から3行説明を自動抽出してリストに組み込み、検索エンジンのクロール対策やLLMの参照効率を向上させます。
- バッジ付き表示やアクティブ・アーカイブ・フォークによる分類機能を備え、ローカル実行重視で手軽にドキュメントを更新できます。

## 技術スタック
- フロントエンド: [該当なし]
- 音楽・オーディオ: [該当なし]
- 開発ツール: [Ruff (コードスタイル自動修正・リント)、pytest (テスト実行)、Git/GitHub (ソースコード管理・API)]
- テスト: [pytest (単体テスト・結合テストフレームワーク)]
- ビルドツール: [Jekyll (GitHub Pages用静的サイトジェネレーター)、Python標準ビルド/スクリプト実行]
- 言語機能: [Python (コアロジック実装言語)、Markdown (ドキュメント・出力生成用言語)、YAML/JSON (設定ファイル・テンプレート用)]
- 自動化・CI/CD: [.github_automation (ローカルスクリプト等による一部自動化、CI/CD不要のローカル開発重視)]
- 開発標準: [EditorConfig (コードフォーマット標準化)、Ruff設定 (ruff.tomlによるコード品質ルール統一)]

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
- **.editorconfig**: 複数エディタ間でコードスタイル（インデントや文字コードなど）を統一するための設定ファイル。
- **.github_automation/check_large_files/check-large-files.toml**: 大容量ファイルのチェックツールに関する設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: リポジトリ内の大きすぎるファイルを検出し管理するためのスクリプト。
- **.gitignore**: Gitのバージョン管理から除外するファイルやディレクトリを指定する設定ファイル。
- **LICENSE**: プロジェクトの利用ライセンス（MIT License）を記載したファイル。
- **README.md**: プロジェクトの概要、利用方法、設定手順などを記載したメインのドキュメントファイル。
- **_config.yml**: Jekyll（GitHub Pages）サイト全体の挙動やメタデータを定義する設定ファイル。
- **assets/**: ファビコンなどの静的アセット画像を格納するディレクトリ。
- **debug_project_overview.py**: プロジェクト概要取得機能をデバッグ・検証するための実行用スクリプト。
- **generated-docs/**: 生成されたドキュメント類を格納するディレクトリ。
- **googled947dc864c270e07.html**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧やSEO最適化されたコンテンツを表示するJekyll用のマークダウンページ。
- **issue-notes/**: 開発時の課題やメモに関する記録を格納するディレクトリ。
- **manifest.json**: Webアプリマニフェストファイル。
- **pytest.ini**: pytestテストフレームワークの動作設定を定義するファイル。
- **requirements-dev.txt**: 開発およびテスト時に必要なPythonパッケージの依存関係リスト。
- **requirements.txt**: 本番実行時に必要なPythonパッケージの依存関係リスト。
- **robots.txt**: 検索エンジンクローラーに対するアクセスの制御・指示を定義するファイル。
- **ruff.toml**: Ruff（リンター/フォーマッター）のルールや挙動を定義する設定ファイル。
- **src/generate_repo_list/badge_generator.py**: リポジトリ用のバッジを生成するモジュール。
- **src/generate_repo_list/config.yml**: プロジェクト概要取得などの技術的パラメータを定義する設定ファイル。
- **src/generate_repo_list/config_manager.py**: 各種設定値やパラメータの読み込み・管理を行うモジュール。
- **src/generate_repo_list/date_formatter.py**: 日付フォーマットの変換・整形処理を行うモジュール。
- **src/generate_repo_list/generate_repo_list.py**: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプト。
- **src/generate_repo_list/json_ld_template.json**: 構造化データ（JSON-LD）用のテンプレートファイル。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関する情報を処理・マッピングするモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報からMarkdownコンテンツを構築するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリの `project-overview.md` から3行説明を自動取得するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEファイルからバッジ情報を抽出するモジュール。
- **src/generate_repo_list/repository_processor.py**: GitHub APIからのデータ取得やリポジトリの分類・処理を行うモジュール。
- **src/generate_repo_list/seo_template.yml**: SEO最適化用のメタデータテンプレートファイル。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリや言語に関する統計情報を計算するモジュール。
- **src/generate_repo_list/strings.yml**: UI表示メッセージや文言を一元管理するファイル。
- **src/generate_repo_list/template_processor.py**: 各種テンプレートとデータをバインドして加工するモジュール。
- **src/generate_repo_list/url_utils.py**: URLの生成や検証、整形を行うユーティリティモジュール。
- **test_project_overview.py**: プロジェクト概要取得機能の単体/結合テストファイル。
- **tests/**: 各機能（バッジ生成、設定、フォーマット、リポジトリ処理など）のテストコードを格納するディレクトリ。

## 関数詳細説明
- *（プロジェクト情報から具体的な関数シグネチャ・引数・戻り値が詳細に抽出されていないため、ハルシネーション防止の観点から省略します）*

## 関数呼び出し階層ツリー
```
*（実際の関数間呼び出し関係が明確に特定されていないため、ハルシネーション防止の観点から省略します）*
```

---
Generated at: 2027-01-02 07:06:09 JST
