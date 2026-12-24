Last updated: 2026-12-25

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成するシステムです。
- 各リポジトリの概要やバッジ、分類情報を整理して表示し、検索エンジンのインデックス化を促進してLLMの参照効率を向上させます。
- 各リポジトリの専用ドキュメントから3行のプロジェクト概要を自動取得・統合する拡張性の高い設計を採用しています。

## 技術スタック
- フロントエンド: [JekyllおよびGitHub Pagesを用いた静的サイト生成とマークダウンベースの表示]
- 音楽・オーディオ: [該当なし（オーディオ関連技術は使用していません）]
- 開発ツール: [Ruffによるコードスタイルの自動修正・チェックツール]
- テスト: [pytestによるPythonプログラムの単体・統合テスト環境]
- ビルドツール: [Pythonパッケージ管理（requirements.txt / requirements-dev.txt）]
- 言語機能: [Pythonによるデータ処理・API連携スクリプトの記述]
- 自動化・CI/CD: [ローカル開発重視の構成、およびGitHub Actionsを活用したリポジトリ自動管理]
- 開発標準: [.editorconfigによるコードフォーマットの統一ルール]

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
- **.editorconfig**: エディタ間でコードスタイルやインデントなどの設定を統一するための設定ファイル。
- **.github_automation/check_large_files/check-large-files.toml**: 大容量ファイルのチェックツールに関する設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: リポジトリ内の大容量ファイルを検出し、管理するためのスクリプト。
- **README.md**: プロジェクトの概要、利用方法、設定手順などを記載したメインのドキュメント。
- **_config.yml**: Jekyllのサイト全体の設定ファイル。
- **debug_project_overview.py**: プロジェクト概要の取得機能をデバッグ・検証するためのスクリプト。
- **googled947dc864c270e07.html**: Google Search Consoleの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧が表示されるGitHub Pagesのメインページ。
- **pytest.ini**: Pythonのテストフレームワーク（pytest）の設定ファイル。
- **requirements.txt**: 本番環境向けの依存ライブラリ一覧。
- **requirements-dev.txt**: 開発およびテスト環境向けの依存ライブラリ一覧。
- **robots.txt**: 検索エンジンのクローラー向けアクセス制御ファイル。
- **ruff.toml**: 高速なPython用リンター/フォーマッターであるRuffの設定ファイル。
- **src/generate_repo_list/badge_generator.py**: リポジトリのステータスや言語に応じたバッジを生成するモジュール。
- **src/generate_repo_list/config_manager.py**: `config.yml`などの設定ファイルを読み込み・管理するモジュール。
- **src/generate_repo_list/date_formatter.py**: リポジトリの更新日時などを整形するモジュール。
- **src/generate_repo_list/generate_repo_list.py**: GitHub APIを叩いてリポジトリ一覧を取得し、マークダウンを出力するメインのエントリポイント。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関する情報を管理・マッピングするモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報からSEO最適化されたマークダウンを構築するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリのドキュメントから3行のプロジェクト概要を抽出するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEからバッジ情報を抽出するモジュール。
- **src/generate_repo_list/repository_processor.py**: リポジトリデータのフィルタリングや分類処理を行うモジュール。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリ全体の統計情報（言語比率や総数など）を計算するモジュール。
- **src/generate_repo_list/template_processor.py**: SEOやJSON-LDなどのテンプレートを処理・展開するモジュール。
- **src/generate_repo_list/url_utils.py**: URLの構築や整形を行うユーティリティモジュール。
- **test_project_overview.py**: プロジェクト概要取得機能の動作を検証するためのテストスクリプト。
- **tests/**: 各種機能の単体・統合テストコード群。

## 関数詳細説明
*注：ソースコード内の具体的な関数詳細の抽象化情報が提供されていないため、主要モジュールの責務に基づく一般的な説明を省略し、提供されたデータ範囲に準拠します。各モジュールは設定管理、GitHub API連携、マークダウン生成、バッジ・概要抽出などの独立した責任を持っています。*

## 関数呼び出し階層ツリー
```
[関数間の直接的な呼び出し階層データは提供されていないため、全体の処理フローの概略を記載します]
generate_repo_list.py (メイン処理)
 ┣ config_manager.py (設定読み込み)
 ┣ repository_processor.py (リポジトリ情報の取得・分類)
 ┃  ┣ project_overview_fetcher.py (各リポジトリの概要取得)
 ┃  ┗ readme_badge_extractor.py (バッジ抽出)
 ┣ statistics_calculator.py (統計計算)
 ┗ markdown_generator.py (マークダウン出力生成)
```

---
Generated at: 2026-12-25 07:06:45 JST
