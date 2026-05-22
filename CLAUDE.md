# CLAUDE.md

このファイルは、このリポジトリ内のコードを操作する際に Claude Code (claude.ai/code) にガイダンスを提供します。

> 本ファイルは案件非依存のテンプレートとして書かれている。
> プロジェクトを開始する際は、各セクションの `{...}` プレースホルダーを案件固有の値で埋める。

## プロジェクト概要

{プロジェクトの目的・対象ユーザー・主要価値を 2〜4 行で記述する}

主な機能の一覧は [docs/02_機能仕様書/機能仕様書.md](docs/02_機能仕様書/機能仕様書.md) を参照。

## 技術スタック

- バックエンド：Python / FastAPI
- フロントエンド：Next.js / TypeScript / Tailwind CSS
- データベース：MySQL
- インフラ：Docker

## 開発ガイド

開発フロー・テンプレート・規約は以下を参照する。

| ドキュメント | 内容 |
|--------------|------|
| [docs/00_開発フロー.md](docs/00_開発フロー.md) | AI と人間の協働で進める開発フロー |
| [.claude/skills/functional-spec-template/SKILL.md](.claude/skills/functional-spec-template/SKILL.md) | 機能仕様書の共通フォーマット |
| [.claude/skills/mockup-template/SKILL.md](.claude/skills/mockup-template/SKILL.md) | モックアップ（HTML + Tailwind CSS）の共通フォーマット |
| [.claude/skills/screen-design-template/SKILL.md](.claude/skills/screen-design-template/SKILL.md) | 画面設計書の共通フォーマット |
| [.claude/skills/project-structure/SKILL.md](.claude/skills/project-structure/SKILL.md) | ディレクトリ構成と主要ファイルの役割 |
| [.claude/skills/common-tasks/SKILL.md](.claude/skills/common-tasks/SKILL.md) | 環境構築、Docker 操作、テスト・デバッグ、デプロイ手順 |
| [.claude/skills/troubleshooting/SKILL.md](.claude/skills/troubleshooting/SKILL.md) | よくあるエラーと対処法、FAQ |
| [.claude/rules/coding-standards.md](.claude/rules/coding-standards.md) | コーディング規約（命名規則、レイヤー構成、API レスポンス形式など） |
| [.claude/rules/common-mistakes.md](.claude/rules/common-mistakes.md) | よくある間違いと修正例 |

## AI／LLM 利用方針

{プロジェクトで採用する LLM・音声認識などの方針を必要に応じて記述する。利用しない場合は本セクションごと削除してよい}

## ドキュメント構成

```
docs/
├── 00_開発フロー.md         # 開発フロー
├── 01_モックアップ/         # 各画面モックアップ
├── 02_機能仕様書/           # 機能仕様書（md）
└── 03_画面設計書/           # 画面設計書
```
