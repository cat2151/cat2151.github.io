Last updated: 2026-12-07

# Project Overview

## プロジェクト概要
- GitHub APIを使用してユーザーのリポジトリ情報を自動的に取得するシステムです。
- 取得した情報から、SEO最適化されたJekyll/GitHub Pages用のマークダウンファイルを生成します。
- 各リポジトリの概要やバッジ、分類を一覧ページにまとめて表示し、検索エンジンのインデックスやLLMの参照を効率化します。

## 技術スタック
- フロントエンド: [Jekyll / GitHub Pages（マークダウンおよびHTMLによる静的サイト配信）]
- 音楽・オーディオ: [該当なし]
- 開発ツール: [Ruff（コードスタイル自動修正・リントツール）]
- テスト: [pytest（Pythonのテストフレームワーク）]
- ビルドツール: [Python標準ビルド・パッケージ管理（pipによる依存関係管理）]
- 言語機能: [Python 3（コアロジック実装言語）]
- 自動化・CI/CD: [GitHub Actions / ローカル自動化スクリプト（大容量ファイルチェックなど）]
- 開発標準: [EditorConfig（コードフォーマットの統一）]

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
- **README.md**: プロジェクトの概要、利用方法、設定手順などを記載したドキュメントファイル。
- **_config.yml**: Jekyllサイト用の設定ファイル。
- **googled947dc864c270e07.html**: Google Search Consoleの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧を表示するGitHub Pages用のメインページ。
- **manifest.json**: PWA対応やメタデータ定義のためのWebアプリマニフェストファイル。
- **pytest.ini**: pytestの動作設定を行う設定ファイル。
- **requirements.txt**: 本番環境で必要なPythonパッケージの依存関係定義ファイル。
- **requirements-dev.txt**: 開発およびテスト環境で必要なPythonパッケージの依存関係定義ファイル。
- **robots.txt**: 検索エンジンのクローラーに対するアクセス制御ルール定義ファイル。
- **ruff.toml**: PythonのコードリントおよびフォーマットツールであるRuffの設定ファイル。
- **src/generate_repo_list/generate_repo_list.py**: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプト。
- **src/generate_repo_list/config_manager.py**: 設定ファイル（config.yml）の読み込みや管理を行うモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリからプロジェクト概要の3行説明を外部取得するモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報からSEO最適化されたMarkdownを生成するモジュール。
- **src/generate_repo_list/repository_processor.py**: GitHub APIからのデータ取得やリポジトリの処理・分類を行うモジュール。
- **src/generate_repo_list/badge_generator.py**: リポジトリ表示用のバッジを生成するモジュール。
- **src/generate_repo_list/date_formatter.py**: 日付のフォーマット変換を行うモジュール。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関する情報を処理するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEからバッジ情報を抽出するモジュール。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリの統計情報を計算するモジュール。
- **src/generate_repo_list/template_processor.py**: テンプレートを用いた文字列置換や整形を行うモジュール。
- **src/generate_repo_list/url_utils.py**: URLの生成や検証を行うユーティリティモジュール。

## 関数詳細説明
*提供された情報内において具体的な関数仕様の詳細定義が特定できないため、ハルシネーション防止の観点から記載を省略します。*

## 関数呼び出し階層ツリー
```
[関数間の呼び出し関係はソースコードの静的解析情報が不十分なため省略します]
```

---
Generated at: 2026-12-07 07:06:37 JST
