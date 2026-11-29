Last updated: 2026-11-30

# Project Overview

## プロジェクト概要
- GitHub APIを利用してリポジトリ情報を自動取得し、GitHub Pages用のMarkdownファイルを生成するシステムです。
- GitHub PagesサイトのSEOを強化し、検索エンジンやLLMからのリポジトリ参照性を向上させることを目的としています。
- リポジトリ概要の自動取得、バッジ付き表示、アクティブ/アーカイブ/フォークによる分類などの機能を提供します。

## 技術スタック
- フロントエンド: **Jekyll** (GitHub Pagesの静的サイトジェネレータ。生成されたMarkdownファイルがJekyllによってHTMLに変換され表示されます。)
- 音楽・オーディオ: (該当する技術情報はありません。)
- 開発ツール: **pytest** (Pythonテストフレームワーク。テストの実行に使用されます。), **ruff** (Pythonコードのフォーマッタ兼リンタ。コードスタイルの自動修正に利用されます。), **Git** (バージョン管理システム。プロジェクトのソースコード管理に用いられます。)
- テスト: **pytest** (Pythonテストフレームワーク。単体テストや結合テストの実行に利用されます。)
- ビルドツール: **Jekyll** (GitHub Pagesの基盤であり、生成されたMarkdownファイルから静的ウェブサイトを構築します。)
- 言語機能: **Python** (スクリプトの主要な開発言語として使用されており、GitHub APIとの連携やMarkdown生成ロジックを実装しています。)
- 自動化・CI/CD: **GitHub Actions** (プロジェクト概要の自動取得機能の文脈で触れられており、このプロジェクトの自動生成システム自体もCI/CDパイプラインの一部としてGitHub上で動作することが想定されます。)
- 開発標準: **ruff** (Pythonコードのスタイルガイド強制ツール。コードの品質と一貫性を保つために設定ファイル `ruff.toml` が使用されます。)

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

*   **.editorconfig**: エディタのコードスタイル（インデント、改行コードなど）を統一するための設定ファイルです。
*   **.github_automation/**: GitHub Actionsなどの自動化スクリプト群を格納するディレクトリです。
    *   **check_large_files/**: 大容量ファイルの存在をチェックするためのサブディレクトリです。
        *   **README.md**: `check_large_files` スクリプトの目的と使用方法を説明するドキュメントです。
        *   **check-large_files.toml**: 大容量ファイルチェックのしきい値や対象ファイルなどを設定するファイルです。
        *   **scripts/check_large_files.py**: 指定された条件に基づいてリポジトリ内の大容量ファイルを検出するPythonスクリプトです。
*   **.gitignore**: Gitがバージョン管理の対象から除外するファイルやディレクトリを指定する設定ファイルです。
*   **LICENSE**: プロジェクトのライセンス情報（MITライセンス）が記述されたファイルです。
*   **README.md**: プロジェクトの目的、機能、使い方、設定、開発者向けヒントなどをまとめたメインのドキュメントです。
*   **_config.yml**: Jekyllサイト全体の構成設定を定義するファイルです。
*   **assets/**: Jekyllサイトで使用される画像、アイコンなどの静的アセットを格納するディレクトリです。
    *   **favicon-*.png**: ウェブサイトのファビコン（ブラウザのタブなどに表示されるアイコン）画像ファイルです。
*   **debug_project_overview.py**: プロジェクト概要取得機能 (`project_overview_fetcher.py`) のデバッグや単体動作確認に使用されるスクリプトです。
*   **generated-docs/**: 各リポジトリの概要説明ファイル (`project-overview.md`) が配置されることが想定されるディレクトリです。
*   **googled947dc864c270e07.html**: Google Search Consoleなどのサイト所有権確認に使用されるHTMLファイルです。
*   **index.md**: `generate_repo_list.py` によって自動生成される、リポジトリ一覧が記述されたMarkdownファイルです。GitHub Pagesのトップページとして機能します。
*   **issue-notes/**: 開発中の課題や調査メモなどを記録するディレクトリです。
    *   **22.md**: 特定の課題（例: Issue #22）に関する詳細なメモや解決策が記述されたファイルです。
*   **manifest.json**: プログレッシブウェブアプリ (PWA) の設定ファイルで、ホーム画面への追加やオフライン動作に関する情報を提供します。
*   **pytest.ini**: `pytest` のテスト実行に関する設定（テストファイルの発見方法、プラグインなど）を定義するファイルです。
*   **requirements-dev.txt**: 開発時やテスト時に必要なPythonパッケージとそのバージョンを列挙したファイルです。
*   **requirements.txt**: 本番環境でプロジェクトが動作するために必要なPythonパッケージとそのバージョンを列挙したファイルです。
*   **robots.txt**: 検索エンジンのクローラーに対して、どのページをクロールしてよいか、あるいは除外するかを指示するファイルです。
*   **ruff.toml**: Pythonのコードフォーマッタ兼リンタである `ruff` の設定ファイルです。コードスタイルのルールや自動修正の挙動を定義します。
*   **src/**: プロジェクトの主要なソースコードが格納されているディレクトリです。
    *   **__init__.py**: Pythonパッケージであることを示す空ファイルです。
    *   **generate_repo_list/**: リポジトリ一覧を生成するコアロジックを実装したPythonパッケージです。
        *   **__init__.py**: Pythonパッケージであることを示す空ファイルです。
        *   **badge_generator.py**: リポジトリのステータスや技術スタックを示すバッジを生成するロジックをカプセル化したモジュールです。
        *   **config.yml**: リポジトリ一覧生成システムの技術的なパラメータ（例: プロジェクト概要取得機能の有効/無効、タイムアウト設定など）を定義する設定ファイルです。
        *   **config_manager.py**: `config.yml` などの設定ファイルを読み込み、管理するためのユーティリティモジュールです。
        *   **date_formatter.py**: 日付や時刻の情報を特定のフォーマットに整形するための関数を提供するモジュールです。
        *   **generate_repo_list.py**: プロジェクトのメインスクリプトです。GitHub APIからリポジトリ情報を取得し、Markdown形式のリポジトリ一覧ファイルを生成します。
        *   **json_ld_template.json**: SEO最適化のためのJSON-LD形式の構造化データテンプレートです。
        *   **language_info.py**: GitHubリポジトリの言語情報（使用割合など）を処理し、表示に適した形式に変換するモジュールです。
        *   **markdown_generator.py**: リポジトリ情報からMarkdown形式のコンテンツ（タイトル、リスト、説明など）を生成する機能を担当するモジュールです。
        *   **project_overview_fetcher.py**: 各リポジトリ内の特定のファイル（例: `generated-docs/project-overview.md`）からプロジェクト概要のテキストを抽出するモジュールです。
        *   **readme_badge_extractor.py**: READMEファイル内に埋め込まれたバッジ（例: ビルドステータス、ライセンスなど）の情報を抽出し、解析するモジュールです。
        *   **repository_processor.py**: GitHub APIから取得した個々のリポジトリデータを受け取り、それをMarkdown生成に適した内部データ構造に変換したり、必要な情報を付加したりする処理を行うモジュールです。
        *   **seo_template.yml**: 検索エンジン最適化 (SEO) に関連するメタデータや記述のテンプレートを定義するファイルです。
        *   **statistics_calculator.py**: リポジトリのスター数、フォーク数、最終更新日などの統計情報を計算・集計するモジュールです。
        *   **strings.yml**: UIに表示されるメッセージ、ラベル、文言などを一元的に管理するためのファイルです。国際化対応に利用されます。
        *   **template_processor.py**: Markdown生成時に使用されるテンプレートファイル（例: リポジトリごとの表示形式）を読み込み、データに基づいてレンダリングするモジュールです。
        *   **url_utils.py**: URLの構築、解析、検証など、URL操作に関連するユーティリティ関数を集めたモジュールです。
*   **test_project_overview.py**: `project_overview_fetcher.py` モジュールの機能に関する単体テストを記述したファイルです。
*   **tests/**: プロジェクト全体のテストファイルを格納するディレクトリです。
    *   **conftest.py**: `pytest` のテストランナーのための設定やフィクスチャ（テスト環境の準備・後処理）を定義するファイルです。
    *   **test_badge_generator_integration.py**: `badge_generator.py` が他のモジュールと連携して正しく動作するかを確認する統合テストファイルです。
    *   **test_check_large_files.py**: 大容量ファイルチェック機能 (`check_large_files.py`) のテストファイルです。
    *   **test_config.py**: 設定ファイル (`config.yml` や `ruff.toml` など) の読み込みやパースが正しく行われるかをテストするファイルです。
    *   **test_date_formatter.py**: `date_formatter.py` の日付整形機能が期待通りに動作するかをテストするファイルです。
    *   **test_environment.py**: テスト実行環境や依存関係が正しく設定されているかを検証するファイルです。
    *   **test_integration.py**: プロジェクトの主要なフロー（リポジトリ情報の取得からMarkdown生成まで）が全体として正しく機能するかを確認する統合テストファイルです。
    *   **test_markdown_generator.py**: `markdown_generator.py` が正しいMarkdown形式の文字列を生成するかをテストするファイルです。
    *   **test_project_overview_fetcher.py**: `project_overview_fetcher.py` のプロジェクト概要取得機能のテストファイルです。
    *   **test_readme_badge_extractor.py**: `readme_badge_extractor.py` がREADMEからバッジ情報を正確に抽出できるかをテストするファイルです。
    *   **test_repository_processor.py**: `repository_processor.py` がリポジトリデータを正しく処理し、変換するかをテストするファイルです。

## 関数詳細説明
このプロジェクトはPythonスクリプトで構成されており、多くのモジュールに関数が存在します。主なモジュールとその役割から推測される主要な関数について説明します。

*   **src/generate_repo_list/generate_repo_list.py**:
    *   `main()`: スクリプトのエントリポイント。コマンドライン引数を解析し、リポジトリ一覧生成のプロセスを開始します。
    *   `generate_list(username, output_file, limit)`: 指定されたユーザー名のリポジトリ情報をGitHub APIから取得し、Markdown形式で整形して出力ファイルに書き出すメインの処理関数。
        *   引数: `username` (str): GitHubユーザー名, `output_file` (str): 出力ファイルパス, `limit` (int, optional): 処理するリポジトリ数の上限
        *   戻り値: なし (サイドエフェクトとしてファイル出力)
*   **src/generate_repo_list/project_overview_fetcher.py**:
    *   `fetch_project_overview(repo_name, owner, token, config)`: 指定されたリポジトリから `generated-docs/project-overview.md` ファイルの内容を取得し、その中の「プロジェクト概要」セクションから3行の要約を抽出します。
        *   引数: `repo_name` (str): リポジトリ名, `owner` (str): リポジトリ所有者名, `token` (str): GitHub APIトークン, `config` (dict): `config.yml` から読み込まれた設定
        *   戻り値: `str` または `None`: 抽出された3行の要約、または抽出できなかった場合は`None`
*   **src/generate_repo_list/markdown_generator.py**:
    *   `generate_markdown_for_repository(repo_data, overview, badges)`: 単一のリポジトリデータ、概要、バッジ情報を受け取り、そのリポジトリの表示部分に対応するMarkdown文字列を生成します。
        *   引数: `repo_data` (dict): 処理済みリポジトリ情報, `overview` (str): プロジェクト概要, `badges` (list): バッジ情報
        *   戻り値: `str`: 生成されたMarkdown文字列
*   **src/generate_repo_list/repository_processor.py**:
    *   `process_repository_data(repo_json, owner, token, config)`: GitHub APIから取得した生のリポジトリJSONデータを受け取り、表示に必要な情報（整形された日付、言語情報、リンクなど）を抽出し、加工して辞書形式で返します。
        *   引数: `repo_json` (dict): GitHub APIからの生リポジトリデータ, `owner` (str): リポジトリ所有者名, `token` (str): GitHub APIトークン, `config` (dict): `config.yml` から読み込まれた設定
        *   戻り値: `dict`: 処理済みのリポジトリデータ

## 関数呼び出し階層ツリー
```
関数呼び出し階層を分析できませんでした

---
Generated at: 2026-11-30 07:07:26 JST
