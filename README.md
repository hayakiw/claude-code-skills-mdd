# claude-code-skills-mdd

**Mockup Driven Development (MDD)** を Claude Code で実践するためのスキル・エージェント・テンプレート集。

モックアップを起点に、機能仕様書 → 画面設計書 → 実装、と段階的にドキュメントとコードを生成していく開発フローを支援する。

---

## Mockup Driven Development とは

「**最初に動く HTML モックアップを作り、それを設計と実装のすべての起点とする**」開発手法。

```
モックアップ（HTML）
        │
        ▼
   機能仕様書（md）
        │
        ▼
   画面設計書（md）
        │
        ▼
   実装（コード）
```

各フェーズで「AI が成果物を作る → 人間がレビューする」を 1 サイクルとして進める。本リポジトリは、この各フェーズで Claude Code が参照すべきテンプレート・規約・エージェントをまとめたもの。

詳細なフローは [docs/00_開発フロー.md](docs/00_開発フロー.md) を参照。

---

## ディレクトリ構成

```
.
├── CLAUDE.md                # プロジェクト概要・技術スタックの入口（案件ごとに記述）
├── README.md                # 本ファイル
├── docker-compose.yml       # 開発用 Docker 構成
├── docker/                  # Docker 関連ファイル
├── docs/
│   ├── 00_開発フロー.md      # MDD の進行手順
│   ├── 01_モックアップ/      # HTML モックアップ
│   ├── 02_機能仕様書/        # 機能仕様書（md）
│   └── 03_画面設計書/        # 画面設計書（md）
└── .claude/
    ├── agents/              # 専門エージェント（bug-fixer / code-reviewer / test-writer）
    ├── commands/            # スラッシュコマンド（/review / /test）
    ├── rules/               # コーディング規約・よくある間違い
    ├── skills/              # MDD 用テンプレート・補助スキル
    └── settings.json
```

---

## 使い方

### 1. プロジェクトを開始する

1. 本リポジトリをテンプレートとして新しい案件のリポジトリにコピーする。
2. [CLAUDE.md](CLAUDE.md) の `{...}` プレースホルダーを案件固有の情報で埋める（プロジェクト概要・技術スタック・LLM 利用方針など）。
3. [.claude/rules/coding-standards.md](.claude/rules/coding-standards.md) を案件の技術スタックに合わせて調整する。
4. Claude Code（`claude` コマンド）をリポジトリのルートで起動する。

### 2. 開発サイクルを回す

MDD の各フェーズで、Claude Code に次のように指示すれば、対応するスキルが自動的に参照される。

#### フェーズ 1：モックアップ作成

```
{機能名} のモックアップを docs/01_モックアップ/ 配下に作成してください。
参考画像：{参考画像のパス}
```

→ Claude Code が [mockup-template](.claude/skills/mockup-template/SKILL.md) スキルを読み込み、Tailwind CSS ベースの HTML を生成する。

#### フェーズ 2：機能仕様書の作成

```
docs/01_モックアップ/ のモックアップを元に、機能仕様書を作成してください。
```

→ Claude Code が [functional-spec-template](.claude/skills/functional-spec-template/SKILL.md) スキルを読み込み、`docs/02_機能仕様書/機能仕様書.md` を生成する。

#### フェーズ 3：画面設計書の作成

```
機能仕様書とモックアップを元に、{機能名} の画面設計書を作成してください。
```

→ Claude Code が [screen-design-template](.claude/skills/screen-design-template/SKILL.md) スキルを読み込み、`docs/03_画面設計書/{連番}_{機能名}.md` を生成する。

人間レビュー → 修正 → 承認 → コミット で確定させる。

#### フェーズ 4：実装

```
docs/03_画面設計書/{設計書} の {画面ID} を実装してください。
```

→ Claude Code が [coding-standards.md](.claude/rules/coding-standards.md) と [common-mistakes.md](.claude/rules/common-mistakes.md) を参照しながら、バックエンド／フロントエンドのコードを生成する。

詳細な指示テンプレートは [docs/00_開発フロー.md](docs/00_開発フロー.md) の「5. AI への指示テンプレート」を参照。

### 3. 補助コマンドを使う

実装後のレビュー・テストにはスラッシュコマンドが用意されている。

| コマンド | 内容 |
|----------|------|
| `/review` | 変更コードを品質・セキュリティ・パフォーマンスの観点でレビュー |
| `/test` | バックエンド・フロントエンド・E2E テストを実行し結果を確認 |

専門タスクは Agent として呼び出せる。

| エージェント | 内容 |
|--------------|------|
| `bug-fixer` | エラーログ解析と根本原因特定 |
| `code-reviewer` | コードレビュー専門 |
| `test-writer` | テストコードの自動生成 |

---

## 含まれるスキル一覧

| スキル | 役割 |
|--------|------|
| [mockup-template](.claude/skills/mockup-template/SKILL.md) | HTML + Tailwind CSS によるモックアップの共通フォーマット |
| [functional-spec-template](.claude/skills/functional-spec-template/SKILL.md) | 機能仕様書の共通フォーマット |
| [screen-design-template](.claude/skills/screen-design-template/SKILL.md) | 画面設計書の共通フォーマット |
| [project-structure](.claude/skills/project-structure/SKILL.md) | ディレクトリ構成と主要ファイルの役割 |
| [common-tasks](.claude/skills/common-tasks/SKILL.md) | 環境構築・Docker 操作・テスト・デプロイ手順 |
| [troubleshooting](.claude/skills/troubleshooting/SKILL.md) | よくあるエラーと対処法・FAQ |

---

## MDD で守るべき鉄則

[docs/00_開発フロー.md](docs/00_開発フロー.md) から抜粋：

- **設計を確定させてから実装に進む**（設計と実装の並行は矛盾の温床）。
- **1 サイクルの粒度は「機能 1 つ」または「画面 1 つ」まで**。
- **各サイクルで人間レビューを必ず挟む**。AI 単独で先に進めない。
- **未確定事項は推測で埋めない**。「未確定事項」セクションに残し、人間が確定させてから設計書に反映する。
- **AI に「やったこと」を要約で説明させない**。差分そのものを確認する。

---

## 参考

- [CLAUDE.md](CLAUDE.md) — プロジェクトの入口ドキュメント
- [docs/00_開発フロー.md](docs/00_開発フロー.md) — 開発フローの詳細
- [.claude/rules/coding-standards.md](.claude/rules/coding-standards.md) — コーディング規約
- [.claude/rules/common-mistakes.md](.claude/rules/common-mistakes.md) — よくある間違いと修正例
