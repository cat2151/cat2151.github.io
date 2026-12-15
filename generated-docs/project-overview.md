Last updated: 2026-12-16

# Project Overview

## プロジェクト概要
- GitHub APIを使用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用にSEO最適化されたマークダウンファイルを生成します。
- 各リポジトリの `generated-docs/project-overview.md` から3行のプロジェクト説明を自動取得・集約し、検索エンジンでのインデックスを促進します。
- バッジ付きのリポジトリ表示や、アクティブ・アーカイブ・フォークによる分類機能を備えたローカル開発重視のシステムです。

## 技術スタック
- フロントエンド: [該当なし（GitHub Pages / Markdown / Jekyll ベースの静的サイト）]
- 音楽・オーディオ: [該当なし]
- 開発ツール: Ruff（コードスタイル自動修正・リントツール）、Pytest（テスト実行フレームワーク）
- テスト: Pytestを用いたPythonコードの単体・統合テスト
- ビルドツール: Python標準のスクリプト実行によるMarkdown生成・ビルド処理
- 言語機能: Python（スクリプトおよびコアロジック実装）
- 自動化・CI/CD: CI/CD不要のローカル開発重視の構成、および大容量ファイルチェック用スクリプト等の独自自動化ツール
- 開発標準: editorconfig（コードエディタ間のフォーマット統一）、ruff.toml（コードスタイルの標準化）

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
- **.editorconfig**: 複数エディタ間でコードのインデントや文字コードなどのコーディングスタイルを統一するための設定ファイル。
- **.github_automation/check_large_files/check_large_files.py**: リポジトリ内の大容量ファイルを検出し、管理をサポートするための自動化スクリプト。
- **.gitignore**: Gitの管理対象外とするファイルやディレクトリを指定する設定ファイル。
- **LICENSE**: プロジェクトの利用条項を定めたMITライセンスファイル。
- **README.md**: プロジェクトの概要、利用方法、設定手順などを記載したドキュメント。
- **_config.yml**: Jekyllサイト用の設定ファイル。
- **assets/**: ファビコンなどの静的アセットファイルを格納するディレクトリ。
- **debug_project_overview.py**: プロジェクト概要取得機能をデバッグ・検証するためのスクリプト。
- **googled947dc864c270e07.html**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧が出力されるメインのMarkdownファイル（Jekyll用）。
- **issue-notes/**: 開発時のIssueに関するノートやメモを格納するディレクトリ。
- **manifest.json**: PWAやブラウザ拡張などのためのWebアプリマニフェストファイル。
- **pytest.ini**: Pytestテストランナーの設定ファイル。
- **requirements.txt**: 本番環境向けのPython依存パッケージ一覧。
- **requirements-dev.txt**: 開発およびテスト環境向けのPython依存パッケージ一覧。
- **robots.txt**: 検索エンジンのクローラーに対するアクセス制御設定ファイル。
- **ruff.toml**: Ruffリインター・フォーマッターの設定ファイル。
- **src/generate_repo_list/generate_repo_list.py**: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプト。
- **src/generate_repo_list/config_manager.py**: 設定ファイル（config.yml）の読み込みや管理を行うモジュール。
- **src/generate_repo_list/badge_generator.py**: リポジトリ用のバッジを生成するモジュール。
- **src/generate_repo_list/date_formatter.py**: 日付フォーマットの変換や整形を行うモジュール。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関する情報を処理するモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報からMarkdownファイルを構築するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 外部リポジトリの `project-overview.md` から3行の概要をフェッチするモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEからバッジ情報を抽出するモジュール。
- **src/generate_repo_list/repository_processor.py**: GitHub APIから取得したリポジトリデータを処理・分類するモジュール。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリに関する統計情報を算出するモジュール。
- **src/generate_repo_list/template_processor.py**: テンプレートファイルとデータの結合処理を行うモジュール。
- **src/generate_repo_list/url_utils.py**: URLの生成や検証を行うユーティリティモジュール。
- **tests/**: 各モジュールの単体テストおよび統合テストスクリプトを格納するディレクトリ。

## 関数詳細説明
*(※提供されたプロジェクト情報において詳細な関数シグネチャの抽出が限定的なため、主要スクリプトの代表的な機能概要を記載します)*
- **generate_repo_list (generate_repo_list.py)**: 
  - 役割: コマンドライン引数を受け取り、GitHub APIからのデータ取得からMarkdown出力までの一連のワークフローを統括するメイン関数。
  - 引数: ユーザー名、出力先パス、制限数などのCLIオプション。
  - 戻り値: なし（ファイル出力）
- **fetch_project_overview (project_overview_fetcher.py)**:
  - 役割: 指定されたリポジトリのURLからプロジェクト概要ファイルをリモート取得し、対象セクションの3行を抽出する関数。
  - 引数: リポジトリ情報、設定パラメータ。
  - 戻り値: 抽出された3行のテキスト（または取得失敗時のデフォルト値）。

## 関数呼び出し階層ツリー
```
main (generate_repo_list.py)
 ┣ config_manager.load_config (config_manager.py)
 ┣ repository_processor.process_repositories (repository_processor.py)
 ┃  ┣ project_overview_fetcher.fetch (project_overview_fetcher.py)
 ┃  ┣ readme_badge_extractor.extract (readme_badge_extractor.py)
 ┃  ┗ statistics_calculator.calculate (statistics_calculator.py)
 ┗ markdown_generator.generate (markdown_generator.py)
    ┗ template_processor.render (template_processor.py)
```

---
Generated at: 2026-12-16 07:08:17 JST
