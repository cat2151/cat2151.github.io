Last updated: 2026-12-26

# Project Overview

## プロジェクト概要
- GitHub APIを使用してユーザーのリポジトリ情報を自動取得するシステムです。
- 取得した情報をもとに、JekyllベースのGitHub Pagesサイト用のSEO最適化されたマークダウンを生成します。
- 各リポジトリの概要やバッジ、分類情報を整理して一覧表示することで、検索エンジンのインデックス登録を促進します。

## 技術スタック
- フロントエンド: Jekyll / GitHub Pages (マークダウンベースの静的サイト生成とホスティング)
- 音楽・オーディオ: [該当なし]
- 開発ツール: Python, Ruff (コードスタイル・リンター管理)
- テスト: pytest (Python向けテストフレームワーク)
- ビルドツール: Python標準のパッケージ管理 (requirements.txt / requirements-dev.txt)
- 言語機能: Python 3 (型ヒント、モジュール分割による構造化)
- 自動化・CI/CD: ローカル開発重視の構成 (GitHub Actions等の複雑な自動化を排除)
- 開発標準: editorconfig, ruff.tomlによるコード品質・フォーマットの統一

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
- **googled947dc864c270e07.html**: Google Search Consoleの所有権確認用HTMLファイルです。
- **index.md**: 生成されたリポジトリ一覧やコンテンツを表示するJekyll用のメインマークダウンファイルです。
- **src/generate_repo_list/generate_repo_list.py**: リポジトリ一覧生成プロセスのエントリーポイントとなるメインスクリプトです。
- **src/generate_repo_list/config_manager.py**: 設定ファイル（config.yml）の読み込みや管理を行うモジュールです。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリの指定ファイルからプロジェクト概要を自動取得するモジュールです。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報をもとにSEO最適化されたマークダウンを構築するモジュールです。
- **src/generate_repo_list/badge_generator.py**: リポジトリ用のバッジ要素を生成するモジュールです。
- **src/generate_repo_list/repository_processor.py**: 各リポジトリデータのフィルタリングや加工処理を担うモジュールです。

## 関数詳細説明
*提供されたプロジェクト情報内において、具体的な個別の関数定義およびシグネチャの詳述データが限定的なため、主要モジュールの主要な役割を記載します。*
- **main (generate_repo_list.py)**:
  - 役割: コマンドライン引数を解析し、リポジトリ一覧の取得からマークダウン出力までの全体フローを統括する。
  - 引数: コマンドライン引数（--username, --output, --limit等）
  - 戻り値: なし（ファイル出力）
- **fetch_project_overview (project_overview_fetcher.py)**:
  - 役割: 指定されたリポジトリのURLからプロジェクト概要（3行説明）を安全に取得する。
  - 引数: リポジトリ情報、設定パラメータ
  - 戻り値: 抽出された文字列リストまたはマークダウン形式の概要

## 関数呼び出し階層ツリー
```
[関数呼び出し階層情報はありません]
```

---
Generated at: 2026-12-26 07:06:15 JST
