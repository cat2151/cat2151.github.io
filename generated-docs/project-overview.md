Last updated: 2026-12-06

# Project Overview

## プロジェクト概要
- GitHub APIを活用してリポジトリ情報を自動取得し、JekyllベースのGitHub Pages用マークダウンファイルを生成します。
- 各リポジトリのプロジェクト概要やバッジ情報を抽出し、検索エンジンのクロール最適化とLLMによる参照性を向上させます。
- アクティブ・アーカイブ・フォークなどの分類や、SEO最適化されたリポジトリ一覧ページを手軽に構築できます。

## 技術スタック
- フロントエンド: Jekyll / GitHub Pages （マークダウンと静的サイト生成による高速なページ公開）
- 音楽・オーディオ: 該当なし（本プロジェクトに音声関連の技術は含まれません）
- 開発ツール: Python, pip, pytest, ruff （スクリプトの実行、テスト、およびコードスタイル管理）
- テスト: pytest （Pythonの単体テストおよび統合テストの実行）
- ビルドツール: 該当なし（静的アセットとPythonスクリプトによる構成）
- 言語機能: Python 3 （型ヒントや標準ライブラリを活用した堅牢なスクリプト実装）
- 自動化・CI/CD: ローカルスクリプト・GitHub Actions （ローカル実行を重視した自動化設計）
- 開発標準: Ruff （コードの自動フォーマットおよびリントによる品質統制）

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
│   └── favicon-32x32.png
│   └── favicon-512x512.png
├── debug_project_overview.py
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
- **README.md**: プロジェクトの概要、利用方法、設定手順などを記載した説明ドキュメント。
- **requirements.txt**: 本番環境で使用するPythonの依存パッケージ一覧。
- **requirements-dev.txt**: 開発およびテストで使用するPythonの依存パッケージ一覧。
- **pytest.ini**: テストフレームワークpytestの設定ファイル。
- **ruff.toml**: コードリンターおよびフォーマッターであるRuffの設定ファイル。
- **googled947dc864c270e07.html**: Google Search Consoleなどの所有権確認用HTMLファイル。
- **index.md**: 生成されたリポジトリ一覧やSEO対応コンテンツを表示するJekyll用のメインマークダウンファイル。
- **src/generate_repo_list/generate_repo_list.py**: GitHub APIから情報を取得し、リポジトリ一覧のマークダウン生成を統括するメインスクリプト。
- **src/generate_repo_list/config_manager.py**: アプリケーション設定やパラメータを管理するモジュール。
- **src/generate_repo_list/project_overview_fetcher.py**: 各リポジトリの概要ファイルを外部から取得・抽出するモジュール。
- **src/generate_repo_list/markdown_generator.py**: 取得したリポジトリ情報からマークダウン文字列を組み立てるモジュール。
- **src/generate_repo_list/badge_generator.py**: リポジトリ用のバッジマークダウンを生成するモジュール。
- **src/generate_repo_list/repository_processor.py**: リポジトリデータの加工や状態分類を行うモジュール。

## 関数詳細説明
- **各関数の詳細について**: 提供されたプロジェクト情報内において具体的な関数シグネチャ（引数・戻り値）の網羅的な定義が記載されていないため、ハルシネーションを防ぐ観点から詳細な個別関数説明は省略します。主な処理は `generate_repo_list.py` をはじめとするスクリプト内の各モジュールにおいて、GitHub API連携、設定読み込み、マークダウン生成などの役割ごとに分担して実装されています。

## 関数呼び出し階層ツリー
```
[関数呼び出し階層を特定できる詳細なコード定義情報がソース単位で提供されていないため、ツリー構造の生成を見合わせています]
```

---
Generated at: 2026-12-06 07:06:29 JST
