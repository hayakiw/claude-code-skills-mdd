---
name: mockup-template
description: モックアップ（HTML + CSS + JS による静的画面）を新規作成または更新する際に使用する共通フォーマット。docs/01_モックアップ/ 配下にモックアップを作成する時、または既存モックアップを改訂する時に必ず参照する。
---

# モックアップテンプレート

`docs/01_モックアップ/` 配下に作成する HTML モックアップのフォーマットを定義する。すべてのモックアップはこのテンプレートに従って統一感を保つこと。

モックアップは「**画面設計書の前提となる静的画面**」を提供することを目的とする。実装フェーズで使う実画面ではなく、機能・遷移・データ表示を視覚的に確認できる程度の精度で作成する。

> 本ファイルは案件非依存のテンプレートとして書かれている。
> 案件固有のプロダクト名・サイドバーメニュー・CDN URL・既存モックアップなどは、案件側のドキュメント（CLAUDE.md など）で管理する。

---

## 1. 構成方針

### 1.1 1 ファイル 1 画面（完結型）

- **1 つの画面 = 1 つの `.html` ファイル**。各 HTML ファイルは単独で完結し、ブラウザで直接開けば動作する。
- テンプレートエンジン（PHP/EJS/Pug 等）・ビルドツール（webpack/vite 等）・テンプレート include は **使わない**。
- 共通レイアウトを共有ファイル化しない。**ヘッダー／サイドバー／フッターは各ページに直接書く**。差分の整合は「7. 既存モックアップとの整合」で運用する。

### 1.2 配置先

```
docs/01_モックアップ/
├── 参考画像/            # （任意）紙面・既存システムの参考画像
├── index.html          # トップ画面（ダッシュボード等）
├── {機能}-{画面}.html  # 機能ごとの画面ファイル
└── README.md           # （任意）モックアップ公開先 URL 等の備考
```

### 1.3 ファイル名規則

- `{機能名}-{画面種別}.html` の形式（例：`customer-list.html`, `customer-edit.html`）。
- 機能名は **kebab-case** の英小文字（プロジェクトの用語と対応させる）。
- 画面種別は次の語彙で揃える：`list`（一覧）、`show`（詳細）、`edit`（登録・編集）、`import`（取込）、`add`（追加・開始）など。
- 詳細画面のタブ違いは `{機能}-show-{タブ名}.html`（例：`customer-show-todo.html`）。

---

## 2. 技術スタックと方針

### 2.1 採用技術

| 種別 | 採用 | 備考 |
|------|------|------|
| 構造 | HTML5 | DOCTYPE・lang・meta charset・viewport を必ず指定 |
| スタイル | **Tailwind CSS（CDN）** を最優先 | クラスベースで完結させ、独自 CSS は最小限 |
| 独自 CSS | ページ固有のみ | 各ファイルの `<head>` 内の `<style>` に書く |
| スクリプト | 素の JS（バニラ JS） | 1 ページで完結する範囲のインタラクション |
| アイコン | アイコンフォント（Font Awesome 等の CDN） | 統一感を保つため、1 種類のアイコンセットに揃える |
| 画像 | できるだけ使わない | アイコン・カラーブロック・ダミーテキストで代替 |

### 2.2 やらないこと

- ビルド（webpack / vite / Tailwind CLI 等）を必要とする構成にしない。**1 ファイル開けば動く** ことを最優先する。
- API 呼び出し・実データ取得・認証・セッション管理などのロジックは入れない（ダミーデータをハードコーディング）。
- TypeScript・JSX・SCSS など、生のブラウザで動かない記法は使わない。
- 大きな JS ライブラリ（jQuery, Vue, React 等）は使わない。
- **共通レイアウトの include / コンポーネント分割は行わない**。各ファイルは自己完結する。

### 2.3 ダミーデータ・状態の扱い

- 実データはハードコーディングする（変数化せず、HTML に直書きでよい）。
- 異なる状態（契約中／削除済・正常／エラー・ローディング中など）は **別ファイル** または **HTML 内の別ブロック** で並べて表示する。
- 数件のサンプル行（2〜3 行）を埋めて、空状態と件数有りの両方を伝える。

---

## 3. HTML ファイルの基本骨格

すべてのページは次のテンプレートをコピーして書く。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{プロダクト名} - {画面名}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        #sidebar { transition: transform 0.3s ease-in-out; }
        /* ページ固有 CSS をここに */
    </style>
</head>
<body class="bg-slate-50 flex h-screen font-sans text-slate-700 overflow-hidden">

    <!-- モバイル用オーバーレイ -->
    <div id="overlay" class="fixed inset-0 bg-black opacity-50 z-20 hidden lg:hidden" onclick="toggleSidebar()"></div>

    <!-- サイドバー（4 章のサイドバー HTML をコピー、activeMenu に応じてクラスを書き換え） -->
    <aside id="sidebar" class="...">
        ...
    </aside>

    <!-- メインコンテンツ（5 章のページタイプ別パターンから選んで書く） -->
    <main class="flex-1 flex flex-col min-w-0 overflow-hidden">
        <header class="bg-white border-b border-slate-200 px-4 py-4 lg:px-8 flex items-center justify-between sticky top-0 z-10">
            <!-- 左：ハンバーガー + 戻る + タイトル -->
            <!-- 右：アクションボタン群 -->
        </header>

        <div class="flex-1 overflow-y-auto p-4 lg:p-8">
            <div class="max-w-7xl mx-auto">
                <!-- 本体 -->
            </div>
        </div>
    </main>

    <!-- 共通 JS（サイドバー開閉などのインタラクション） -->
    <script>
        function toggleSidebar() {
            const sidebar = document.getElementById('sidebar');
            const overlay = document.getElementById('overlay');
            const isDesktop = window.matchMedia('(min-width: 1024px)').matches;
            if (isDesktop) {
                sidebar.classList.toggle('lg:hidden');
                return;
            }
            if (sidebar.classList.contains('-translate-x-full')) {
                sidebar.classList.remove('-translate-x-full');
                overlay.classList.remove('hidden');
            } else {
                sidebar.classList.add('-translate-x-full');
                overlay.classList.add('hidden');
            }
        }
        function toggleSubmenu(btn) {
            const submenu = btn.nextElementSibling;
            const chevron = btn.querySelector('.fa-chevron-down');
            submenu.classList.toggle('hidden');
            if (chevron) chevron.classList.toggle('rotate-180');
        }
        /* ページ固有 JS をここに */
    </script>
</body>
</html>
```

---

## 4. サイドバー HTML（コピー用）

サイドバーは **各ページに直接書く**。アクティブメニューだけ書き換える。

```html
<aside id="sidebar" class="fixed inset-y-0 left-0 w-64 bg-[#111827] text-white flex flex-col z-30 transform -translate-x-full lg:translate-x-0 lg:static lg:inset-0">
    <div class="p-6 flex items-center justify-between">
        <h1 class="text-xl font-bold tracking-tight"><a href="index.html">{プロダクト名}</a></h1>
        <button onclick="toggleSidebar()" class="lg:hidden text-slate-400 hover:text-white">
            <i class="fa-solid fa-xmark text-2xl"></i>
        </button>
    </div>
    <nav class="flex-1 px-4 space-y-2 overflow-y-auto">
        <!-- 通常メニュー（アクティブ時のクラスを切替） -->
        <a href="{href}.html" class="flex items-center space-x-3 {ACTIVE_CLASS or INACTIVE_CLASS}">
            <i class="fa-solid {icon} w-5 text-center"></i>
            <span class="font-medium">{表示名}</span>
        </a>

        <!-- サブメニュー付き -->
        <div class="space-y-1">
            <button type="button" onclick="toggleSubmenu(this)" class="w-full flex items-center justify-between {GROUP_ACTIVE_CLASS or INACTIVE_CLASS}">
                <span class="flex items-center space-x-3">
                    <i class="fa-solid {icon} w-5 text-center"></i>
                    <span class="font-medium">{親メニュー名}</span>
                </span>
                <i class="fa-solid fa-chevron-down text-[10px] transition-transform {rotate-180 を子がアクティブな時付与}"></i>
            </button>
            <div class="pl-9 space-y-1 {子がアクティブでない時は hidden}">
                <a href="{child-href}.html" class="{SUB_ACTIVE_CLASS or SUB_INACTIVE_CLASS}">{子表示名}</a>
            </div>
        </div>
    </nav>
    <div class="p-4 border-t border-slate-800 bg-slate-900/50">
        <!-- ログインユーザー表示エリア（ダミー） -->
    </div>
</aside>
```

**アクティブ／非アクティブのクラス**

```text
ACTIVE_CLASS        = bg-blue-600 text-white px-4 py-3 rounded-xl transition shadow-lg shadow-blue-900/20
INACTIVE_CLASS      = text-slate-400 hover:bg-slate-800 hover:text-white px-4 py-3 rounded-xl transition
GROUP_ACTIVE_CLASS  = text-white bg-slate-800 px-4 py-3 rounded-xl transition
SUB_ACTIVE_CLASS    = bg-blue-600 text-white block pl-4 pr-3 py-2 rounded-lg text-sm transition
SUB_INACTIVE_CLASS  = text-slate-400 hover:bg-slate-800 hover:text-white block pl-4 pr-3 py-2 rounded-lg text-sm transition
```

ページ作成時は、現在のページに該当するメニュー項目だけ ACTIVE 系のクラスを当てる。それ以外は INACTIVE 系。

---

## 5. ページタイプ別の基本パターン

| タイプ | 主な要素 |
|--------|----------|
| 一覧画面 | ページヘッダー（タイトル＋新規ボタン＋取込ボタン）／検索＋フィルタ／テーブル／ページネーション |
| 詳細画面 | ページヘッダー（戻る＋タイトル＋編集ボタン）／左カラム（基本情報カード）＋右カラム（タブ＋タブコンテンツ） |
| 登録・編集画面 | ページヘッダー（戻る＋キャンセル＋保存）／セクション分割されたフォーム |
| 取込画面 | ページヘッダー／ドロップゾーン／注意事項／実行ボタン |
| ダッシュボード | KPI カードグリッド／主要リスト |

### 5.1 共通 UI コンポーネント

頻出する UI は Tailwind クラスの組み合わせをコピーして使う。新規発明はしない。

| コンポーネント | 基本クラス例 |
|----------------|--------------|
| カード | `bg-white rounded-2xl shadow-sm border border-slate-100 p-6` |
| プライマリボタン | `bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 text-sm font-bold` |
| セカンダリボタン | `bg-white border border-slate-200 text-slate-600 px-4 py-2 rounded-lg hover:bg-slate-50 text-sm font-medium` |
| 入力欄 | `w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 outline-none` |
| ステータスバッジ | `inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-{color}-100 text-{color}-700` |
| テーブル | `w-full text-left border-collapse`、見出し `bg-slate-50 text-xs font-bold text-slate-500 uppercase`、行 `hover:bg-slate-50/50 divide-y divide-slate-100` |
| タブ | アクティブ `border-b-2 border-blue-600 text-blue-600`、非アクティブ `border-b-2 border-transparent text-slate-400` |
| モーダル | オーバーレイ `fixed inset-0 bg-black/50 z-50 flex items-center justify-center`、本体 `bg-white rounded-2xl shadow-2xl max-w-2xl w-full mx-4` |

### 5.2 レスポンシブ

- **PC（≥1024px）**：サイドバー常時表示。ハンバーガークリックで非表示／表示を切替（メインコンテンツが全幅化）。
- **モバイル（<1024px）**：サイドバーは既定で非表示。ハンバーガーでスライドイン、オーバーレイクリックで閉じる。
- メインコンテンツの最大幅は `max-w-7xl mx-auto` を基本とする。

---

## 6. デザイン規約

### 6.1 カラー

- **背景**：`bg-slate-50`（ボディ）／`bg-white`（カード）
- **本文文字**：`text-slate-700`（標準）／`text-slate-800`（強調）／`text-slate-400`（補足）
- **プライマリ**：`blue-600`（ボタン・リンク・アクティブ）
- **ステータス色**：成功 `emerald`、注意 `amber`、警告 `rose` または `red`、情報 `blue`、中立 `slate`
- ダークモード対応：プロジェクトの方針に従う（既定では対応しない）。

### 6.2 角丸・影

- カード／コンテナ：`rounded-2xl shadow-sm border border-slate-100`
- ボタン：`rounded-lg`
- 入力欄：`rounded-xl`
- 影は `shadow-sm` を基準。フォーカス時／ホバー時のみ `shadow-md` まで強める。

### 6.3 余白

- ページ余白：`p-4 lg:p-8`
- カード内余白：`p-6`
- セクション間：`space-y-8`（縦）／`gap-8`（グリッド）

### 6.4 タイポグラフィ

- ページタイトル：`text-lg lg:text-xl font-bold text-slate-800`
- セクション見出し：`font-bold text-slate-800`
- ラベル（小見出し）：`text-xs font-bold text-slate-500 uppercase tracking-wider`
- 本文：`text-sm text-slate-700`
- 補足：`text-xs text-slate-400`

### 6.5 アイコン

- アイコンセットは 1 種類に統一する（Font Awesome を既定）。
- ボタン内のアイコンは `space-x-2` で文字と組み合わせる。
- 単体アイコンには必ず色クラスを当てる（`text-slate-400` など）。

### 6.6 アクセシビリティ最低限

- `<html lang>` を指定する。
- フォーム要素には `<label>` を関連付ける（モックアップ精度でよいが、構造は守る）。
- ボタンは `<button>` または `<a>`、クリック可能な `<div>` は使わない。

---

## 7. インタラクションの実装方針

モックアップの JS は **画面の見た目を理解するための最低限のインタラクション** に留める。

### 7.1 入れてよい動作

- サイドバーの開閉
- サブメニューの開閉
- モーダルの開閉
- タブの切替
- ドラッグ＆ドロップ風のファイル選択 UI
- ボタン押下時のダミー遷移（`location.href = '...html'`）

### 7.2 入れない動作

- API 呼び出し、`fetch` での実データ取得
- フォーム送信のサーバー連携
- 認証・セッション管理
- 状態管理ライブラリ

### 7.3 JS の書き方

- 共通インタラクション（サイドバー・サブメニュー）の関数は、3 章の骨格にあるブロックを各ページにそのままコピーする。
- ページ固有の JS はその下に追記する。

---

## 8. 既存モックアップとの整合

### 8.1 揃えるべき項目

| 項目 | 揃える内容 |
|------|------------|
| サイドバーメニュー | 新規ページを追加したら、**すべての既存ページのサイドバー HTML にも同じ項目を追加** する |
| ページタイトル形式 | `{プロダクト名} - {画面名}` の形式 |
| ヘッダーアクションの並び | 「補助操作（左）→ 主要操作（右）」の順 |
| 戻るボタンの位置 | ハンバーガーの右、タイトルの左 |
| プライマリボタンの位置 | ページヘッダーの右端 |
| 「キャンセル / 保存」ボタンの順 | 左にキャンセル（テキスト）、右に保存（プライマリ） |
| ステータスバッジの色 | プロジェクトで定めた色（6.1 のステータス色）を一貫して使う |

> 共通レイアウトを共有ファイル化しない方針のため、**サイドバー変更時は全ページに同じ変更を反映する** 必要がある。漏れがないかチェックリスト（9 章）で確認する。

### 8.2 新規ページ作成手順

1. 既存ページのうち、目的に近いタイプ（一覧／詳細／編集／取込）を **コピー** して新ファイル名で保存する。
2. `<title>` を `{プロダクト名} - {画面名}` に書き換える。
3. サイドバーのアクティブ／非アクティブクラスを新画面用に書き換える。
4. ページヘッダー（タイトル、アクション、戻る）を新画面用に書き換える。
5. 本体のコンテンツを差し替える（Tailwind のクラスは 5.1 のコンポーネント表を流用）。
6. **既存のすべてのページのサイドバー HTML** に新ページのメニュー項目を追加する（必要な場合）。
7. ブラウザで開いて表示を確認する。サイドバー開閉・モバイル表示まで確認する。

---

## 9. 確認チェックリスト

新規／改訂したモックアップは以下を確認してから完了とする。

- [ ] ファイルを直接ブラウザで開いて表示崩れがない
- [ ] サイドバーの該当メニューがアクティブになっている
- [ ] PC 表示（≥1024px）／モバイル表示（<768px）の両方で破綻していない
- [ ] サイドバーの開閉・サブメニューの開閉が動作する
- [ ] モーダル・タブ切替などのインタラクションが動作する
- [ ] ステータスバッジ・ボタン・カードの **クラスが既存ページと揃っている**
- [ ] `<title>` ・ヘッダータイトル・サイドバーのアクティブが一貫している
- [ ] サンプルデータが現実的な内容（プレースホルダーすぎない、機微情報を含まない）
- [ ] 画面設計書を後から書く担当者が、操作の意図を読み取れる程度の詳細度になっている
- [ ] サイドバーにメニューを追加・変更した場合、**全ページに同じ変更を反映** した

