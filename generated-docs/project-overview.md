Last updated: 2026-11-29

# Project Overview

## プロジェクト概要
- GitHub APIを利用してリポジトリ情報を取得し、JekyllベースのGitHub Pages向けに自動生成します。
- SEOに最適化されたMarkdown形式でリポジトリ一覧ページと各リポジトリの概要を出力します。
- これにより、リポジトリの検索エンジンインデックスを向上させ、LLMからの参照性も高めます。

## 技術スタック
- フロントエンド:
    - **Jekyll**: GitHub Pagesの基盤となる静的サイトジェネレータ。生成されたMarkdownファイルをHTMLに変換し、サイトを構築します。
    - **GitHub Pages**: Jekyllで生成された静的サイトをホスティングするサービス。
- 音楽・オーディオ: 該当する技術はありません。
- 開発ツール:
    - **Python**: プロジェクトの主要な実装言語であり、リポジトリ情報の取得とMarkdown生成のスクリプトが記述されています。
    - **GitHub API**: リポジトリ名、説明、言語などの情報をGitHubからプログラムで取得するために使用します。
    - **Pytest**: Pythonアプリケーションの単体テストおよび統合テストを記述・実行するためのフレームワークです。
    - **Ruff**: 高速なPythonリンターおよびフォーマッターで、コードスタイルの一貫性を保ち、潜在的な問題を特定するのに役立ちます。
- テスト:
    - **Pytest**: 開発時にコードの品質と正確性を保証するためのテスト実行環境を提供します。
- ビルドツール:
    - **Pythonスクリプト**: プロジェクト自体がカスタムのビルドツールとして機能し、GitHub APIから取得したデータに基づいてMarkdown形式のリポジトリ一覧ファイルやJSON-LDデータを生成します。
- 言語機能:
    - **Pythonの標準ライブラリ**: ファイルI/O、文字列操作、HTTPリクエスト処理など、Pythonの基本的な機能が活用されています。
- 自動化・CI/CD:
    - **Pythonスクリプト**: リポジトリ情報の取得からMarkdown生成までの一連のプロセスを自動化します。ただし、継続的インテグレーション/デリバリー（CI/CD）の具体的なツールは明示されていません。
- 開発標準:
    - **Ruff**: プロジェクト全体のPythonコードに対して、一貫したスタイルガイドと品質基準を適用するために使用されます。

## ファイル階層ツリー
```
📄 .editorconfig
📁 .github_automation/
  📁 check_large_files/
    📖 README.md
    📄 check-large_files.toml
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
- **.editorconfig**: 異なるエディタやIDE間で一貫したコーディングスタイルを維持するための設定ファイルです。
- **.github_automation/**: GitHub関連の自動化スクリプトや設定を格納するディレクトリです。
    - **check_large_files/**: 大容量ファイルがないかをチェックするサブシステムです。
        - **README.md**: `check_large_files` サブシステムの機能と使い方を説明するファイルです。
        - **check-large-files.toml**: `check_large_files` スクリプトの設定を定義するファイルです。
        - **scripts/check_large_files.py**: GitHubリポジトリ内の大容量ファイルを検出するPythonスクリプトです。
- **.gitignore**: Gitがバージョン管理の対象から除外するファイルやディレクトリを指定するファイルです。
- **LICENSE**: このプロジェクトのライセンス情報（MITライセンス）を記載したファイルです。
- **README.md**: プロジェクトの概要、目的、主な機能、使い方、設定、開発者向けのヒントなどをまとめた主要なドキュメントです。
- **_config.yml**: Jekyllサイトのグローバル設定ファイルで、サイトのタイトル、テーマ、プラグインなどの設定を行います。
- **assets/**: Webサイトで使用される画像、ファビコンなどの静的アセットファイルを格納するディレクトリです。
    - **favicon-16x16.png**, **favicon-192x192.png**, **favicon-32x32.png**, **favicon-512x512.png**: 異なるサイズのファビコン画像ファイルです。
- **debug_project_overview.py**: `project_overview_fetcher` 機能のデバッグや単体テストを目的としたスクリプトです。
- **generated-docs/**: リポジトリの `project-overview.md` など、プロジェクトによって生成されるドキュメントのテンプレートや出力先として利用されるディレクトリです。
- **googled947dc864c270e07.html**: Google Search Consoleなどのサイト所有権確認のために配置されるHTMLファイルです。
- **index.md**: `generate_repo_list.py` スクリプトによって生成される主要なMarkdownファイルで、GitHubリポジトリ一覧が記述されます。
- **issue-notes/22.md**: プロジェクトの課題や検討事項、ノートなどを記録するためのMarkdownファイルです。
- **manifest.json**: プログレッシブウェブアプリ（PWA）の機能を提供する際に、アプリのメタデータを定義するファイルです。
- **pytest.ini**: Pytestの実行に関する設定（テストファイルの発見パターン、プラグインなど）を定義するファイルです。
- **requirements-dev.txt**: 開発環境およびテスト環境で必要となるPythonの依存関係パッケージをリストアップするファイルです。
- **requirements.txt**: 本番環境でこのプロジェクトを実行するために必要となるPythonの依存関係パッケージをリストアップするファイルです。
- **robots.txt**: 検索エンジンのクローラーに対して、サイト内のどのページをクロールすべきか、どのページを避けるべきかを指示するファイルです。
- **ruff.toml**: Ruff linterおよびフォーマッターのルール、設定、無視するファイルなどを定義するファイルです。
- **src/**: プロジェクトの主要なPythonソースコードを格納するディレクトリです。
    - **__init__.py**: Pythonパッケージであることを示すファイルです。
    - **generate_repo_list/**: リポジトリ一覧を生成する主要なロジックを格納するパッケージです。
        - **__init__.py**: Pythonパッケージであることを示すファイルです。
        - **badge_generator.py**: リポジトリ表示用のバッジ画像を生成または処理するロジックが含まれます。
        - **config.yml**: `project_overview` 機能などの技術的なパラメータ設定を定義するファイルです。
        - **config_manager.py**: 設定ファイル（`config.yml`など）の読み込みと管理を行うモジュールです。
        - **date_formatter.py**: 日付や時刻の表示形式を整形するためのユーティリティ関数が含まれます。
        - **generate_repo_list.py**: GitHub APIからリポジトリ情報を取得し、Markdownファイルを生成するメインの実行スクリプトです。
        - **json_ld_template.json**: 検索エンジン最適化（SEO）のための構造化データ（JSON-LD）のテンプレートファイルです。
        - **language_info.py**: リポジトリの使用言語情報を処理し、表示に役立つ形式に変換するロジックが含まれます。
        - **markdown_generator.py**: 取得したリポジトリ情報から、SEO最適化されたMarkdownコンテンツを生成するロジックが含まれます。
        - **project_overview_fetcher.py**: 各リポジトリの `generated-docs/project-overview.md` ファイルからプロジェクト概要を自動取得する機能を提供します。
        - **readme_badge_extractor.py**: リポジトリのREADMEからバッジ情報を抽出するロジックが含まれます。
        - **repository_processor.py**: GitHub APIから取得した個々のリポジトリデータを処理し、必要な情報を抽出・変換するロジックが含まれます。
        - **seo_template.yml**: SEO関連のメタデータやテンプレートを定義するファイルです。
        - **statistics_calculator.py**: リポジトリの星数、フォーク数などの統計情報を計算するロジックが含まれます。
        - **strings.yml**: UIメッセージ、表示文言、テンプレート内のテキストなどを一元管理するためのファイルです。
        - **template_processor.py**: Markdown生成における各種テンプレートの処理を担うモジュールです。
        - **url_utils.py**: URLの検証、整形、生成などのユーティリティ関数が含まれます。
- **test_project_overview.py**: `project_overview_fetcher` 機能のテストケースを記述したファイルです。
- **tests/**: プロジェクト全体のテストコードを格納するディレクトリです。
    - **conftest.py**: Pytestのフィクスチャやヘルパー関数など、複数のテストファイルで共有される設定を記述するファイルです。
    - **test_badge_generator_integration.py**: バッジ生成機能の統合テストを記述したファイルです。
    - **test_check_large_files.py**: 大容量ファイルチェックスクリプトのテストを記述したファイルです。
    - **test_config.py**: 設定ファイルの読み込みや管理機能のテストを記述したファイルです。
    - **test_date_formatter.py**: 日付整形ユーティリティのテストを記述したファイルです。
    - **test_environment.py**: 環境設定や依存関係に関するテストを記述したファイルです。
    - **test_integration.py**: 主要なコンポーネント間の連携をテストする統合テストを記述したファイルです。
    - **test_markdown_generator.py**: Markdown生成ロジックのテストを記述したファイルです。
    - **test_project_overview_fetcher.py**: プロジェクト概要取得機能のテストを記述したファイルです。
    - **test_readme_badge_extractor.py**: READMEからのバッジ抽出機能のテストを記述したファイルです。
    - **test_repository_processor.py**: リポジトリデータ処理ロジックのテストを記述したファイルです。

## 関数詳細説明
提供されたプロジェクト情報には、具体的な関数のシグネチャや詳細な説明が直接含まれていません。しかし、プロジェクトの機能とファイル構造から、以下の主要な処理を実行する関数が存在すると推測されます。

- **`main()` (src/generate_repo_list/generate_repo_list.py内と推測)**
    - **役割と機能**: プロジェクトのエントリポイントであり、コマンドライン引数の解析、GitHub APIからのリポジトリ情報取得、各リポジトリの処理、Markdownコンテンツの生成、そして最終的なファイル出力までの一連の処理フローをオーケストレートします。
- **`fetch_repositories(username)` (src/generate_repo_list/generate_repo_list.pyまたは関連モジュール内と推測)**
    - **役割と機能**: 指定されたGitHubユーザー名に基づき、GitHub APIを通じてそのユーザーが所有するすべてまたは特定のリポジトリ情報を取得します。
- **`process_repository(repo_data)` (src/generate_repo_list/repository_processor.py内と推測)**
    - **役割と機能**: 個々のリポジトリの生データを受け取り、必要な情報（説明、言語、スター数、プロジェクト概要など）を抽出し、Markdown生成に適した形式に加工・変換します。
- **`fetch_project_overview(repo_url, config)` (src/generate_repo_list/project_overview_fetcher.py内と推測)**
    - **役割と機能**: 特定のリポジトリ（`repo_url`で指定）から `generated-docs/project-overview.md` ファイルの内容を読み込み、指定されたセクション（例: "プロジェクト概要"）から3行の要約を抽出します。
- **`generate_markdown_content(processed_repos, config)` (src/generate_repo_list/markdown_generator.py内と推測)**
    - **役割と機能**: 処理済みのリポジトリデータと設定情報に基づき、Jekyll/GitHub Pagesに適したSEO最適化されたMarkdown形式のリポジトリ一覧コンテンツを生成します。
- **`save_output(content, output_file)` (src/generate_repo_list/generate_repo_list.pyまたは関連モジュール内と推測)**
    - **役割と機能**: 生成されたMarkdownコンテンツを指定されたファイルパス（例: `index.md`）に書き込み、保存します。

## 関数呼び出し階層ツリー
```
関数呼び出し階層を分析できませんでした

---
Generated at: 2026-11-29 07:07:12 JST
