Last updated: 2026-12-01

# Project Overview

## プロジェクト概要
- GitHub APIを活用し、GitHub Pagesサイト向けにリポジトリ一覧を自動生成するシステムです。
- 検索エンジンに最適化されたMarkdownを生成し、各リポジトリの概要やリンクを公開します。
- これにより、リポジトリの発見性とLLMによる参照性が向上し、開発効率の改善が期待されます。

## 技術スタック
使用している技術をカテゴリ別に整理して説明します。

- フロントエンド:
    - **Jekyll**: GitHub Pagesサイトの基盤として利用される静的サイトジェネレーターです。このプロジェクトはJekyllが解釈できるMarkdown形式でコンテンツを生成します。
    - **Markdown**: 生成されるリポジトリ一覧ページのコンテンツ形式です。SEO最適化された構造で出力されます。
    - **HTML**: 最終的にGitHub Pagesによってレンダリングされるウェブページの形式です。JSON-LDなどのSEO要素も含まれます。
- 音楽・オーディオ:
    - 該当する技術はありません。
- 開発ツール:
    - **Python**: プロジェクトの中核となるスクリプト言語です。GitHub APIからの情報取得、データの加工、Markdown生成など全ての処理を実行します。
    - **Git**: ソースコードのバージョン管理システムです。
    - **YAML**: 設定ファイル (`config.yml`, `strings.yml`, `seo_template.yml`) の形式として利用されます。
    - **TOML**: シークレット情報 (`secrets.toml`) の形式として利用されます。
    - **GitHub API**: GitHub上のリポジトリ情報をプログラムから取得するためのインターフェースです。
- テスト:
    - **pytest**: Pythonプロジェクトで広く利用されるテスティングフレームワークです。単体テストや統合テストの実行に用いられます。
- ビルドツール:
    - 本プロジェクト自体は特定のビルドツールを利用せず、Pythonスクリプトが生成処理を行います。Jekyllによるサイト構築はGitHub Pages環境で行われます。
- 言語機能:
    - **Python**: 豊富な標準ライブラリと強力なデータ処理能力を活用しています。特にHTTPリクエスト（requestsライブラリなど）による外部API連携、ファイル操作、文字列処理が中心です。
- 自動化・CI/CD:
    - 本プロジェクトは、GitHub Pagesサイトのリポジトリ一覧を自動生成する「システム」であり、その実行はGitHub ActionsなどのCI/CD環境下で行われることが想定されますが、このプロジェクト自体が直接CI/CDツールを提供しているわけではありません。スクリプトによる自動処理が中心です。
- 開発標準:
    - **Ruff**: Pythonコードのリンティング（静的解析）とフォーマットを高速に行うツールです。コード品質と一貫性を保つために使用されます。
    - **EditorConfig**: 複数のエディタやIDE間でコーディングスタイル（インデント、改行コードなど）を統一するための設定ファイルです。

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
- **`.editorconfig`**: コードエディタのインデントスタイル、文字コード、改行コードなどの設定を定義し、プロジェクト全体のコーディングスタイルを統一します。
- **`.github_automation/`**: GitHub Actionsなどの自動化タスクに関連するスクリプトや設定ファイルを格納するディレクトリです。
    - **`check_large_files/`**: 大容量ファイルを検出するための自動化スクリプト群です。
        - **`README.md`**: `check_large_files` ディレクトリの目的と使い方を説明します。
        - **`check-large-files.toml`**: 大容量ファイルチェックの設定を定義します。
        - **`scripts/check_large_files.py`**: Gitリポジトリ内の大容量ファイルを特定するPythonスクリプトです。
- **`.gitignore`**: Gitがバージョン管理の対象から除外するファイルやディレクトリ（例: 一時ファイル、ログファイル、シークレット情報）を指定します。
- **`LICENSE`**: プロジェクトのライセンス情報（MITライセンス）を記載したファイルです。
- **`README.md`**: プロジェクトの概要、目的、主な機能、使い方、設定方法などを説明するメインのドキュメントファイルです。
- **`_config.yml`**: JekyllベースのGitHub Pagesサイト全体のグローバルな設定を定義するファイルです。テーマ、プラグイン、変数の設定などを含みます。
- **`assets/`**: ウェブサイトで使用される静的アセット（画像、ファビコンなど）を格納するディレクトリです。
    - **`favicon-16x16.png`**, **`favicon-192x192.png`**, **`favicon-32x32.png`**, **`favicon-512x512.png`**: ウェブサイトのファビコン（ブラウザタブやブックマークに表示されるアイコン）の各サイズ版です。
- **`debug_project_overview.py`**: プロジェクト概要取得機能の動作確認やデバッグを行うためのスクリプトです。
- **`generated-docs/`**: 各リポジトリから取得した概要などの生成済みドキュメントを一時的、あるいは永続的に保存する可能性があるディレクトリです。
- **`googled947dc864c270e07.html`**: Google Search Consoleにおけるサイトの所有権確認に使用されるHTMLファイルです。
- **`index.md`**: `generate_repo_list.py` スクリプトによって生成される、GitHubリポジトリ一覧を含むメインのMarkdownファイルです。GitHub Pagesのトップページとして表示されます。
- **`issue-notes/`**: 開発中の課題やメモ、特定のイシューに関する詳細を記録するディレクトリです。
    - **`22.md`**: 特定のイシュー番号（22）に関するメモや詳細が記述されたMarkdownファイルです。
- **`manifest.json`**: プログレッシブウェブアプリ（PWA）の機能を提供する際に必要となるマニフェストファイルです。アプリの表示名、アイコン、表示モードなどを定義します。
- **`pytest.ini`**: pytestテストフレームワークの設定ファイルです。テストの検出ルール、フィクスチャ、プラグインなどを設定します。
- **`requirements-dev.txt`**: 開発環境やテスト環境で必要となるPythonライブラリの依存関係をリストアップしたファイルです。
- **`requirements.txt`**: プロジェクトの実行（本番環境）で必要となるPythonライブラリの依存関係をリストアップしたファイルです。
- **`robots.txt`**: 検索エンジンのクローラーに対して、ウェブサイトのどのページをクロールしてよいか、またはしてはならないかを指示するファイルです。
- **`ruff.toml`**: Pythonコードリンター/フォーマッタであるRuffの設定ファイルです。コードスタイルルールや無視するファイルなどを定義します。
- **`src/`**: プロジェクトの主要なソースコードが配置されるルートディレクトリです。
    - **`__init__.py`**: `src` ディレクトリがPythonパッケージであることを示します。
    - **`generate_repo_list/`**: リポジトリ一覧生成ロジックのメインパッケージです。
        - **`__init__.py`**: `generate_repo_list` ディレクトリがPythonパッケージであることを示します。
        - **`badge_generator.py`**: 各リポジトリの言語やライセンスなどのバッジ情報を生成するロジックを含みます。
        - **`config.yml`**: プロジェクト概要取得機能などの技術的パラメータや設定値を定義するYAMLファイルです。
        - **`config_manager.py`**: プロジェクトの設定ファイル（`config.yml`や`secrets.toml`など）を読み込み、管理する役割を担います。
        - **`date_formatter.py`**: 日付や時刻の表示形式を整形するためのユーティリティ関数を提供します。
        - **`generate_repo_list.py`**: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプトです。全体のフローを制御します。
        - **`json_ld_template.json`**: SEOのために構造化データ（JSON-LD）を生成する際のテンプレートです。
        - **`language_info.py`**: リポジトリのプログラミング言語に関する情報を処理、整形するロジックを含みます。
        - **`markdown_generator.py`**: 最終的なリポジトリ一覧や各リポジトリの詳細を含むMarkdownコンテンツを生成するロジックを担います。
        - **`project_overview_fetcher.py`**: 各リポジトリの特定のファイル（例: `generated-docs/project-overview.md`）からプロジェクト概要を非同期で取得する役割を担います。
        - **`readme_badge_extractor.py`**: リポジトリのREADMEファイルからバッジ（例: ビルドステータス、カバレッジ）の情報を抽出するロジックです。
        - **`repository_processor.py`**: GitHub APIから取得した生のリポジトリデータを整形し、表示に適した形式に処理する主要なロジックを含みます。
        - **`seo_template.yml`**: 検索エンジン最適化（SEO）に関連するメタデータやテンプレート設定を定義するYAMLファイルです。
        - **`statistics_calculator.py`**: リポジトリのスター数、フォーク数、最終更新日などの統計情報を計算・処理するロジックです。
        - **`strings.yml`**: ユーザーインターフェースに表示されるメッセージや文言を一元的に管理するYAMLファイルです。多言語対応や文言変更を容易にします。
        - **`template_processor.py`**: Markdown生成時に使用されるテンプレートの読み込みや変数置換を行うロジックです。
        - **`url_utils.py`**: URLの生成、解析、検証など、URLに関連するユーティリティ関数を提供します。
- **`test_project_overview.py`**: `project_overview_fetcher` モジュールの機能に関する単体テストスクリプトです。
- **`tests/`**: プロジェクトのテストスクリプトを格納するディレクトリです。
    - **`conftest.py`**: pytestのテスト実行時に使用されるフィクスチャ（テストデータや環境設定）やヘルパー関数を定義します。
    - **`test_badge_generator_integration.py`**: バッジ生成機能の統合テストです。
    - **`test_check_large_files.py`**: 大容量ファイルチェック機能のテストです。
    - **`test_config.py`**: 設定ファイルの読み込みや解析に関するテストです。
    - **`test_date_formatter.py`**: 日付フォーマットユーティリティのテストです。
    - **`test_environment.py`**: 実行環境の依存関係や設定に関するテストです。
    - **`test_integration.py`**: プロジェクトの主要なコンポーネント間の連携を検証する統合テストです。
    - **`test_markdown_generator.py`**: Markdown生成ロジックのテストです。
    - **`test_project_overview_fetcher.py`**: プロジェクト概要取得機能のテストです。
    - **`test_readme_badge_extractor.py`**: READMEからのバッジ抽出機能のテストです。
    - **`test_repository_processor.py`**: リポジトリ情報処理ロジックのテストです。

## 関数詳細説明
このプロジェクトは多くのモジュールに分かれており、それぞれが特定の機能を持っています。主要なモジュールとその中に含まれるであろう主要な関数の役割、引数、戻り値、機能を推測して説明します。具体的なコードがないため、詳細なシグネチャは省略し、一般的なパターンを記述します。

- **`src/generate_repo_list/generate_repo_list.py`**:
    - `main()`:
        - 役割: プログラムのエントリポイント。全体の処理フローを制御します。
        - 引数: なし (コマンドライン引数は内部で解析されます)。
        - 戻り値: なし。
        - 機能: コマンドライン引数の解析、設定の読み込み、リポジトリ情報の取得と処理、Markdownの生成、結果のファイル出力を行います。
    - `parse_arguments()`:
        - 役割: コマンドライン引数 (`--username`, `--output`, `--limit` など) を解析します。
        - 引数: なし。
        - 戻り値: 解析された引数を含むオブジェクト（例: `argparse.Namespace`）。
        - 機能: `argparse` モジュールを使用して、ユーザーが指定したオプションを解釈します。
- **`src/generate_repo_list/config_manager.py`**:
    - `load_config(config_path: str) -> dict`:
        - 役割: YAML形式の設定ファイルを読み込みます。
        - 引数: `config_path` (str): 設定ファイルのパス。
        - 戻り値: `dict`: 設定内容を格納した辞書。
        - 機能: 指定されたパスからYAMLファイルを読み込み、Pythonの辞書形式に変換します。
    - `load_secrets(secrets_path: str) -> dict`:
        - 役割: TOML形式のシークレットファイルを読み込みます。
        - 引数: `secrets_path` (str): シークレットファイルのパス。
        - 戻り値: `dict`: シークレット内容を格納した辞書。
        - 機能: GitHubトークンなどの機密情報を安全に読み込みます。
- **`src/generate_repo_list/repository_processor.py`**:
    - `fetch_repositories(username: str, token: str, limit: int = None) -> list`:
        - 役割: GitHub APIを使用して、指定されたユーザーのリポジトリ情報を取得します。
        - 引数: `username` (str): GitHubユーザー名、`token` (str): GitHubパーソナルアクセストークン、`limit` (int, optional): 取得するリポジトリ数の上限。
        - 戻り値: `list`: 取得したリポジトリ情報のリスト（辞書形式）。
        - 機能: `requests` ライブラリなどを用いてGitHub REST APIを呼び出し、リポジトリデータをフェッチします。
    - `process_repository_data(repo_data: dict, config: dict) -> dict`:
        - 役割: 取得した生のリポジトリデータを整形し、必要な情報を抽出・加工します。
        - 引数: `repo_data` (dict): GitHub APIから取得した個々のリポジトリデータ、`config` (dict): プロジェクト設定。
        - 戻り値: `dict`: 整形済みのリポジトリ情報。
        - 機能: リポジトリ名、説明、URL、言語、スター数などを抽出・加工し、他のモジュールが利用しやすい形式に変換します。
- **`src/generate_repo_list/project_overview_fetcher.py`**:
    - `fetch_project_overview(repo_name: str, config: dict) -> str`:
        - 役割: 各リポジトリの特定のパス（例: `generated-docs/project-overview.md`）からプロジェクト概要の3行説明を取得します。
        - 引数: `repo_name` (str): リポジトリ名、`config` (dict): プロジェクト設定。
        - 戻り値: `str`: 抽出されたプロジェクト概要の文字列。取得に失敗した場合は空文字列など。
        - 機能: GitHub APIを介してリポジトリ内のファイルを読み込み、設定されたセクションから概要をパースします。
- **`src/generate_repo_list/markdown_generator.py`**:
    - `generate_markdown_output(repositories: list, template_data: dict) -> str`:
        - 役割: 処理済みのリポジトリ情報とテンプレートデータを用いて、最終的なMarkdownコンテンツを生成します。
        - 引数: `repositories` (list): 整形済みリポジトリ情報のリスト、`template_data` (dict): テンプレートに埋め込む追加データ。
        - 戻り値: `str`: 生成されたMarkdown文字列。
        - 機能: Jinja2などのテンプレートエンジンや文字列フォーマットを利用して、HTMLやMarkdown要素を組み合わせた出力を作成します。

上記以外のファイルにも多くの関数が含まれますが、来訪者向けに主要な処理フローに関わるものを厳選しました。

## 関数呼び出し階層ツリー
提供された情報から直接的な関数呼び出し階層は特定できませんでしたが、プロジェクトの目的とファイル構造から主要な処理フローにおける関数呼び出しの概念的な階層を推測し、以下に示します。

```
generate_repo_list.py (main エントリポイント)
├── parse_arguments()  (コマンドライン引数を解析)
├── config_manager.load_config()  (設定ファイルを読み込み)
├── config_manager.load_secrets()  (GitHubトークンなどの機密情報を読み込み)
├── repository_processor.fetch_repositories()  (GitHub APIからリポジトリ一覧を取得)
│   └── (ループ: 各リポジトリに対して以下の処理を実行)
│       ├── project_overview_fetcher.fetch_project_overview()  (各リポジトリの概要を取得)
│       ├── readme_badge_extractor.extract_badges()  (READMEからバッジ情報を抽出)
│       ├── badge_generator.generate_badges()  (言語、ライセンスなどのバッジを生成)
│       ├── language_info.get_language_details()  (リポジトリの言語情報を処理)
│       └── statistics_calculator.calculate_stats()  (スター数などの統計情報を計算)
├── markdown_generator.generate_markdown_output()  (整形済みデータからMarkdownを生成)
│   └── template_processor.process_template() (Markdownテンプレートにデータを適用)
├── (生成されたMarkdownをファイルに書き出す処理)
└── (エラーハンドリングやログ出力)

---
Generated at: 2026-12-01 07:09:03 JST
