Last updated: 2026-12-04

# Project Overview

## プロジェクト概要
- GitHub APIを使用してユーザーのリポジトリ情報を自動的に取得し、JekyllベースのGitHub Pages用に整理されたマークダウンを生成するシステムです。
- 各リポジトリの個別ファイルからプロジェクトの概要やバッジ情報を抽出し、SEO最適化された一覧ページを構築します。
- 生成されたページを公開することで、検索エンジンのクロール性を高め、外部のLLMなども含めたリポジトリ情報の参照や検索をスムーズにします。

## 技術スタック
- フロントエンド: [該当なし（Jekyll/GitHub Pagesによる静的サイト生成）]
- 音楽・オーディオ: [該当なし]
- 開発ツール: [Ruff（コードスタイル自動修正・リンター）、Git（バージョン管理）]
- テスト: [pytest（Pythonのテストフレームワーク）]
- ビルドツール: [Pythonビルド・スクリプト実行環境]
- 言語機能: [Python（主要な処理・スクリプト言語）、Markdown（出力・ドキュメント用）]
- 自動化・CI/CD: [.github_automation/ による大容量ファイルチェックなどの独自自動化スクリプト]
- 開発標準: [.editorconfig（コードフォーマットの標準化）、ruff.toml（リンター・フォーマッター設定）]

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
- **.editorconfig**: プロジェクト全体でコードのエディタ設定（インデントや文字コードなど）を統一するための設定ファイル。
- **.github_automation/**: 開発やメンテナンスを補助するための自動化スクリプトや設定を集約したディレクトリ。
- **.gitignore**: Gitのバージョン管理対象外とするファイルやディレクトリを指定するファイル。
- **LICENSE**: プロジェクトの利用ライセンス（MITライセンス）を記載したファイル。
- **README.md**: プロジェクトの概要、利用方法、設定などを説明するメインドキュメント。
- **_config.yml**: Jekyllサイト用の設定ファイル。
- **assets/**: ファビコンなどの静的アセット画像を格納するディレクトリ。
- **debug_project_overview.py**: プロジェクト概要取得機能をデバッグ・検証するためのスクリプトファイル。
- **generated-docs/**: 自動生成されたドキュメント類を格納するディレクトリ。
- **googled947dc864c270e07.html**: Google Search Consoleなどのサイト認証用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧やSEO対応コンテンツを表示するメインのマークダウンファイル。
- **issue-notes/**: 開発の進捗やIssueに関するノートをまとめたディレクトリ。
- **manifest.json**: Webアプリマニフェストファイル。
- **pytest.ini**: テストフレームワークpytestの設定ファイル。
- **requirements-dev.txt**: 開発・テスト環境用のPython依存パッケージ一覧。
- **requirements.txt**: 本番環境用のPython依存パッケージ一覧。
- **robots.txt**: 検索エンジンのクローラー向け制御ファイル。
- **ruff.toml**: Pythonのコードリンター/フォーマッターであるRuffの設定ファイル。
- **src/generate_repo_list/**: リポジトリ一覧生成のコアロジックを格納するパッケージディレクトリ。
  - **badge_generator.py**: リポジトリのバッジやステータス表示を生成するモジュール。
  - **config_manager.py**: `config.yml`などの設定ファイルを読み込み・管理するモジュール。
  - **date_formatter.py**: 日付フォーマットの変換や整形を行うモジュール。
  - **generate_repo_list.py**: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプト。
  - **language_info.py**: プログラミング言語に関する情報を扱うモジュール。
  - **markdown_generator.py**: 取得したデータからマークダウン文書を組み立てるモジュール。
  - **project_overview_fetcher.py**: 外部リポジトリからプロジェクト概要を安全に取得・抽出するモジュール。
  - **readme_badge_extractor.py**: READMEからバッジ情報を抽出するモジュール。
  - **repository_processor.py**: 各リポジトリの情報を解析・処理するモジュール。
  - **statistics_calculator.py**: リポジトリ群の統計情報を計算するモジュール。
  - **template_processor.py**: MarkdownやJSONなどのテンプレート処理を行うモジュール。
  - **url_utils.py**: URLの構築や検証を行うユーティリティモジュール。
- **tests/**: 各種機能の単体テスト・結合テストスクリプトを格納するディレクトリ。

## 関数詳細説明
*注記：ソースコード内の詳細な関数定義データが提供されていないため、構成要素として固有の関数定義抽出は省略または該当ファイルごとの処理委譲となります。*

## 関数呼び出し階層ツリー
```
[関数間の呼び出し関係を特定するデータが十分ではないためツリー非表示]
```

---
Generated at: 2026-12-04 07:09:00 JST
