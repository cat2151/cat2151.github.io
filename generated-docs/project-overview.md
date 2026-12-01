Last updated: 2026-12-02

# Project Overview

## プロジェクト概要
- GitHub Pagesサイト用のリポジトリ一覧を自動生成するシステムです。
- GitHub APIを利用してリポジトリ情報を取得し、SEOに最適化されたMarkdownファイルを生成します。
- 生成されたコンテンツは検索エンジンのクロール性を高め、LLMによるリポジトリ参照の効率化を目指します。

## 技術スタック
本プロジェクトは、以下の技術やツールを使用して開発されています。

- フロントエンド:
    - **GitHub Pages (Jekyll)**: 生成されたMarkdownファイルをホストし、ウェブサイトとして公開するための基盤。Jekyllは静的サイトジェネレーターで、MarkdownをHTMLに変換します。
    - **Markdown**: リポジトリ一覧や各リポジトリの情報を記述する形式として使用。SEO最適化された構造でコンテンツが生成されます。
- 音楽・オーディオ:
    - 該当する技術は使用されていません。
- 開発ツール:
    - **Python**: プロジェクトの主要なスクリプト言語であり、GitHub APIからの情報取得、データの処理、Markdownファイルの生成ロジックを実装しています。
    - **pytest**: Pythonコードの単体テストおよび結合テストを行うためのフレームワーク。
    - **ruff**: Pythonコードのスタイルチェック（リンティング）と自動整形（フォーマッティング）を行う高速なツール。コード品質と一貫性を保ちます。
    - **TOML**: `secrets.toml` など、設定ファイルを記述するためのシンプルな言語。
    - **YAML**: `config.yml`, `strings.yml` など、設定や文字列リソースを記述するための人間が読みやすいデータシリアライズ形式。
- テスト:
    - **pytest**: 上述の通り、コードの正確性と安定性を保証するためのテストフレームワーク。
- ビルドツール:
    - **Pythonスクリプト**: リポジトリ情報の取得からMarkdown生成までの一連の処理自体が、Pythonスクリプトによって実行される「ビルドプロセス」として機能します。
- 言語機能:
    - **Python**: 高レベルで汎用的なプログラミング言語。GitHub APIとの連携やファイル操作、文字列処理などに使用されます。
- 自動化・CI/CD:
    - **GitHub Actions (示唆)**: `.github_automation` ディレクトリが存在することから、コード品質チェックやデプロイなどの自動化にGitHub Actionsが利用されている可能性があります。
- 開発標準:
    - **ruff**: Pythonコードの品質と一貫性を維持するためのリンター・フォーマッター。
    - **.editorconfig**: 異なるエディタやIDEを使用する開発者間で、インデントスタイルや文字コードなどのコーディングスタイルを統一するための設定ファイル。

## ファイル階層ツリー
```
.editorconfig
.github_automation/
  check_large_files/
    README.md
    check-large-files.toml
    scripts/
      check_large_files.py
.gitignore
LICENSE
README.md
_config.yml
assets/
  favicon-16x16.png
  favicon-192x192.png
  favicon-32x32.png
  favicon-512x512.png
debug_project_overview.py
generated-docs/
googled947dc864c270e07.html
index.md
issue-notes/
  22.md
manifest.json
pytest.ini
requirements-dev.txt
requirements.txt
robots.txt
ruff.toml
src/
  __init__.py
  generate_repo_list/
    __init__.py
    badge_generator.py
    config.yml
    config_manager.py
    date_formatter.py
    generate_repo_list.py
    json_ld_template.json
    language_info.py
    markdown_generator.py
    project_overview_fetcher.py
    readme_badge_extractor.py
    repository_processor.py
    seo_template.yml
    statistics_calculator.py
    strings.yml
    template_processor.py
    url_utils.py
test_project_overview.py
tests/
  conftest.py
  test_badge_generator_integration.py
  test_check_large_files.py
  test_config.py
  test_date_formatter.py
  test_environment.py
  test_integration.py
  test_markdown_generator.py
  test_project_overview_fetcher.py
  test_readme_badge_extractor.py
  test_repository_processor.py
```

## ファイル詳細説明

- **.editorconfig**: 異なるエディタを使用する開発者間で、コーディングスタイル（インデント、改行コードなど）を統一するための設定ファイル。
- **.github_automation/**: GitHub Actionsなどを用いた自動化スクリプトや設定を格納するディレクトリ。
    - **check_large_files/**: 大容量ファイルがないかをチェックする自動化ワークフロー。
        - **README.md**: `check_large_files` ワークフローの目的と使用方法を説明するドキュメント。
        - **check-large-files.toml**: 大容量ファイルチェックの設定ファイル。
        - **scripts/check_large_files.py**: 大容量ファイルを検出するためのPythonスクリプト。
- **.gitignore**: Gitのバージョン管理から除外するファイルやディレクトリを指定する設定ファイル。
- **LICENSE**: 本プロジェクトのライセンス情報（MITライセンス）を記述したファイル。
- **README.md**: プロジェクトの概要、目的、使い方、設定方法などを説明するメインのドキュメント。
- **_config.yml**: Jekyllサイト全体の構成設定ファイル。GitHub Pagesサイトの動作に影響を与えます。
- **assets/**: GitHub Pagesサイトで利用される画像やアイコンなどの静的ファイルを格納するディレクトリ。
    - **favicon-16x16.png, favicon-192x192.png, favicon-32x32.png, favicon-512x512.png**: サイトのファビコン（ブラウザのタブなどに表示されるアイコン）の各サイズ画像。
- **debug_project_overview.py**: プロジェクト概要取得機能のテストやデバッグに特化したPythonスクリプト。
- **generated-docs/**: 他のリポジトリから取得したドキュメント（例：`project-overview.md`）が一時的に配置されることを想定したディレクトリ。
- **googled947dc864c270e07.html**: Google Search Consoleなどでサイトの所有権を確認するために使用されることが多い検証用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧が書き込まれる、GitHub PagesサイトのトップページとなるMarkdownファイル。
- **issue-notes/**: 開発中の課題や議論に関するメモを格納するディレクトリ。
    - **22.md**: 特定の課題（例: Issue #22）に関する詳細なメモや検討内容を記述したMarkdownファイル。
- **manifest.json**: プログレッシブウェブアプリ (PWA) の機能を提供するための設定ファイル。ウェブアプリの表示方法やアイコンなどを定義します。
- **pytest.ini**: Pythonのテストフレームワークである `pytest` の設定ファイル。テストの実行方法などをカスタマイズします。
- **requirements-dev.txt**: 開発時やテスト時に必要なPythonライブラリの依存関係をリストアップしたファイル。
- **requirements.txt**: 本番環境でプロジェクトを実行するために必要なPythonライブラリの依存関係をリストアップしたファイル。
- **robots.txt**: 検索エンジンのクローラーに対して、ウェブサイトのどの部分をクロールしてよいか、またはしてはいけないかを指示するファイル。
- **ruff.toml**: Pythonコードのリンターおよびフォーマッターである `ruff` の設定ファイル。コードスタイルや品質ルールを定義します。
- **src/**: プロジェクトの主要なPythonソースコードを格納するディレクトリ。
    - **__init__.py**: Pythonパッケージであることを示すファイル。
    - **generate_repo_list/**: リポジトリ一覧生成のメインロジックを含むPythonパッケージ。
        - **__init__.py**: Pythonパッケージであることを示すファイル。
        - **badge_generator.py**: リポジトリの言語やステータスなどのバッジ情報を生成するロジックを実装したスクリプト。
        - **config.yml**: リポジトリ一覧生成処理に関する技術的なパラメータ（例：プロジェクト概要取得の有効化、対象ファイルパス）を設定するファイル。
        - **config_manager.py**: `config.yml` や `secrets.toml` などの設定ファイルを読み込み、管理するユーティリティモジュール。
        - **date_formatter.py**: 日付や時刻の表示形式を整形するためのユーティリティ関数を提供するモジュール。
        - **generate_repo_list.py**: GitHub APIからリポジトリ情報を取得し、整形してMarkdown形式のリポジトリ一覧を生成するメインスクリプト。
        - **json_ld_template.json**: 検索エンジン最適化（SEO）のために、リポジトリ情報をJSON-LD形式で構造化データとして埋め込むためのテンプレートファイル。
        - **language_info.py**: リポジトリのプログラミング言語情報を処理し、表示に適した形式に変換するロジック。
        - **markdown_generator.py**: 最終的なリポジトリ一覧のMarkdownコンテンツを生成するロジックを実装したモジュール。
        - **project_overview_fetcher.py**: 各GitHubリポジトリの特定のファイル（例：`generated-docs/project-overview.md`）から、プロジェクト概要の3行説明を自動取得するロジック。
        - **readme_badge_extractor.py**: 各リポジトリのREADMEファイルから、既存のバッジ情報（例：ビルドステータス、カバレッジ）を抽出するロジック。
        - **repository_processor.py**: GitHub APIから取得した生のリポジトリデータを、表示に必要な形式に加工・整形するロジック。
        - **seo_template.yml**: 検索エンジン最適化（SEO）に関連するメタデータや記述のテンプレートを定義するファイル。
        - **statistics_calculator.py**: 各リポジトリのスター数、フォーク数などの統計情報を計算するロジック。
        - **strings.yml**: サイト上で表示される各種メッセージや文言を集中管理するファイル。多言語対応や文言統一に貢献します。
        - **template_processor.py**: Markdown生成時に使用するテンプレート（例：JekyllのLiquid構文など）を処理するモジュール。
        - **url_utils.py**: GitHub APIのエンドポイントやリポジトリURLなど、URL関連のユーティリティ関数。
- **test_project_overview.py**: `project_overview_fetcher.py` モジュールの単体テストを記述したスクリプト。
- **tests/**: プロジェクト全体のテストコードを格納するディレクトリ。
    - **conftest.py**: `pytest` のテスト実行において、共通のフィクスチャやヘルパー関数を定義するためのファイル。
    - **test_badge_generator_integration.py**: バッジ生成機能の統合テスト。
    - **test_check_large_files.py**: 大容量ファイルチェック機能のテスト。
    - **test_config.py**: 設定ファイルの読み込みと処理に関するテスト。
    - **test_date_formatter.py**: 日付フォーマット機能のテスト。
    - **test_environment.py**: 実行環境に関する前提条件や設定のテスト。
    - **test_integration.py**: 主要なコンポーネント間の連携を検証する統合テスト。
    - **test_markdown_generator.py**: Markdown生成機能のテスト。
    - **test_project_overview_fetcher.py**: プロジェクト概要取得機能のテスト。
    - **test_readme_badge_extractor.py**: READMEからのバッジ抽出機能のテスト。
    - **test_repository_processor.py**: リポジトリデータ処理機能のテスト。

## 関数詳細説明
提供されたプロジェクト情報には個々の関数の詳細なシグネチャ（引数、戻り値）や具体的な実装は含まれていませんが、ファイル名から推測される主要な関数の役割を以下に示します。

- **`src/generate_repo_list/badge_generator.py` 内の関数**:
    - **役割**: リポジトリ情報に基づいて、言語やステータスを示すバッジ（例: Python, Active）の表示データを生成します。
    - **機能**: リポジトリの属性を解析し、適切なバッジのテキストやスタイルを決定します。
    - **引数**: リポジトリの詳細情報を含む辞書型データ。
    - **戻り値**: バッジの表示に必要な情報（テキスト、色、リンクなど）。
- **`src/generate_repo_list/config_manager.py` 内の関数**:
    - **役割**: プロジェクトの設定ファイル（`config.yml` や `secrets.toml` など）を読み込み、設定値を取得します。
    - **機能**: 指定されたパスから設定ファイルをパースし、キーに対応する値を安全に提供します。
    - **引数**: 設定ファイルのパス、または取得したい設定のキー。
    - **戻り値**: 設定値、または設定オブジェクト。
- **`src/generate_repo_list/date_formatter.py` 内の関数**:
    - **役割**: 日時オブジェクトを特定の文字列フォーマットに変換します。
    - **機能**: 例えば、GitHub APIから取得した日付文字列を「YYYY年MM月DD日」のようなユーザーフレンドリーな形式に変換します。
    - **引数**: 日時情報を含むオブジェクトや文字列。
    - **戻り値**: フォーマットされた日付文字列。
- **`src/generate_repo_list/generate_repo_list.py` 内の関数 (例: `main`)**:
    - **役割**: プログラムのエントリポイントであり、GitHub APIからリポジトリ情報を取得し、最終的なMarkdownファイルを生成する一連の処理を統括します。
    - **機能**: コマンドライン引数を解析し、他のモジュールの関数を呼び出してデータ取得、処理、Markdown生成、ファイル出力を行います。
    - **引数**: コマンドライン引数（例: `--username`, `--output`, `--limit`）。
    - **戻り値**: 通常はNone (副作用としてファイルを出力)。
- **`src/generate_repo_list/project_overview_fetcher.py` 内の関数 (例: `fetch_overview`)**:
    - **役割**: 特定のGitHubリポジトリから、`project-overview.md` ファイルの内容を読み込み、プロジェクトの3行概要を抽出します。
    - **機能**: GitHub APIを介してファイルをフェッチし、Markdownを解析して指定されたセクションから概要テキストを抽出します。
    - **引数**: リポジトリ名、オーナー名、GitHubトークン、設定（ファイルパス、セクションタイトルなど）。
    - **戻り値**: 抽出されたプロジェクト概要の文字列リスト。
- **`src/generate_repo_list/markdown_generator.py` 内の関数 (例: `generate_repo_list_markdown`)**:
    - **役割**: 処理済みのリポジトリデータに基づいて、GitHub Pages用の最終的なMarkdownコンテンツを生成します。
    - **機能**: テンプレートとリポジトリデータを組み合わせて、バッジ、概要、リンクなどを含む整形されたMarkdownテキストを作成します。
    - **引数**: 整形されたリポジトリデータのリスト、設定情報。
    - **戻り値**: 生成されたMarkdown形式の文字列。
- **`src/generate_repo_list/repository_processor.py` 内の関数 (例: `process_repo_data`)**:
    - **役割**: GitHub APIから取得した生のリポジトリデータを、Markdown生成に適した形式に加工・整形します。
    - **機能**: 必要な情報（リポジトリ名、説明、言語、スター数など）を抽出し、追加の処理（例えば、プロジェクト概要のフェッチ）を適用します。
    - **引数**: GitHub APIから取得した単一のリポジトリデータ辞書。
    - **戻り値**: 処理され、整形されたリポジトリ情報の辞書。

## 関数呼び出し階層ツリー
```
関数呼び出し階層を分析できませんでした

---
Generated at: 2026-12-02 07:10:21 JST
