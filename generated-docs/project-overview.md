Last updated: 2026-12-17

# Project Overview

## プロジェクト概要
- GitHub APIを使用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用にマークダウンを生成します。
- 各リポジトリのプロジェクト概要を自動取得・表示することで、SEO最適化とLLMによる参照の効率化を支援します。
- バッジ付き表示やアクティブ・アーカイブ・フォークによる分類機能を備えたローカル開発重視のシステムです。

## 技術スタック
- フロントエンド: [該当なし（Jekyll/GitHub Pages出力）]
- 音楽・オーディオ: [該当なし]
- 開発ツール: Ruff (コードスタイル自動修正・リンター), EditorConfig (エディタ設定の統一)
- テスト: Pytest (Python用テストフレームワーク)
- ビルドツール: [該当なし]
- 言語機能: Python (コアロジック), YAML/Markdown (設定およびドキュメント・出力形式)
- 自動化・CI/CD: GitHub Actions (リポジトリ内の `.github_automation` による大規模ファイルチェックなど)
- 開発標準: `.editorconfig` や `ruff.toml` によるコーディング規約の統一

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
- **.editorconfig**: プロジェクト全体でコードのエディタ設定（インデントや文字コードなど）を統一するための設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: リポジトリ内の大きすぎるファイルを検出し、管理するための自動化スクリプト。
- **README.md**: プロジェクトの概要、利用方法、設定手順などを記載したメインのドキュメント。
- **_config.yml**: Jekyllサイト用の設定ファイル。
- **assets/**: ファビコンなどの静的アセットファイルを格納するディレクトリ。
- **debug_project_overview.py**: プロジェクト概要取得機能をデバッグするためのスクリプト。
- **generated-docs/**: 生成されたドキュメントやプロジェクト概要関連のファイルを格納するディレクトリ。
- **googled947dc864c270e07.html**: Google Search Consoleなどのサイト認証用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧が出力される、GitHub Pagesのトップページ用マークダウン。
- **manifest.json**: Webアプリマニフェストファイル。
- **pytest.ini**: Pytestの動作設定ファイル。
- **requirements.txt**: 本番環境用のPythonパッケージ依存関係リスト。
- **requirements-dev.txt**: 開発・テスト用のPythonパッケージ依存関係リスト。
- **robots.txt**: 検索エンジンクローラー向けのアクセス制御ファイル。
- **ruff.toml**: Pythonのリンター/フォーマッターであるRuffの設定ファイル。
- **src/generate_repo_list/generate_repo_list.py**: リポジトリ一覧生成プロセスのエントリーポイントとなるメインスクリプト。
- **src/generate_repo_list/badge_generator.py**: リポジトリのステータスや言語に応じたバッジを生成するモジュール。
- **src/generate_repo_list/config_manager.py**: `config.yml`などの設定ファイルを読み込み・管理するモジュール。
- **src/generate_repo_list/date_formatter.py**: 日付データのフォーマット処理を行うモジュール。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関する情報を処理するモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報からMarkdown形式のテキストを生成するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 外部リポジトリからプロジェクト概要（3行説明）をAPI経由で取得するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEからバッジ情報を抽出するモジュール。
- **src/generate_repo_list/repository_processor.py**: GitHub APIから取得したリポジトリデータを加工・整理するモジュール。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリに関する統計情報を計算するモジュール。
- **src/generate_repo_list/template_processor.py**: テンプレートファイルとデータの結合処理を行うモジュール。
- **src/generate_repo_list/url_utils.py**: URLの生成やバリデーションなど、URL関連のユーティリティモジュール。
- **tests/**: 各モジュールの動作を検証するためのテストコード群を格納するディレクトリ。

## 関数詳細説明
*(提供された情報に詳細な関数シグネチャの抽出結果が含まれていないため、主要スクリプト群における一般的な役割ベースの記載を省略し、ハルシネーション防止の観点から記載を控えます)*

## 関数呼び出し階層ツリー
```
[関数間の呼び出し関係を特定するための静的解析データが十分でないため、ツリーの生成を省略します]
```

---
Generated at: 2026-12-17 07:06:26 JST
