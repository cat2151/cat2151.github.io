Last updated: 2026-12-20

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成します。
- 各リポジトリのプロジェクト概要やバッジ情報を抽出し、検索エンジンのインデックス最適化をサポートします。
- 検索エンジン経由のクロール性を高めることで、LLMなどの外部ツールからのリポジトリ参照をスムーズにします。

## 技術スタック
- フロントエンド: [記載なし（JekyllおよびGitHub Pagesによる静的サイト配信）]
- 音楽・オーディオ: [該当なし]
- 開発ツール: [Ruff（コードスタイル自動修正・リントツール）、Pytest（テストフレームワーク）]
- テスト: [Pytest（単体テスト・統合テスト実行用フレームワーク）]
- ビルドツール: [Pythonビルドスクリプト、Jekyll（Markdownから静的サイトへのビルド）]
- 言語機能: [Python 3（コアスクリプトおよびテストコードの実装言語）]
- 自動化・CI/CD: [GitHub Actionsによる自動化（ローカル開発重視の構成）]
- 開発標準: [EditorConfig（コードエディタ間のフォーマット統一）、Ruff設定（ruff.tomlによるコード品質管理）]

## ファイル階層ツリー
```
.
├── .editorconfig
├── .github_automation/
│   └── check_large_files/
│       ├── README.md
│       ├── check-large-files.toml
│       └── scripts/
│           └── check_large_files.py
├── .gitignore
├── LICENSE
├── README.md
├── _config.yml
├── assets/
│   ├── favicon-16x16.png
│   ├── favicon-192x192.png
│   ├── favicon-32x32.png
│   ├── favicon-512x512.png
- ├── debug_project_overview.py
├── generated-docs/
├── googled947dc864c270e07.html
├── index.md
├── issue-notes/
│   └── 22.md
├── manifest.json
├── pytest.ini
├── requirements-dev.txt
├── requirements.txt
├── robots.txt
├── ruff.toml
├── src/
│   └── generate_repo_list/
│       ├── __init__.py
│       ├── badge_generator.py
│       ├── config.yml
│       ├── config_manager.py
│       ├── date_formatter.py
│       ├── generate_repo_list.py
│       ├── json_ld_template.json
│       ├── language_info.py
│       ├── markdown_generator.py
│       ├── project_overview_fetcher.py
│       ├── readme_badge_extractor.py
│       ├── repository_processor.py
│       ├── seo_template.yml
│       ├── statistics_calculator.py
│       ├── strings.yml
│       ├── template_processor.py
│       └── url_utils.py
├── test_project_overview.py
└── tests/
    ├── conftest.py
    ├── test_badge_generator_integration.py
    ├── test_check_large_files.py
    ├── test_config.py
    ├── test_date_formatter.py
    ├── test_environment.py
    ├── test_integration.py
    ├── test_markdown_generator.py
    ├── test_project_overview_fetcher.py
    ├── test_readme_badge_extractor.py
    └── test_repository_processor.py
```

## ファイル詳細説明
- **.editorconfig**: 異なるエディタ間でのコードスタイルやインデントなどのコーディング規約を統一するための設定ファイル。
- **.github_automation/check_large_files/check-large-files.toml**: 大容量ファイルの混入を防ぐためのチェックツールに関する設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: 指定サイズを超える大容量ファイルがリポジトリに含まれていないかを検知・チェックするスクリプト。
- **.gitignore**: Git管理から除外するファイルやディレクトリを指定する設定ファイル。
- **LICENSE**: プロジェクトの利用ライセンス（MITライセンス）を記載したファイル。
- **README.md**: プロジェクトの概要、利用方法、設定手順などを記したドキュメント。
- **_config.yml**: Jekyllサイト全体の設定を行う構成ファイル。
- **assets/**: ファビコンなどの静的アセットファイルを格納するディレクトリ。
- **debug_project_overview.py**: プロジェクト概要取得機能の動作確認やデバッグを行うためのスクリプト。
- **generated-docs/**: 自動生成されたドキュメント類を格納するディレクトリ。
- **googled947dc864c270e07.html**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧やコンテンツを表示するJekyll用のメインマークダウンファイル。
- **issue-notes/**: 開発時のIssueに関するノートやメモを保存するディレクトリ。
- **manifest.json**: Webアプリマニフェストファイル。
- **pytest.ini**: Pytestの実行オプションや環境設定を行うファイル。
- **requirements.txt**: 本番環境で使用するPythonパッケージの依存関係を定義したファイル。
- **requirements-dev.txt**: 開発およびテスト環境で使用するPythonパッケージの依存関係を定義したファイル。
- **robots.txt**: 検索エンジンのクローラーに対するアクセス制御ルールを記述したファイル。
- **ruff.toml**: 高速なPython用リンター・フォーマッターであるRuffの設定ファイル。
- **src/generate_repo_list/badge_generator.py**: リポジトリのステータスや言語に応じたバッジを生成するモジュール。
- **src/generate_repo_list/config.yml**: プロジェクト概要取得やAPI接続などの技術的パラメータを管理する設定ファイル。
- **src/generate_repo_list/config_manager.py**: 設定ファイル（config.ymlなど）の読み込みや管理を行うモジュール。
- **src/generate_repo_list/date_formatter.py**: 日付やタイムスタンプのフォーマット変換を行うモジュール。
- **src/generate_repo_list/generate_repo_list.py**: リポジトリ一覧生成プロセスのエントリポイントとなるメインスクリプト。
- **src/generate_repo_list/json_ld_template.json**: 構造化データ（JSON-LD）を生成するためのテンプレートファイル。
- **src/generate_repo_list/language_info.py**: プログラミング言語に関する情報を管理・提供するモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したデータをもとにSEO最適化されたマークダウンファイルを生成するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリのプロジェクト概要ファイルを外部から取得・解析するモジュール。
- **src/generate_repo_list/readme_badge_extractor.py**: READMEからバッジ情報を抽出するモジュール。
- **src/generate_repo_list/repository_processor.py**: GitHub APIから取得したリポジトリデータの加工・分類を行うモジュール。
- **src/generate_repo_list/seo_template.yml**: SEO関連の設定やメタ情報を管理するテンプレートファイル。
- **src/generate_repo_list/statistics_calculator.py**: リポジトリに関する統計情報（言語比率や件数など）を計算するモジュール。
- **src/generate_repo_list/strings.yml**: アプリケーション内で使用される表示メッセージや文言を一元管理するファイル。
- **src/generate_repo_list/template_processor.py**: 各種テンプレートとデータを組み合わせて出力形式に変換するモジュール。
- **src/generate_repo_list/url_utils.py**: URLの生成や検証などのユーティリティ関数を提供するモジュール。
- **test_project_overview.py**: プロジェクト概要機能単体のテストスクリプト。
- **tests/**: 各種機能の単体テストや統合テストコードを格納するディレクトリ。

## 関数詳細説明
- 実際のコードベースにおける各関数の詳細なシグネチャおよび個別の定義情報が抽出されていないため、現時点では詳細を記載できません。

## 関数呼び出し階層ツリー
```
[関数間の呼び出し関係を特定できる詳細な静的解析データが得られなかったため、ツリーの生成を省略します]
```

---
Generated at: 2026-12-20 07:06:03 JST
