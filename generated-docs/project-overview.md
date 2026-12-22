Last updated: 2026-12-23

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成します。
- 各リポジトリの概要やバッジ情報を組み込むことで、SEO最適化とLLMによる参照効率の向上を実現します。
- アクティブ状態やフォーク状況に応じた分類表示に加え、ローカル開発重視のシンプルな運用をサポートします。

## 技術スタック
- フロントエンド: 該当なし（JekyllおよびGitHub Pagesによる静的サイト配信）
- 音楽・オーディオ: 該当なし
- 開発ツール: `ruff`（コードスタイル設定・自動修正）
- テスト: `pytest`（自動テスト実行）
- ビルドツール: 該当なし
- 言語機能: Python（スクリプト実行およびリポジトリ処理の中核言語）
- 自動化・CI/CD: GitHub Actions関連の自動化設定
- 開発標準: `.editorconfig` や `ruff.toml` によるコード品質・統一ルールの維持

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
- **`.editorconfig`**: エディタ間で一貫したコーディングスタイルを保つための設定ファイル。
- **`.github_automation/`**: GitHub運用を効率化するための自動化スクリプトや設定群（大容量ファイルチェックなど）。
- **`assets/`**: ファビコンなどの静的アセットを格納するディレクトリ。
- **`debug_project_overview.py`**: プロジェクト概要の取得機能をデバッグするためのスクリプト。
- **`generated-docs/`**: 自動生成されたドキュメントを格納するディレクトリ。
- **`googled947dc864c270e07.html`**: Google Search Consoleなどのサイト認証用HTMLファイル。
- **`index.md`**: 生成されたリポジトリ一覧を表示するメインのマークダウンページ。
- **`issue-notes/`**: 開発時のIssueに関するノートを格納するディレクトリ。
- **`manifest.json`**: Webアプリ用のマニフェストファイル。
- **`pytest.ini`**: Pytestの実行環境・オプション設定ファイル。
- **`requirements.txt`**: 本番環境向けのPython依存パッケージ一覧。
- **`requirements-dev.txt`**: 開発・テスト環境向けのPython依存パッケージ一覧。
- **`robots.txt`**: 検索エンジンのクローラー制御用ファイル。
- **`ruff.toml`**: Ruffリンター/フォーマッターの設定ファイル。
- **`src/generate_repo_list/`**: リポジトリ一覧生成のコアロジックを格納するパッケージ。
  - `generate_repo_list.py`: CLIのエントリーポイントおよび全体制御スクリプト。
  - `config_manager.py`: 設定ファイル（config.yml）の読み込みと管理。
  - `project_overview_fetcher.py`: 各リポジトリからプロジェクト概要を非同期/同期取得するモジュール。
  - `markdown_generator.py`: 取得した情報からマークダウンを構築するモジュール。
  - `repository_processor.py`: GitHub APIから得たリポジトリ情報を処理するモジュール。
  - `badge_generator.py` / `readme_badge_extractor.py`: バッジの生成や抽出を行うモジュール。
- **`tests/`**: プロジェクト全体の各機能を検証するためのテストスイート。

## 関数詳細説明
*（提供された情報内において、具体的なソースコード中の個別関数の詳細定義や引数・戻り値の網羅的な記述が省略されているため、詳細説明は対象外またはスタブ状態となります）*

## 関数呼び出し階層ツリー
```
[関数呼び出し階層は検出されませんでした]
```

---
Generated at: 2026-12-23 07:07:03 JST
