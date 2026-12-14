Last updated: 2026-12-15

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成します。
- 各リポジトリの概要やバッジ情報を自動抽出し、検索エンジンのクロール最適化とLLMによる参照効率の向上を支援します。
- アクティブ・アーカイブ・フォークでの分類表示や、ローカル開発を重視したCI/CD不要のシンプルな構成を採用しています。

## 技術スタック
- フロントエンド: 該当なし（静的サイトジェネレーターのJekyllを使用）
- 音楽・オーディオ: 該当なし
- 開発ツール: Ruff（コードスタイル自動修正・リント）、Git（バージョン管理）
- テスト: Pytest（Python用テストフレームワーク）
- ビルドツール: 該当なし（Pythonスクリプトによる直接生成）
- 言語機能: Python 3（メイン処理スクリプト）
- 自動化・CI/CD: ローカル実行重視の構成（GitHub Actions等は未使用）
- 開発標準: editorconfig、ruff.toml（コード品質・統一ルール管理）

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
  📁 conftest.py
  📁 test_badge_generator_integration.py
  📁 test_check_large_files.py
  📁 test_config.py
  📁 test_date_formatter.py
  📁 test_environment.py
  📁 test_integration.py
  📁 test_markdown_generator.py
  📁 test_project_overview_fetcher.py
  📁 test_readme_badge_extractor.py
  📁 test_repository_processor.py
```

## ファイル詳細説明
- **.editorconfig**: エディター間で一貫したコーディングスタイルを維持するための設定ファイル。
- **.github_automation/check-large-files/scripts/check_large_files.py**: 大容量ファイルの混入をチェックする自動化スクリプト。
- **.gitignore**: Git管理から除外するファイルやディレクトリを指定する設定ファイル。
- **LICENSE**: プロジェクトのライセンス情報（MITライセンス）を記載したファイル。
- **README.md**: プロジェクトの概要や使用方法を説明するドキュメント。
- **_config.yml**: Jekyllサイト用の全体設定ファイル。
- **assets/**: ファビコンなどの静的アセットファイルを格納するディレクトリ。
- **debug_project_overview.py**: プロジェクト概要取得機能の動作をデバッグするためのスクリプト。
- **generated-docs/**: 自動生成されたドキュメント類を格納するディレクトリ。
- **googled947dc864c270e07.html**: Google Search Consoleの所有権確認用HTMLファイル。
- **index.md**: GitHub Pagesのトップページとなるマークダウンファイル（リポジトリ一覧が表示される）。
- **issue-notes/**: 開発時の課題やメモに関する記録を格納するディレクトリ。
- **manifest.json**: Webアプリマニフェストファイル。
- **pytest.ini**: Pytestの実行環境・オプション設定ファイル。
- **requirements.txt**: 本番環境用のPython依存パッケージリスト。
- **requirements-dev.txt**: 開発およびテスト用のPython依存パッケージリスト。
- **robots.txt**: 検索エンジンクローラーのアクセス制御設定ファイル。
- **ruff.toml**: Ruff（リンター/フォーマッター）の設定ファイル。
- **src/generate_repo_list/**: リポジトリ一覧生成システムのコアロジックを格納するパッケージ。
- **src/generate_repo_list/badge_generator.py**: リポジトリ用バッジのHTML/Markdownを生成するモジュール。
- **src/generate_repo_list/config.yml**: プロジェクト概要取得などの技術的パラメータ設定ファイル。
- **src/generate_repo_list/config_manager.py**: 設定ファイルの読み込みや管理を行うモジュール。
- **src/generate_repo_list/date_formatter.py**: 日付フォーマットの変換処理を行うモジュール。
- **src/generate_repo_list/generate_repo_list.py**: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプト。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関する情報を管理するモジュール。
- **src/generate_repo_list/markdown_generator.py**: リポジトリ一覧のマークダウン文書を構築するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 外部リポジトリからプロジェクト概要を取得するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEからバッジ情報を抽出するモジュール。
- **src/generate_repo_list/repository_processor.py**: 各リポジトリのデータ処理・分類を行うモジュール。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリに関する統計情報を算出するモジュール。
- **src/generate_repo_list/strings.yml**: 表示メッセージや文言を管理するリソースファイル。
- **src/generate_repo_list/template_processor.py**: テンプレートファイルとデータの結合処理を行うモジュール。
- **src/generate_repo_list/url_utils.py**: URLの構築や検証に関するユーティリティモジュール。
- **test_project_overview.py**: プロジェクト概要機能の単体・結合テストスクリプト。
- **tests/**: システム全体のテストコード群を格納するディレクトリ。

## 関数詳細説明
*注記：詳細なコード上の関数実装情報が提供されていないため、関数詳細説明および呼び出し階層は省略します。*

## 関数呼び出し階層ツリー
```
[関数間の呼び出し関係を特定できる詳細な関数情報が存在しないため、階層ツリーは未作成です]
```

---
Generated at: 2026-12-15 07:07:58 JST
