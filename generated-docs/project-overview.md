Last updated: 2026-12-24

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成するシステムです。
- 各リポジトリの概要やバッジ、統計情報を統合し、SEOに最適化された見やすいリポジトリ一覧ページを構築します。
- 生成されたページを通じて検索エンジンのインデックス登録を促進し、LLM等の外部ツールからのリポジトリ参照をスムーズにします。

## 技術スタック
- フロントエンド: [該当なし（Jekyll等のGitHub Pages環境で静的サイトとしてレンダリング）]
- 音楽・オーディオ: [該当なし]
- 開発ツール: [Ruff（コードスタイル自動修正・リント）、Git / GitHub（バージョン管理・GitHub API連携）]
- テスト: [pytest（Python向けのテストフレームワークによる単体および統合テスト）]
- ビルドツール: [Python 標準のパッケージ管理機能（pip, requirements.txt による依存関係管理）]
- 言語機能: [Python 3（コアロジックおよび自動生成スクリプトの実装言語）]
- 自動化・CI/CD: [ローカル開発重視の構成、GitHub Actions（関連プロジェクト含む連携）]
- 開発標準: [EditorConfig（コードフォーマットの統一）、ruff.toml / pytest.ini（ツール設定の標準化）]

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
  📁 22.md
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
- **`.editorconfig`**: 異なるエディタ間でのコーディングスタイル（インデントや文字コード等）を統一するための設定ファイルです。
- **`.github_automation/check_large_files/`**: 大容量ファイルの混入をチェックする自動化スクリプトや設定、説明書を格納するディレクトリです。
- **`README.md`**: プロジェクト全体の目的、使い方、設定方法などを記載したメインの説明書です。
- **`_config.yml`**: GitHub Pages（Jekyll）のサイト全体の設定ファイルです。
- **`assets/`**: ファビコンなどの静的アセットファイルを格納するディレクトリです。
- **`debug_project_overview.py`**: プロジェクト概要の取得機能をデバッグ・検証するためのスクリプトです。
- **`googled947dc864c270e07.html`**: Google Search Consoleなどの所有権確認用HTMLファイルです。
- **`index.md`**: 生成されたリポジトリ一覧やコンテンツが表示されるメインのマークダウンファイルです。
- **`manifest.json`**: Webアプリのマニフェストファイルで、PWA対応やメタデータ定義を行います。
- **`pytest.ini`**: Pythonのテストフレームワーク `pytest` の動作設定ファイルです。
- **`requirements.txt` / `requirements-dev.txt`**: 本番環境および開発・テスト環境で使用するPythonパッケージの依存関係リストです。
- **`robots.txt`**: 検索エンジンのクローラーに対するアクセス制御ルールを定義するファイルです。
- **`ruff.toml`**: 高速なPython用リンター・フォーマッターである `Ruff` の設定ファイルです。
- **`src/generate_repo_list/`**: GitHub APIを使用したリポジトリ情報収集やマークダウン生成のコアロジックを格納するパッケージディレクトリです。
  - `badge_generator.py`: リポジトリ用バッジの生成を行います。
  - `config_manager.py`: 設定ファイル（config.yml）の読み込みと管理を行います。
  - `date_formatter.py`: 日付や日時のフォーマット処理を行います。
  - `generate_repo_list.py`: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプトです。
  - `language_info.py`: プログラミング言語に関する情報のマッピングや管理を行います。
  - `markdown_generator.py`: 収集したデータを基にSEO最適化されたマークダウン文字列を生成します。
  - `project_overview_fetcher.py`: 各リポジトリからプロジェクト概要（3行説明）をリモート取得します。
  - `readme_badge_extractor.py`: READMEからバッジ情報を抽出します。
  - `repository_processor.py`: リポジトリごとのデータ処理やフィルタリングを制御します。
  - `statistics_calculator.py`: リポジトリ全体の統計情報（言語の割合や件数など）を計算します。
  - `template_processor.py`: テンプレートファイルへのデータ埋め込み処理を行います。
  - `url_utils.py`: URLの構築や検証などのユーティリティ関数を提供します。
- **`tests/`**: 各種モジュールに対する単体テストおよび統合テストスクリプトを格納するディレクトリです。

## 関数詳細説明
※提供された情報に基づき、ソースコード内の具体的な関数詳細（引数・戻り値等）は詳細な静的解析結果が得られなかったため記載を省略します。各スクリプトは上記ファイル詳細説明に記載された役割に沿ってモジュール化されています。

## 関数呼び出し階層ツリー
```
[関数間の呼び出し関係のデータが提供されていないため省略]
```

---
Generated at: 2026-12-24 07:06:56 JST
