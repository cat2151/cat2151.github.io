Last updated: 2026-12-08

# Project Overview

## プロジェクト概要
- GitHub APIを使用してユーザーのリポジトリ情報を自動的に取得するシステムです。
- 取得した情報から、SEO最適化されたJekyll/GitHub Pages用のマークダウンファイルを生成します。
- 各リポジトリのプロジェクト概要やバッジ情報を自動取得して一覧ページに統合・表示します。

## 技術スタック
- フロントエンド: [該当なし（GitHub Pages / Markdown出力）]
- 音楽・オーディオ: [該当なし]
- 開発ツール: [Ruff (コードスタイル・リンター)]
- テスト: [pytest (Pythonのテストフレームワーク)]
- ビルドツール: [Jekyll (GitHub Pages用の静的サイトジェネレータ)]
- 言語機能: [Python (スクリプトおよびロジック実装)]
- 自動化・CI/CD: [GitHub Actions / .github_automation (リポジトリ内の各種自動化スクリプト)]
- 開発標準: [EditorConfig (コードフォーマットの統一)]

## ファイル階層ツリー
```
📄 .editorconfig
📁 .github_automation/
  📁 check_large_files/
    📖 README.md
    📄 check-large-files.toml
    📁 scripts/
      📄 check_large_files.py
📄 .gitignore
📄 LICENSE
📖 README.md
📄 _config.yml
📁 assets/
  📄 favicon-16x16.png
  📄 favicon-192x192.png
  📄 favicon-32x32.png
  📄 favicon-512x512.png
📄 debug_project_overview.py
📁 generated-docs/
🌐 googled947dc864c270e07.html
📖 index.md
📁 issue-notes/
  📖 22.md
📊 manifest.json
📄 pytest.ini
📄 requirements-dev.txt
📄 requirements.txt
📄 robots.txt
📄 ruff.toml
📁 src/
  📄 __init__.py
  📁 generate_repo_list/
    📄 __init__.py
    📄 badge_generator.py
    📄 config.yml
    📄 config_manager.py
    📄 date_formatter.py
    📄 generate_repo_list.py
    📊 json_ld_template.json
    📄 language_info.py
    📄 markdown_generator.py
    📄 project_overview_fetcher.py
    📄 readme_badge_extractor.py
    📄 repository_processor.py
    📄 seo_template.yml
    📄 statistics_calculator.py
    📄 strings.yml
    📄 template_processor.py
    📄 url_utils.py
📄 test_project_overview.py
📁 tests/
  📄 conftest.py
  📄 test_badge_generator_integration.py
  📄 test_check_large_files.py
  📄 test_config.py
  📄 test_date_formatter.py
  📄 test_environment.py
  📄 test_integration.py
  📄 test_markdown_generator.py
  📄 test_project_overview_fetcher.py
  📄 test_readme_badge_extractor.py
  📄 test_repository_processor.py
```

## ファイル詳細説明
- **googled947dc864c270e07.html**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧やプロジェクト情報を表示するためのGitHub Pages用メインマークダウンファイル。
- **requirements.txt**: 本番環境で使用するPythonパッケージの依存関係を定義するファイル。
- **requirements-dev.txt**: 開発およびテスト環境で使用するPythonパッケージの依存関係を定義するファイル。
- **ruff.toml**: Pythonのコードスタイルやリンターを設定するファイル。
- **pytest.ini**: テストフレームワークpytestの設定ファイル。
- **src/generate_repo_list/generate_repo_list.py**: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプト。
- **src/generate_repo_list/config_manager.py**: 設定ファイル（config.yml）の読み込みや管理を行うファイル。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報からMarkdownファイルを構築するファイル。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリからプロジェクト概要（3行説明）を外部取得するファイル。
- **src/generate_repo_list/repository_processor.py**: GitHub APIから取得した各リポジトリのデータを処理・フィルタリングするファイル。

## 関数詳細説明
- プロジェクト内の各関数の詳細なシグネチャおよび戻り値の定義情報が抽出されていないため、主要なモジュールファイルの存在と構成を基に機能の整理を行っています。各モジュール（`markdown_generator.py`, `project_overview_fetcher.py`, `repository_processor.py`等）は、それぞれMarkdown生成、概要の取得、リポジトリ情報の処理といった独立した責務を持っています。

## 関数呼び出し階層ツリー
```
[関数呼び出し関係の動的なトレース情報が取得されていないため、ツリー構造の定義はありません]
```

---
Generated at: 2026-12-08 07:07:14 JST
