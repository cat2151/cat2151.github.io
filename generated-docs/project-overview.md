Last updated: 2026-12-29

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成します。
- 各リポジトリのプロジェクト概要やバッジ情報を自動抽出し、SEO最適化された一覧ページを構築します。
- 検索エンジンのクロール性を向上させ、LLMなどの外部ツールからもリポジトリ情報が参照しやすい環境を提供します。

## 技術スタック
- フロントエンド: [記載なしのため省略]
- 音楽・オーディオ: [記載なしのため省略]
- 開発ツール: Ruff (コードスタイル設定・自動修正), Pytest (テスト実行), EditorConfig (エディタ設定の統一)
- テスト: Pytest (Python用テストフレームワーク)
- ビルドツール: Jekyll / GitHub Pages (静的サイト生成・ホスティング)
- 言語機能: Python (スクリプトおよびジェネレータの実装言語)
- 自動化・CI/CD: GitHub Actions (リポジトリ自動化・ワークフロー管理)
- 開発標準: Markdown (ドキュメント管理), YAML / TOML (設定ファイル管理)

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
- **.editorconfig**: 開発者間でコードのインデントや文字コードなどのコーディングスタイルを統一するための設定ファイル。
- **.github_automation/check_large_files/check-large-files.toml**: 大容量ファイルのチェックツールに関する設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: リポジトリ内の大容量ファイルを検知・検証するための自動化スクリプト。
- **.gitignore**: Gitのバージョン管理から除外するファイルやディレクトリを指定するファイル。
- **LICENSE**: プロジェクトの利用条件を定めるオープンソースライセンス（MIT）ファイル。
- **README.md**: プロジェクトの概要、利用方法、設定手順などを記載したメインドキュメント。
- **_config.yml**: Jekyllサイト全体の動作やレイアウトを制御する設定ファイル。
- **assets/**: ファビコンなどの静的アセットファイルを格納するディレクトリ。
- **debug_project_overview.py**: プロジェクト概要取得機能の動作確認・デバッグ用のスクリプト。
- **generated-docs/**: 自動生成されたドキュメントファイルを格納するディレクトリ。
- **googled947dc864c270e07.html**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧が表示されるJekyll用のマークダウンページ。
- **issue-notes/**: 開発時の課題やメモに関する記録を格納するディレクトリ。
- **manifest.json**: PWAやブラウザ向けのウェブアプリマニフェストファイル。
- **pytest.ini**: Pythonのテストフレームワーク（pytest）の設定ファイル。
- **requirements.txt**: 本番環境で使用するPythonパッケージの依存関係リスト。
- **requirements-dev.txt**: 開発およびテスト環境で使用するPythonパッケージの依存関係リスト。
- **robots.txt**: 検索エンジンのクローラーに対するアクセス制御ルールを記述したファイル。
- **ruff.toml**: 高速なPython用リンター/フォーマッターであるRuffの設定ファイル。
- **src/generate_repo_list/badge_generator.py**: リポジトリのステータスや言語に応じたバッジを生成するモジュール。
- **src/generate_repo_list/config.yml**: プロジェクト概要取得やAPI連携などの技術的パラメータを管理する設定ファイル。
- **src/generate_repo_list/config_manager.py**: 各種設定ファイルの読み込みや管理を行うモジュール。
- **src/generate_repo_list/date_formatter.py**: 日付データのフォーマット変換処理を行うモジュール。
- **src/generate_repo_list/generate_repo_list.py**: GitHub APIから情報を取得しリポジトリ一覧の生成を統括するメインスクリプト。
- **src/generate_repo_list/json_ld_template.json**: 構造化データ（JSON-LD）用のテンプレートファイル。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関する情報を処理・管理するモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報からSEO最適化されたMarkdownを構築するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリの `generated-docs/project-overview.md` から3行説明を自動取得するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEファイルからバッジ情報を抽出し解析するモジュール。
- **src/generate_repo_list/repository_processor.py**: リポジトリ情報のフィルタリングや加工処理を行うモジュール。
- **src/generate_repo_list/seo_template.yml**: SEO対策向けのテンプレート設定ファイル。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリの統計情報や集計を計算するモジュール。
- **src/generate_repo_list/strings.yml**: アプリケーション内で使用される表示メッセージや文言を管理するファイル。
- **src/generate_repo_list/template_processor.py**: MarkdownやHTMLテンプレートの置換・構築を処理するモジュール。
- **src/generate_repo_list/url_utils.py**: URLの生成や検証などのユーティリティ関数を提供するモジュール。
- **test_project_overview.py**: プロジェクト概要取得機能単体のテストを実行するためのスクリプト。
- **tests/**: 各種機能の単体テストおよび結合テストファイルを格納するディレクトリ。

## 関数詳細説明
*提供されたプロジェクト情報に具体的な関数のソースコード内詳細（引数・戻り値等）が含まれていないため、ハルシネーション防止の観点から詳細な関数説明は省略します。*

## 関数呼び出し階層ツリー
```
[関数呼び出し階層のデータが検出されなかったためツリーを省略します]
```

---
Generated at: 2026-12-29 07:07:47 JST
