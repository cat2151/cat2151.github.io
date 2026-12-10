Last updated: 2026-12-11

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成します。
- 各リポジトリの概要やバッジ情報を抽出し、SEO最適化された見やすいリポジトリ一覧ページを構築します。
- 検索エンジンのクロール性を向上させ、LLMなどの外部ツールからのリポジトリ参照をスムーズにするシステムです。

## 技術スタック
- フロントエンド: [該当なし]
- 音楽・オーディオ: [該当なし]
- 開発ツール: Python、pip、pytest、Ruff（コードスタイル自動修正）
- テスト: pytest（単体・統合テストの実行）
- ビルドツール: Jekyll（GitHub Pages向けの静的サイトジェネレーター）
- 言語機能: Python標準ライブラリおよびYAML/Markdownパース機能
- 自動化・CI/CD: GitHub Actions（ワークフローによる自動化対応）
- 開発標準: Ruffによるコード品質管理・統一ルールの適用

## ファイル階層ツリー
```
📁 .github_automation/
  📁 check_large_files/
    📖 README.md
    📄 check-large-files.toml
    📁 scripts/
      📄 check_large_files.py
📁 assets/
  📄 favicon-16x16.png
  📄 favicon-192x192.png
  📄 favicon-32x32.png
  📄 favicon-512x512.png
📁 generated-docs/
📁 issue-notes/
  📖 22.md
📁 src/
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
📄 .editorconfig
📄 .gitignore
📄 LICENSE
📖 README.md
📄 _config.yml
📄 debug_project_overview.py
🌐 googled947dc864c270e07.html
📖 index.md
📊 manifest.json
📄 pytest.ini
📄 requirements-dev.txt
📄 requirements.txt
📄 robots.txt
📄 ruff.toml
📄 test_project_overview.py
```

## ファイル詳細説明
- **src/generate_repo_list/generate_repo_list.py**: GitHub APIを呼び出し、リポジトリ一覧の生成プロセス全体の制御を行うメインスクリプト。
- **src/generate_repo_list/badge_generator.py**: リポジトリのステータスや言語に応じたバッジを生成するモジュール。
- **src/generate_repo_list/config_manager.py**: 設定ファイル（config.ymlなど）の読み込みや設定値の管理を行うモジュール。
- **src/generate_repo_list/date_formatter.py**: 日付データのフォーマット変換処理を行うモジュール。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関する情報のマッピングや取得を行うモジュール。
- **src/generate_repo_list/markdown_generator.py**: 収集したリポジトリ情報からSEO最適化されたMarkdownファイルを構築するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリのドキュメントからプロジェクト概要の3行説明を外部取得するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEファイルから既存のバッジ情報を抽出するモジュール。
- **src/generate_repo_list/repository_processor.py**: 取得したリポジトリデータのフィルタリングや分類処理を行うモジュール。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリ全体の統計情報を計算するモジュール。
- **src/generate_repo_list/template_processor.py**: MarkdownやSEO向けテンプレートのレンダリング処理を行うモジュール。
- **src/generate_repo_list/url_utils.py**: URLの検証や整形を行うユーティリティモジュール。
- **googled947dc864c270e07.html**: Google Search Consoleの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧が表示されるJekyll用のメインマークダウンファイル。

## 関数詳細説明
- 提供された情報内において個別の関数仕様が詳細に定義されていないため、ハルシネーション防止の観点から詳細説明は省略します。

## 関数呼び出し階層ツリー
```
[関数間の呼び出し関係を特定できる詳細な静的解析情報がないため省略]
```

---
Generated at: 2026-12-11 07:08:18 JST
