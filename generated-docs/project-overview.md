Last updated: 2026-12-30

# Project Overview

## プロジェクト概要
- GitHub APIを使用してユーザーのリポジトリ情報を自動的に取得し、JekyllベースのGitHub Pages用にSEO最適化されたマークダウン一覧を生成します。
- 各リポジトリの `generated-docs/project-overview.md` から3行のプロジェクト概要を自動取得して一覧に組み込みます。
- 生成されたリポジトリ一覧ページにより、検索エンジンのインデックス登録を促進し、LLM等の外部参照効率を向上させます。

## 技術スタック
- フロントエンド: JekyllベースのGitHub PagesとマークダウンフォーマットによるシンプルなWebページ表示
- 音楽・オーディオ: 該当なし（オーディオ関連技術は使用していません）
- 開発ツール: Ruffによるコードスタイル自動修正・チェックツール
- テスト: PytestによるPythonコードの単体および統合テスト
- ビルドツール: Pythonスクリプトによる静的マークダウンファイル生成処理
- 言語機能: 型ヒントや構造化設定を活用したPythonによるバックエンド処理
- 自動化・CI/CD: ローカル開発重視の構成（CI/CD不要の軽量な実行環境）
- 開発標準: editorconfigやRuff設定によるコード品質とスタイルの統一管理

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
- **.editorconfig**: エディタ間でのコードスタイルやインデント設定の統一を定義するファイル。
- **.github_automation/check-large-files.toml**: 大容量ファイルのチェックに関する設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: リポジトリ内の巨大ファイルを検出・検証する自動化スクリプト。
- **.gitignore**: Gitの管理対象外とするファイルやディレクトリを指定するファイル。
- **LICENSE**: プロジェクトのライセンス（MIT）を定義するファイル。
- **README.md**: プロジェクトの概要、利用方法、設定手順などを記載するドキュメント。
- **_config.yml**: Jekyllサイト用の全体設定ファイル。
- **assets/**: ファビコンなどの静的アセットファイルを格納するディレクトリ。
- **debug_project_overview.py**: プロジェクト概要取得機能をデバッグするためのスクリプト。
- **generated-docs/**: 自動生成されたドキュメントを格納するディレクトリ。
- **googled947dc864c270e07.html**: Google Search Consoleの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧が表示されるトップページのマークダウン。
- **issue-notes/**: 開発時のIssueに関するノートやメモを格納するディレクトリ。
- **manifest.json**: Webアプリマニフェストファイル。
- **pytest.ini**: Pytestテストランナーの設定ファイル。
- **requirements.txt**: 本番環境向けのPython依存パッケージリスト。
- **requirements-dev.txt**: 開発およびテスト向けのPython依存パッケージリスト。
- **robots.txt**: 検索エンジンのクローラー向けアクセス制御設定ファイル。
- **ruff.toml**: Pythonのコードリンター/フォーマッターであるRuffの設定ファイル。
- **src/generate_repo_list/**: リポジトリ一覧生成コアロジックを格納するパッケージディレクトリ。
  - **badge_generator.py**: リポジトリ表示用のバッジを生成するモジュール。
  - **config.yml**: プロジェクト概要取得などの技術的パラメータ設定ファイル。
  - **config_manager.py**: 各種設定ファイルを読み込み・管理するモジュール。
  - **date_formatter.py**: 日付のフォーマット処理を行うモジュール。
  - **generate_repo_list.py**: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプト。
  - **json_ld_template.json**: 構造化データ（JSON-LD）のテンプレートファイル。
  - **language_info.py**: プログラミング言語情報を管理するモジュール。
  - **markdown_generator.py**: 取得したデータからマークダウンを生成するモジュール。
  - **project_overview_fetcher.py**: 各リポジトリのプロジェクト概要ファイルを外部から取得するモジュール。
  - **readme_badge_extractor.py**: READMEからバッジ情報を抽出するモジュール。
  - **repository_processor.py**: リポジトリ情報の加工・分類を行うモジュール。
  - **seo_template.yml**: SEO対策用のメタデータテンプレート。
  - **statistics_calculator.py**: リポジトリに関する統計情報を算出するモジュール。
  - **strings.yml**: 画面表示用のメッセージや文言を管理するファイル。
  - **template_processor.py**: 各種テンプレートのプレースホルダー置換などを処理するモジュール。
  - **url_utils.py**: URLの生成や検証を行うユーティリティモジュール。
- **test_project_overview.py / tests/**: 各機能の単体テストおよび統合テストスクリプト群。

## 関数詳細説明
*(提供されたプロジェクト情報に詳細な関数シグネチャおよび内部実装の個別記述が含まれていないため、主要スクリプトの一般的な責務に基づき省略します)*

## 関数呼び出し階層ツリー
```
[関数呼び出し階層を特定できる詳細な静的解析情報が提供されていないため、ツリー構造は省略します]
```

---
Generated at: 2026-12-30 07:05:58 JST
