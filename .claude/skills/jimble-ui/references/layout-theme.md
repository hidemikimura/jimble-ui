<!-- 生成物: scripts/gen-skill.ts が scripts/skill-template.md・scripts/skill-references・custom-elements.json・site/examples から作る。直接編集しない。 -->

# 枠組み（app-shell・ナビゲーション・タブ・ルーター・レイアウト）とテーマ

管理画面の骨格（app-shell）と、テーマ（CSS 変数）の詳細。

### 一覧ページの骨格（app-shell + page-header + tabs + table + pagination）

```html
<jimble-app-shell>
  <strong slot="header">jimble 管理画面</strong>

  <jimble-sidebar-nav slot="sidebar">
    <jimble-nav-item href="#">ダッシュボード</jimble-nav-item>
    <jimble-nav-item href="#" current>注文</jimble-nav-item>
    <jimble-nav-item href="#">顧客</jimble-nav-item>
  </jimble-sidebar-nav>

  <jimble-page-header heading="注文" description="受け付けた注文の一覧です。">
    <jimble-breadcrumb slot="breadcrumb">
      <jimble-breadcrumb-item href="#">ホーム</jimble-breadcrumb-item>
      <jimble-breadcrumb-item>注文</jimble-breadcrumb-item>
    </jimble-breadcrumb>
    <jimble-button slot="actions" variant="primary">新規注文</jimble-button>
  </jimble-page-header>

  <jimble-tabs label="注文の絞り込み" style="margin-top: 1rem">
    <jimble-tab value="all">すべて</jimble-tab>
    <jimble-tab value="open">未処理</jimble-tab>
    <jimble-tab-panel value="all">
      <jimble-card>
        <jimble-table label="注文一覧">
          <jimble-table-header>
            <jimble-table-row>
              <jimble-table-head-cell>注文番号</jimble-table-head-cell>
              <jimble-table-head-cell>顧客</jimble-table-head-cell>
              <jimble-table-head-cell align="end">金額</jimble-table-head-cell>
            </jimble-table-row>
          </jimble-table-header>
          <jimble-table-body>
            <jimble-table-row
              ><jimble-table-cell header>#1024</jimble-table-cell
              ><jimble-table-cell>山田 太郎</jimble-table-cell
              ><jimble-table-cell align="end">¥12,800</jimble-table-cell></jimble-table-row
            >
            <jimble-table-row
              ><jimble-table-cell header>#1023</jimble-table-cell
              ><jimble-table-cell>佐藤 花子</jimble-table-cell
              ><jimble-table-cell align="end">¥3,400</jimble-table-cell></jimble-table-row
            >
            <jimble-table-row
              ><jimble-table-cell header>#1022</jimble-table-cell
              ><jimble-table-cell>鈴木 一郎</jimble-table-cell
              ><jimble-table-cell align="end">¥58,000</jimble-table-cell></jimble-table-row
            >
          </jimble-table-body>
        </jimble-table>
        <div slot="footer">
          <jimble-pagination page="1" total="243" page-size="20" size="sm"></jimble-pagination>
        </div>
      </jimble-card>
    </jimble-tab-panel>
    <jimble-tab-panel value="open">未処理の注文はありません。</jimble-tab-panel>
  </jimble-tabs>
</jimble-app-shell>
```

### サイドバーを細くできる管理画面

`jimble-app-shell` に `sidebar-collapsible` を付けると、ヘッダーのボタンで、サイドバーを「アイコンだけの細い表示」と「項目名つきの広い表示」に切り替えられる（広い画面のみ）。細い表示でも、マウスを重ねる・フォーカスすると広がって、項目名と子項目（`jimble-nav-group`）が使える。**項目には `slot="icon"` のアイコンを付ける**（ない項目は頭文字になる）。状態は `sidebar-collapsed` で、切り替わると `jimble-sidebar-toggle`（`detail.collapsed`）が出る。

```html
<jimble-app-shell sidebar-collapsible>
  <strong slot="header">jimble 管理画面</strong>

  <jimble-sidebar-nav slot="sidebar">
    <jimble-nav-item href="#" current>
      <jimble-icon slot="icon" name="home"></jimble-icon>ダッシュボード
    </jimble-nav-item>
    <jimble-nav-item href="#">
      <jimble-icon slot="icon" name="shopping-cart"></jimble-icon>注文
    </jimble-nav-item>
    <jimble-nav-item href="#">
      <jimble-icon slot="icon" name="users"></jimble-icon>顧客
    </jimble-nav-item>
    <jimble-nav-group label="設定">
      <jimble-icon slot="icon" name="cog-6-tooth"></jimble-icon>
      <jimble-nav-item href="#">プロフィール</jimble-nav-item>
      <jimble-nav-item href="#">チーム</jimble-nav-item>
    </jimble-nav-group>
  </jimble-sidebar-nav>

  <jimble-page-header
    heading="ダッシュボード"
    description="ヘッダー左のボタンで、サイドバーを細くできます。細いときも、マウスを重ねると項目名と子項目が出ます。"
  ></jimble-page-header>
  <jimble-card style="margin-top: 1rem">
    <p style="margin: 0">ここに本文が入ります。</p>
  </jimble-card>
</jimble-app-shell>
```

### 既製のテーマを使う

`ocean`（青・角丸小）・`forest`（緑）・`plum`（紫・角丸大）・`sand`（橙）・`high-contrast`（高コントラスト。文字 7:1・枠とアイコン 4.5:1・フォーカスの輪 3px）がある。CSS を 1 つ読み込むと、主色・灰色・角丸が、ライトとダークの両方で変わる（コントラストは自動テストで保証済み）。

```html
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/npm/@hidemikimura/jimble-ui@0/dist/themes/ocean.css"
/>
```

npm では `import '@hidemikimura/jimble-ui/themes/ocean.css'`。テーマの上に `:root { --jimble-…: … }` を書けば、読み込む順によらず、そちらが勝つ（テーマを出発点に一部だけ変えられる）。ページの一部だけ別のテーマにするには、テーマの CSS を読み込んだうえで、要素に `data-jimble-theme="forest"` を付ける。JS で切り替えるなら、使うテーマを全部読み込み、`document.documentElement.dataset.jimbleTheme` を書き換える。**`tokens.css` と一緒に読み込まない**（`tokens.css` が勝ち、テーマが効かない）。存在しないテーマ名を書かない（上の 4 つだけ）。

```html
<div style="display: grid; gap: 1rem; grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr))">
  <section data-jimble-theme="ocean" aria-label="ocean">
    <jimble-card>
      <div slot="header" class="row" style="justify-content: space-between">
        <strong>ocean</strong>
        <jimble-badge variant="primary">青</jimble-badge>
      </div>
      <div class="stack">
        <jimble-field label="名前">
          <jimble-input value="山田 太郎"></jimble-input>
        </jimble-field>
        <jimble-switch checked>通知を受け取る</jimble-switch>
      </div>
      <div slot="footer" class="row" style="justify-content: flex-end">
        <jimble-button>キャンセル</jimble-button>
        <jimble-button variant="primary">保存</jimble-button>
      </div>
    </jimble-card>
  </section>
  <section data-jimble-theme="forest" aria-label="forest">
    <jimble-card>
      <div slot="header" class="row" style="justify-content: space-between">
        <strong>forest</strong>
        <jimble-badge variant="primary">緑</jimble-badge>
      </div>
      <div class="stack">
        <jimble-field label="名前">
          <jimble-input value="山田 太郎"></jimble-input>
        </jimble-field>
        <jimble-switch checked>通知を受け取る</jimble-switch>
      </div>
      <div slot="footer" class="row" style="justify-content: flex-end">
        <jimble-button>キャンセル</jimble-button>
        <jimble-button variant="primary">保存</jimble-button>
      </div>
    </jimble-card>
  </section>
  <section data-jimble-theme="plum" aria-label="plum">
    <jimble-card>
      <div slot="header" class="row" style="justify-content: space-between">
        <strong>plum</strong>
        <jimble-badge variant="primary">紫</jimble-badge>
      </div>
      <div class="stack">
        <jimble-field label="名前">
          <jimble-input value="山田 太郎"></jimble-input>
        </jimble-field>
        <jimble-switch checked>通知を受け取る</jimble-switch>
      </div>
      <div slot="footer" class="row" style="justify-content: flex-end">
        <jimble-button>キャンセル</jimble-button>
        <jimble-button variant="primary">保存</jimble-button>
      </div>
    </jimble-card>
  </section>
  <section data-jimble-theme="sand" aria-label="sand">
    <jimble-card>
      <div slot="header" class="row" style="justify-content: space-between">
        <strong>sand</strong>
        <jimble-badge variant="primary">橙</jimble-badge>
      </div>
      <div class="stack">
        <jimble-field label="名前">
          <jimble-input value="山田 太郎"></jimble-input>
        </jimble-field>
        <jimble-switch checked>通知を受け取る</jimble-switch>
      </div>
      <div slot="footer" class="row" style="justify-content: flex-end">
        <jimble-button>キャンセル</jimble-button>
        <jimble-button variant="primary">保存</jimble-button>
      </div>
    </jimble-card>
  </section>
  <section data-jimble-theme="high-contrast" aria-label="high-contrast">
    <jimble-card>
      <div slot="header" class="row" style="justify-content: space-between">
        <strong>high-contrast</strong>
        <jimble-badge variant="primary">高コントラスト</jimble-badge>
      </div>
      <div class="stack">
        <jimble-field label="名前">
          <jimble-input value="山田 太郎"></jimble-input>
        </jimble-field>
        <jimble-switch checked>通知を受け取る</jimble-switch>
      </div>
      <div slot="footer" class="row" style="justify-content: flex-end">
        <jimble-button>キャンセル</jimble-button>
        <jimble-button variant="primary">保存</jimble-button>
      </div>
    </jimble-card>
  </section>
</div>
```

### 余白の段階（密度）

`density.css`（npm は `@hidemikimura/jimble-ui/density.css`、CDN は `dist/density.css`）を読み込み、`<html>` か要素に `data-jimble-density` を付ける: `compact`（余白 3px・高さ 28/32/36）・`default`（既定。4px・32/36/40）・`comfortable`（5px・36/40/44）・`spacious`（6px・40/44/48）。要素に付ければその中だけ、入れ子は内側が優先。変わるのは `--jimble-spacing` と `--jimble-control-height-*` だけ（チェックボックス・アイコンなどの小さな印も一緒に大きさが変わる。文字の大きさは変わらない）。利用者が書いた CSS 変数が優先する。

### 角丸・文字・余白を、倍率でまとめて変える

`--jimble-radius-scale`（角丸の sm〜xl にかける。既定 1、0 で角なし）、`--jimble-font-size-scale`（文字の xs〜xl と行の高さにかける。既定 1）、`--jimble-spacing`（余白の基準。既定 0.25rem）。段階ごとの変数（`--jimble-radius-lg` など）を書くと、そちらが優先する。文字を大きくしてもボタン・入力欄の高さは変わらない（`--jimble-control-height-*` で変える）。

### 色・太さ・影・角丸を、テーマで変える

`:root` に CSS 変数を書く。**枠の色は、用途別に分けられる**: `--jimble-color-ring-card`（カードの枠）・`--jimble-color-ring-divider`（区切り線）・`--jimble-color-ring-button`（ボタンの枠）。ほかに、文字の太さ `--jimble-font-weight-medium` / `-semibold`、影 `--jimble-card-shadow` / `--jimble-input-shadow` / `--jimble-button-shadow`、`--jimble-badge-radius`、ツールチップ `--jimble-tooltip-bg` / `-text`、スイッチの丸 `--jimble-switch-thumb-bg` / `-ring`、表の見出し `--jimble-table-header-bg` / `-text`、`--jimble-breadcrumb-justify`（`center` で中央）、`--jimble-page-header-heading-weight`。ボタンの背景と hover の色は、種類ごと（`--jimble-button-primary-bg` / `-bg-hover` / `-fg-hover`。`secondary`・`danger`・`ghost` も同じ。種類ごとの変数は、共通の `--jimble-button-bg` より優先）。色の付いた面（アラートなど）で白ボタンを馴染ませるなら `--jimble-button-secondary-bg: transparent`。**文字の色だけ変えるとき**は、`-bg-hover` に元の背景色（ghost なら `transparent`）を書く。メニュー・セレクト・コンボボックス・左右分割の選択の項目の hover は `--jimble-color-item-hover`、ページネーションの影は `--jimble-pagination-shadow`（`none` で影なし。既定はボタンの影と同じ）。小さなアイコンボタン（コンボボックスの × と開閉、日付のカレンダー、ファイルの削除、ダイアログ・通知の閉じる）の hover は `--jimble-icon-button-hover-bg`（`transparent` で背景なし）と `--jimble-icon-button-hover-fg`、「ファイルを選択」は `--jimble-file-input-button-hover-bg` / `-fg`。カンバンの列の「+」は `jimble-button variant="ghost"` なので、`jimble-kanban-column { --jimble-button-ghost-bg-hover: transparent; --jimble-button-ghost-fg-hover: 色; }` のように、列に限って指定できる。表の行の hover は `--jimble-table-row-hover-bg`、暗幕の濃さだけは `--jimble-backdrop-opacity`（色ごと変えるなら `--jimble-color-backdrop`）。**面の高さは、背景と影を組みで変える**: 持ち上がった面（カンバンのカード）は `--jimble-color-surface-raised` と `--jimble-shadow-raised`、重なる面（ダイアログ・メニュー・通知など）は `--jimble-color-surface-overlay` と `--jimble-shadow-overlay`。無効な部品の薄さは `--jimble-opacity-disabled`（既定 0.5）、読み込み中の表は `--jimble-opacity-loading`（既定 0.6）。一覧は <https://hidemikimura.github.io/jimble-ui/guide/theming/> の「テーマで変えられる項目」を参照。

### ヘッダー・サイドバーの色とアイコンの大きさ

`jimble-app-shell`（または `:root`）に、CSS 変数で指定する。`--jimble-app-shell-header-bg` / `-header-text` / `-header-hover-bg` / `-header-ring`、`--jimble-app-shell-sidebar-bg` / `-sidebar-ring`、`--jimble-sidebar-nav-text` / `-icon-color` / `-icon-size` / `-hover-bg` / `-current-bg` / `-current-text` / `-ring-focus`。**背景を暗くするときは、文字・アイコン・ホバー・現在のページ・フォーカスの色も一緒に変える**（文字 4.5:1、アイコン 3:1）。アイコンの大きさは `jimble-icon` にだけ効く。

```html
<jimble-app-shell
  sidebar-collapsible
  style="
    --jimble-app-shell-header-bg: #0f172a;
    --jimble-app-shell-header-text: #f8fafc;
    --jimble-app-shell-header-hover-bg: #1e293b;
    --jimble-app-shell-header-ring: #0f172a;
    --jimble-app-shell-sidebar-bg: #0f172a;
    --jimble-app-shell-sidebar-ring: #0f172a;
    --jimble-sidebar-nav-text: #cbd5e1;
    --jimble-sidebar-nav-icon-color: #94a3b8;
    --jimble-sidebar-nav-icon-size: 1.5rem;
    --jimble-sidebar-nav-hover-bg: #1e293b;
    --jimble-sidebar-nav-current-bg: #4338ca;
    --jimble-sidebar-nav-current-text: #ffffff;
    --jimble-sidebar-nav-ring-focus: #a5b4fc;
  "
>
  <strong slot="header">jimble 管理画面</strong>

  <jimble-sidebar-nav slot="sidebar">
    <jimble-nav-item href="#" current>
      <jimble-icon slot="icon" name="home"></jimble-icon>ダッシュボード
    </jimble-nav-item>
    <jimble-nav-item href="#">
      <jimble-icon slot="icon" name="shopping-cart"></jimble-icon>注文
    </jimble-nav-item>
    <jimble-nav-item href="#">
      <jimble-icon slot="icon" name="users"></jimble-icon>顧客
    </jimble-nav-item>
    <jimble-nav-group label="設定" open>
      <jimble-icon slot="icon" name="cog-6-tooth"></jimble-icon>
      <jimble-nav-item href="#">プロフィール</jimble-nav-item>
      <jimble-nav-item href="#">チーム</jimble-nav-item>
    </jimble-nav-group>
  </jimble-sidebar-nav>

  <jimble-page-header
    heading="ダッシュボード"
    description="ヘッダーとサイドバーの色、アイコンの大きさを、CSS 変数で変えています。"
  ></jimble-page-header>
</jimble-app-shell>
```

## 属性・スロット・イベント・状態

各要素の詳しい説明と例は、ドキュメントの部品のページか `npx @hidemikimura/jimble-ui component <名前>`。

- **`jimble-app-shell`** — 管理画面の枠組み: 上部のヘッダー、左のサイドバー、本文。
  - 属性: `sidebar-open`, `sidebar-collapsible`, `sidebar-collapsed`
  - スロット: `banner`, `header`, `sidebar`, (既定)
  - イベント: `jimble-open`, `jimble-close`, `jimble-sidebar-toggle`
- **`jimble-sidebar-nav`** — サイドバーのナビゲーション。
  - 属性: `label=値`, `compact`
  - スロット: (既定)
- **`jimble-nav-item`** — ナビゲーションの項目（リンク）。
  - 属性: `href=値`, `current`, `target=値`
  - スロット: (既定), `icon`
  - 状態: `:state(current)`
  - 説明: `sidebar-nav` のページ
- **`jimble-nav-group`** — 折りたためる項目のまとまり（disclosure パターン）。
  - 属性: `label=値`, `open`
  - スロット: (既定), `icon`
  - イベント: `jimble-open`, `jimble-close`
  - 状態: `:state(flat)`
  - 説明: `sidebar-nav` のページ
- **`jimble-page-header`** — ページの見出し領域。
  - 属性: `heading=値`, `description=値`, `level=数値`
  - スロット: `breadcrumb`, `title`, `description`, `actions`, (既定)
- **`jimble-breadcrumb`** — パンくずリスト。
  - 属性: `label=値`
  - スロット: (既定)
- **`jimble-breadcrumb-item`** — パンくずの 1 項目。
  - 属性: `href=値`, `current`
  - スロット: (既定)
  - 説明: `breadcrumb` のページ
- **`jimble-tabs`** — タブ。
  - 属性: `value=値`, `activation=auto|manual`, `orientation=horizontal|vertical`, `label=値`
  - スロット: (既定), `tab`
  - イベント: `jimble-tab-change`
- **`jimble-tab`** — タブ 1 つ。
  - 属性: `value=値`, `disabled`
  - スロット: (既定)
  - 状態: `:state(selected)`
  - 説明: `tabs` のページ
- **`jimble-tab-panel`** — タブのパネル。
  - 属性: `value=値`
  - スロット: (既定)
  - 説明: `tabs` のページ
- **`jimble-router`** — シングルページアプリのルーター（Navigation API を使う）。
  - 属性: `scroll-container=値`, `no-chunk-reload`, `busy`
  - スロット: (既定)
  - イベント: `jimble-route-loading`, `jimble-route-change`, `jimble-route-error`
- **`jimble-stack`**（試験的） — 子の要素を、同じ間隔で縦（または横）に並べる。
  - 属性: `direction=vertical|horizontal`, `gap=数値`, `align=値`, `justify=start|center|end|between`, `wrap`
  - スロット: (既定)
- **`jimble-grid`**（試験的） — 子の要素を、同じ間隔の格子に並べる。
  - 属性: `columns=数値`, `min-column-width=値`, `gap=数値`
  - スロット: (既定)

## Do / Don't

部品ごとの、こうする（Do）と、避ける（Don't）。ドキュメントの各部品のページの「Do / Don't」と同じ内容。

### App Shell（`jimble-app-shell`）

**Do**

- 管理画面の外枠（ヘッダー・サイドバー・本文）として、ページに 1 つだけ置く。
- サイドバーには `jimble-sidebar-nav` を、ヘッダーにはサービス名とユーザーの操作を置く。
- 項目が多いときは `sidebar-collapsible` で、アイコンだけの細い表示に切り替えられるようにする（項目には `slot="icon"` のアイコン）。

**Don't**

- 本文の中に `<main>` を自分で書く。app-shell が main ランドマークを持つ。
- ログイン画面など、ナビゲーションのないページに使う（テンプレートの `login` を参照）。
- ヘッダーの色を暗くするとき、文字・アイコン・hover・フォーカスの色を変え忘れる（文字 4.5:1、アイコン 3:1）。

### Sidebar Nav（`jimble-sidebar-nav`）

**Do**

- `jimble-app-shell` の `slot="sidebar"` に置き、画面の主な行き先を並べる。
- 今のページの項目に `current` を付ける（どれが今かは、アプリが決める）。
- 項目には `slot="icon"` のアイコンを付ける（細い表示でもわかる）。関連する項目は `jimble-nav-group` でまとめる。

**Don't**

- その場の操作（保存・削除）を項目にする。それはボタン。
- 階層を 3 段以上に深くする。
- 2 つ以上置くとき、`label` で名前を変えない。

### Page Header（`jimble-page-header`）

**Do**

- ページの先頭に置き、見出し（`heading`）・説明（`description`）・パンくず・操作をまとめる。
- そのページの主な操作（新規作成・編集）を `slot="actions"` に置く。
- 見出しの段階がページの構成と合わないときは `level` で変える。

**Don't**

- 1 ページに何個も置く。中の区切りは、カードの見出しなどで表す。
- 操作のボタンを 3 つ以上並べる。残りはメニュー（`jimble-dropdown-menu`）にまとめる。
- `heading` を空のままにする。

### Tabs（`jimble-tabs`）

**Do**

- 同じ対象の情報を、見る観点で分ける（注文の商品・履歴）。
- `jimble-tab` と `jimble-tab-panel` を、同じ `value` で対応させる。タブのまとまりに `label` を付ける。
- 切り替えを URL に残したいときは、`jimble-tab-change` を受けて URL を変える。

**Don't**

- 段階を踏む入力に使う。それは `jimble-stepper`。
- ページの移動（別の画面へのリンク）をタブにする。それは `jimble-sidebar-nav` などのナビゲーション。
- タブを 7 つ以上並べる。

### Breadcrumb（`jimble-breadcrumb`）

**Do**

- 階層のあるページで、上の階層へ戻る道筋を示す（`jimble-page-header` の `slot="breadcrumb"`）。
- 最後の項目（今のページ）には `href` を付けず、`current` を付ける。
- 1 ページに複数のナビゲーションがあるときは、`label` で名前を変える。

**Don't**

- 階層の浅いページ（ダッシュボードだけ）に置く。
- 画面の履歴（直前に見たページ）を並べる。パンくずは場所の階層。
- 今のページの項目をリンクにする。

### Router（`jimble-router`）

**Do**

- 1 つの HTML で画面を切り替える管理画面（SPA）に使う。`routes` プロパティで道筋を渡す。
- 道筋ごとに `title` を付ける（読み上げとブラウザの履歴に使われる）。
- 画面に要るデータは `load` で読み、読み込み中・失敗を `jimble-route-loading` / `jimble-route-error` で扱う。

**Don't**

- 1 つのドキュメントに、ルーターを 2 つ置く。
- リンクの代わりに、ボタンの `onclick` で移動させる（ふつうの `<a href>` がそのまま使える）。
- サーバーで描く複数のページ（ふつうの Web サイト）に使う。

### Stack（`jimble-stack`）

**Do**

- フォームの項目・ボタンの並び・カードの中身を、同じ間隔で縦・横に並べる。
- 間隔は `gap`（4px の何倍か）で決める。2 = ボタンの並び、4 = フォームの項目、6 = まとまりの間。
- 見出しと操作を両端に分けるときは `direction="horizontal"` と `justify="between"`。

**Don't**

- `style` の `margin` や `gap` を場所ごとに書いて、間隔をばらばらにする。
- 格子（列のそろった並び）に使う。それは `jimble-grid`。
- リストの意味を期待する（必要なら外側に `<ul>`）。

### Grid（`jimble-grid`）

**Do**

- カードの一覧・数字のカード・2 列のフォームを、同じ間隔の格子に並べる。
- 画面の幅で列の数を変えるときは `min-column-width`（狭い画面では 1 列になる）。
- 間隔は `gap`（4px の何倍か）で、ほかの場所とそろえる。

**Don't**

- 行と列に意味のあるデータ（一覧）に使う。それは `jimble-table`。
- `style` の `display: grid; gap: 12px` を場所ごとに書いて、間隔をばらばらにする。
- 並べるだけの `jimble-grid` に、リストや見出しの意味を期待する（必要なら外側に `<ul>` や `<section>`）。
