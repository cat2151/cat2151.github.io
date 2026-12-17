Last updated: 2026-12-18

# Project Overview

## プロジェクト概要
- GitHub APIを使用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用にSEO最適化されたマークダウンファイルを生成します。
- 各リポジトリの `generated-docs/project-overview.md` から3行のプロジェクト説明を自動取得し、一覧ページにバッジ付きで分かりやすく表示します。
- 検索エンジンのクロール性を高めることで、リポジトリのインデックスを促進し、LLM等によるリポジトリ参照の効率化をサポートします。

## 技術スタック
- フロントエンド: [該当なし（Jekyll/GitHub Pagesを想定したMarkdown生成を出力するため）]
- 音楽・オーディオ: [該当なし]
- 開発ツール: [Ruff（Python向けの高速なコードスタイルチェッカー・リンター）]
- テスト: [pytest（Pythonの標準的で効率的なテストフレームワーク）]
- ビルドツール: [Jekyll（リポジトリ一覧のマークダウンを静的サイトとしてビルドする仕組み）]
- 言語機能: [Python 3（システムの主要なスクリプトおよび自動生成処理の実装言語）]
- 自動化・CI/CD: [ローカル開発重視の構成を採用しており、CI/CDに依存しないシンプルな運用をサポート]
- 開発標準: [.editorconfig（開発者間でコードエディタの設定やスタイルを統一するためのルール定義）]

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
- **.editorconfig**: 異なるエディタやIDE間でインデントや文字コードなどのコーディングスタイルを統一するための設定ファイル。
- **.github_automation/check_large_files/check-large-files.toml**: 大容量ファイルの混入をチェックする自動化スクリプトの設定ファイル。
- **.github_automation/check_large_files/scripts/check_large_files.py**: リポジトリ内に規定サイズを超える大容量ファイルが含まれていないかを検証するスクリプト。
- **.gitignore**: Gitの管理対象外とするファイルやディレクトリを指定するファイル。
- **LICENSE**: プロジェクトのオープンソースライセンス（MIT License）を定義するファイル。
- **README.md**: プロジェクトの概要、利用方法、設定手順などを記載したメインのドキュメント。
- **_config.yml**: Jekyllサイト全体の挙動やメタデータを定義する設定ファイル。
- **assets/**: ファビコンなどの静的アセット画像を格納するディレクトリ。
- **debug_project_overview.py**: プロジェクト概要取得機能をデバッグ・テストするためのスクリプト。
- **generated-docs/**: 自動生成されたドキュメントを格納するディレクトリ。
- **googled947dc864c270e07.html**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧が表示されるJekyll用のメインマークダウンファイル。
- **issue-notes/**: 開発の過程や特定のIssueに関するメモを記録するディレクトリ。
- **manifest.json**: Webアプリマニフェストファイル。
- **pytest.ini**: pytestによるテスト実行時の挙動を設定するファイル。
- **requirements-dev.txt**: 開発およびテスト時に必要なPythonパッケージの依存関係を定義するファイル。
- **requirements.txt**: 本番環境の動作に必要なPythonパッケージの依存関係を定義するファイル。
- **robots.txt**: 検索エンジンクローラーのアクセス制御を定義するファイル。
- **ruff.toml**: 高速なLinter/FormatterであるRuffの設定ファイル。
- **src/generate_repo_list/**: リポジトリ一覧の自動生成ロジックや各種モジュールを格納するコアディレクトリ。
- **test_project_overview.py**: プロジェクト概要の取得機能に特化した単体テストスクリプト。
- **tests/**: システム全体の各機能を検証するためのテストスイートを格納するディレクトリ。

## 関数詳細説明
- 実際のコード内における個別関数の詳細なシグネチャおよび定義情報が提供されていないため、詳細な関数リストの生成は省略します。

## 関数呼び出し階層ツリー
```
[関数呼び出し階層を特定できるコードレベルの詳細情報が提供されていないため、ツリーの生成を省略します]
```

---
Generated at: 2026-12-18 07:07:15 JST
