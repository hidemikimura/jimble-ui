<!-- 生成物: scripts/gen-skill.ts が scripts/skill-template.md・scripts/skill-references・custom-elements.json・site/examples から作る。直接編集しない。 -->

# 表示まわり（表・アバター・タグ・アイコン・スピナー・進み具合・仮の表示・空の状態・ステッパー・カンバン）

表・アイコン・スピナー・進み具合・仮の表示・空の状態・ステッパー・カンバンの使い方。

- **ステッパー**（`jimble-stepper` > `jimble-step`）: 段階を踏む入力（予約の登録など）の位置と進み具合。`value` に今の段階の `jimble-step` の `value` を渡す（前は済・今は現在・後は未。空なら先頭が現在）。補足（選んだ値の要約）は `slot="description"`。誤りのある段階は `error`。`orientation="vertical"`・`size="sm"`（幅が約 32rem より狭いと、横も縦になる）。`navigable` を付けると済の段階を押して選べて、`jimble-step-change`（`detail.value`）が出る。**部品は `value` を変えない**（アプリが `stepper.value = e.detail.value`）。`label` でナビゲーションの名前を付ける。色は `--jimble-stepper-complete-color` など。
- **アバター**（`jimble-avatar`、重ねるなら `jimble-avatar-group`）: `name`（頭文字と読み上げる名前）・`src`・`size`（sm / md / lg）・`shape`（circle / square。square は組織・プロジェクト）。**隣に名前の文字があるときは `decorative`**。画像が読めないと頭文字に戻る。群は `label`（例: 担当者）と `max`（既定 5）。超えた分は「+N」になり、隠れた人の名前が読み上げられる。押せるようにするなら、包む `button` / `a` に名前を付ける。
- **タグ**（`jimble-tag`、並べるなら `jimble-tag-group`）: 絞り込みの条件・付けたラベルなど、付けたり外したりする名札（状態なら `jimble-badge`）。`removable` で×（Delete・Backspace でも外せる）。外すと `jimble-remove`（`detail.value`、無ければラベル）。取り消されなければタグは自分を外し、フォーカスは隣のタグ→群に移る。サーバーが断ったら `preventDefault()`。**バブルしない**ので、まとめて受けるなら群に `addEventListener('jimble-remove', fn, { capture: true })`。群は `label`。`size`（sm / md）。
- **スピナー**（`jimble-spinner`）: 読み込み中の表示。既定で `role="status"` と「読み込み中」を伝える。隣に同じ意味の文字があるときは `decorative`。ボタンの読み込み中は `jimble-button` の `loading`（スピナーを自分で置かない）。
- **アイコン**（`jimble-icon`）: `<jimble-icon name="check">`。色は文字色に従う。`size`（`sm` `md` `lg` `xl`）。**意味を持つときだけ `label` を付ける**（`role="img"`）。隣に文字があるときは付けない。アイコンだけのボタンは、ボタンに `aria-label`。**`name` は次の一覧にあるものだけ**（推測しない）: `adjustments-horizontal`、`archive-box`、`arrow-down`、`arrow-down-tray`、`arrow-left`、`arrow-path`、`arrow-right`、`arrow-top-right-on-square`、`arrow-up`、`arrow-up-tray`、`banknotes`、`bars-3`、`bell`、`bolt`、`bookmark`、`building-office`、`calendar`、`calendar-days`、`chart-bar`、`chat-bubble-left`、`check`、`check-circle`、`chevron-down`、`chevron-left`、`chevron-right`、`chevron-up-down`、`clipboard`、`clipboard-document`、`clock`、`cloud`、`code-bracket`、`cog-6-tooth`、`command-line`、`computer-desktop`、`cpu-chip`、`credit-card`、`cube`、`currency-yen`、`device-phone-mobile`、`document`、`document-text`、`ellipsis-horizontal`、`ellipsis-vertical`、`envelope`、`exclamation-circle`、`exclamation-triangle`、`eye`、`eye-slash`、`face-smile`、`flag`、`folder`、`funnel`、`globe-alt`、`hand-thumb-down`、`hand-thumb-up`、`heart`、`home`、`identification`、`inbox`、`information-circle`、`key`、`language`、`link`、`list-bullet`、`lock-closed`、`lock-open`、`magnifying-glass`、`map-pin`、`minus`、`minus-circle`、`no-symbol`、`paper-clip`、`pencil`、`pencil-square`、`phone`、`photo`、`plus`、`plus-circle`、`power`、`printer`、`puzzle-piece`、`question-mark-circle`、`queue-list`、`rectangle-stack`、`server`、`share`、`shield-check`、`shopping-cart`、`spinner`、`squares-2x2`、`star`、`swatch`、`table-cells`、`tag`、`trash`、`truck`、`tv`、`user`、`user-circle`、`user-group`、`user-plus`、`users`、`wrench-screwdriver`、`x-circle`、`x-mark`。全部品を読み込む入口（CDN も）には全部入っている。個別 import は `@hidemikimura/jimble-ui/icon` + `@hidemikimura/jimble-ui/icons/<name>`。
- **進み具合**（`jimble-progress`）: `value`（0〜`max`、既定 100）の割合の棒。`value` を付けないと不確定（動き続ける）。名前は `label`（表示する）か `aria-label`。`show-value` で割合。`variant`（primary / success / warning / danger）。数秒で終わるなら `jimble-spinner`。
- **仮の表示**（`jimble-skeleton`）: 読み込み中に、あとから出る内容と同じ形で置く。`variant`（text / rect / circle）・`lines`・`--jimble-skeleton-width` / `-height`。**読み上げには出ない**ので、包む要素に `aria-busy="true"` を付け、`jimble-spinner` などで読み込み中を伝える。
- **空の状態**（`jimble-empty-state`）: `heading`（何がないか）・`description`（次にすること）・`slot="icon"`・`slot="actions"`（最初の 1 件を作るボタンなど）。見出しは `level`（既定 2）。表が空のときは `jimble-table` の `slot="empty"` に置く。
- **区切った見た目のラジオ**（`jimble-radio-group appearance="segmented"`）: 表示の切り替え（一覧・カード）など、2〜5 個の短い選択肢。操作・値はふつうのラジオと同じ。
- **カンバンボード**（`jimble-kanban` > `jimble-kanban-column`（`value` `heading`）> `jimble-kanban-card`（`value` `label` `locked`））: 列の間・列の中でカードを動かす。動かすと**カードの要素そのものが入れ替わる**（状態を別に持たない）。ドラッグ（タッチは長押し）・カードの移動ボタン・Alt+矢印キーで動かせる。動かす直前の `jimble-card-move`（`detail`: `value` `from` `to` `index`）を `preventDefault()` するとキャンセル（サーバーが断ったとき）。並びは `board`（`{ 列: [カード, …] }`）で取る。`readonly` で閲覧専用。カードの中身は自由な HTML。

### 並べ替えできる表

```html
<jimble-table id="tbl-basic" label="注文一覧">
  <jimble-table-header>
    <jimble-table-row>
      <jimble-table-head-cell sortable>注文番号</jimble-table-head-cell>
      <jimble-table-head-cell>顧客</jimble-table-head-cell>
      <jimble-table-head-cell>状態</jimble-table-head-cell>
      <jimble-table-head-cell sortable align="end">金額</jimble-table-head-cell>
    </jimble-table-row>
  </jimble-table-header>
  <jimble-table-body>
    <jimble-table-row>
      <jimble-table-cell header>#1024</jimble-table-cell>
      <jimble-table-cell>山田 太郎</jimble-table-cell>
      <jimble-table-cell><jimble-badge variant="success">発送済み</jimble-badge></jimble-table-cell>
      <jimble-table-cell align="end">¥12,800</jimble-table-cell>
    </jimble-table-row>
    <jimble-table-row>
      <jimble-table-cell header>#1023</jimble-table-cell>
      <jimble-table-cell>佐藤 花子</jimble-table-cell>
      <jimble-table-cell><jimble-badge variant="warning">保留</jimble-badge></jimble-table-cell>
      <jimble-table-cell align="end">¥3,400</jimble-table-cell>
    </jimble-table-row>
    <jimble-table-row>
      <jimble-table-cell header>#1022</jimble-table-cell>
      <jimble-table-cell>鈴木 一郎</jimble-table-cell>
      <jimble-table-cell
        ><jimble-badge variant="danger">キャンセル</jimble-badge></jimble-table-cell
      >
      <jimble-table-cell align="end">¥58,000</jimble-table-cell>
    </jimble-table-row>
  </jimble-table-body>
</jimble-table>
<script>
  // 並べ替え自体はアプリの仕事。jimble-sort を受けて行を並べ替える
  document.getElementById('tbl-basic').addEventListener('jimble-sort', (e) => {
    const head = e.target.closest('jimble-table-head-cell')
    const index = [...head.parentElement.children].indexOf(head)
    const body = head.closest('jimble-table').querySelector('jimble-table-body')
    const value = (row) =>
      row.children[index].textContent.replace(/[^\d]/g, '') || row.children[index].textContent
    const sign = e.detail.direction === 'ascending' ? 1 : -1
    ;[...body.children]
      .sort((a, b) => sign * value(a).localeCompare(value(b), 'ja', { numeric: true }))
      .forEach((row) => body.append(row))
  })
</script>
```

### 行を選べる表（一括操作）

```html
<div class="stack">
  <div class="row">
    <span id="selection-count" aria-live="polite">0 件を選択中</span>
    <jimble-button id="selection-delete" size="sm" variant="danger" disabled
      >選んだ行を削除</jimble-button
    >
  </div>
  <jimble-table id="selectable-table" label="ユーザー" selectable>
    <jimble-table-header>
      <jimble-table-row>
        <jimble-table-head-cell>氏名</jimble-table-head-cell>
        <jimble-table-head-cell>権限</jimble-table-head-cell>
        <jimble-table-head-cell>最終ログイン</jimble-table-head-cell>
      </jimble-table-row>
    </jimble-table-header>
    <jimble-table-body>
      <jimble-table-row value="u1">
        <jimble-table-cell header>山田 太郎</jimble-table-cell>
        <jimble-table-cell>管理者</jimble-table-cell>
        <jimble-table-cell>2026/10/30</jimble-table-cell>
      </jimble-table-row>
      <jimble-table-row value="u2">
        <jimble-table-cell header>佐藤 花子</jimble-table-cell>
        <jimble-table-cell>編集者</jimble-table-cell>
        <jimble-table-cell>2026/10/28</jimble-table-cell>
      </jimble-table-row>
      <jimble-table-row value="u3">
        <jimble-table-cell header>鈴木 一郎</jimble-table-cell>
        <jimble-table-cell>閲覧者</jimble-table-cell>
        <jimble-table-cell>2026/09/12</jimble-table-cell>
      </jimble-table-row>
      <jimble-table-row value="u4">
        <jimble-table-cell header>高橋 美咲</jimble-table-cell>
        <jimble-table-cell>編集者</jimble-table-cell>
        <jimble-table-cell>2026/10/01</jimble-table-cell>
      </jimble-table-row>
    </jimble-table-body>
  </jimble-table>
</div>
<script>
  {
    const table = document.getElementById('selectable-table')
    const count = document.getElementById('selection-count')
    const remove = document.getElementById('selection-delete')
    table.addEventListener('jimble-selection-change', (e) => {
      count.textContent = `${e.detail.values.length} 件を選択中`
      remove.disabled = e.detail.values.length === 0
    })
    remove.addEventListener('click', () => {
      for (const row of table.selectedRows) row.remove()
      count.textContent = '0 件を選択中'
      remove.disabled = true
      JimbleUI.toast('選んだ行を削除しました')
    })
  }
</script>
```

## 属性・スロット・イベント・状態

各要素の詳しい説明と例は、ドキュメントの部品のページか `npx @hidemikimura/jimble-ui component <名前>`。

- **`jimble-card`** — 関連する情報をまとめる面。
  - 属性: `sticky-footer`, `sticky-header`
  - スロット: (既定), `header`, `footer`
  - 状態: `:state(stuck-header)`, `:state(stuck-footer)`
- **`jimble-badge`** — 状態やカテゴリを示す小さなラベル。
  - 属性: `variant=neutral|primary|success|warning|danger|info`, `size=sm|md`, `dot`
  - スロット: (既定), `prefix`
- **`jimble-avatar`**（試験的） — 人（担当者・作成者・ユーザー）を、画像か頭文字の小さな丸で示す。
  - 属性: `name=値`, `src=値`, `size=sm|md|lg`, `shape=circle|square`, `decorative`
- **`jimble-avatar-group`**（試験的） — アバターを重ねて並べる。
  - 属性: `max=数値`, `label=値`
  - スロット: (既定)
  - 説明: `avatar` のページ
- **`jimble-tag`**（試験的） — もの・条件に付ける、外せる名札（絞り込みの条件・付けたラベル・選んだ宛先）。
  - 属性: `value=値`, `removable`, `size=sm|md`
  - スロット: (既定)
  - イベント: `jimble-remove`
- **`jimble-tag-group`**（試験的） — タグを折り返して並べる。
  - 属性: `label=値`
  - スロット: (既定)
  - 説明: `tag` のページ
- **`jimble-alert`** — ページ内の通知。
  - 属性: `variant=info|success|warning|danger`, `dismissible`
  - スロット: (既定), `title`, `icon`, `actions`
  - イベント: `jimble-dismiss`
- **`jimble-banner`**（試験的） — 画面のいちばん上に、幅いっぱいで出す知らせ（保守の予定・契約の期限切れ・障害など、アプリ全体に関わること）。
  - 属性: `variant=info|warning|danger`, `dismissible`
  - スロット: (既定), `icon`, `actions`
  - イベント: `jimble-dismiss`
- **`jimble-spinner`** — 読み込み中を示すスピナー。
  - 属性: `size=sm|md|lg`, `variant=current|primary`, `label=値`, `decorative`
- **`jimble-progress`**（試験的） — 処理の進み具合を、横の棒で示す（ファイルの取り込み・一括の処理・設定の完了の度合い）。
  - 属性: `value=値`, `max=数値`, `label=値`, `variant=primary|success|warning|danger`, `size=sm|md`, `show-value`
  - 状態: `:state(indeterminate)`
- **`jimble-skeleton`**（試験的） — 読み込み中に、あとから出る内容と同じ形の、仮の面を出す（表の行・カード・文章）。
  - 属性: `variant=text|rect|circle`, `lines=数値`
- **`jimble-empty-state`**（試験的） — 表示するものがないことを伝え、次の一歩を示す（空の一覧・検索の結果なし・まだ作っていない）。
  - 属性: `heading=値`, `description=値`, `level=数値`
  - スロット: `icon`, `title`, `description`, `actions`, (既定)
- **`jimble-stepper`** — 段階を踏む入力（予約の登録など）の、今の位置と進み具合を見せる。
  - 属性: `value=値`, `orientation=horizontal|vertical`, `size=sm|md`, `navigable`, `label=値`
  - スロット: (既定)
  - イベント: `jimble-step-change`
- **`jimble-step`** — ステッパーの 1 段階。
  - 属性: `value=値`, `error`, `disabled`
  - スロット: (既定), `description`
  - 状態: `:state(vertical)`
- **`jimble-icon`** — アイコン。
  - 属性: `name=値`, `size=sm|md|lg|xl`, `label=値`
- **`jimble-table`** — データテーブル。
  - 属性: `label=値`, `sticky-header`, `striped`, `no-empty`, `loading`, `selectable`, `row-height=数値`, `row-key=値`
  - スロット: (既定), `empty`
  - イベント: `jimble-sort`, `jimble-selection-change`
  - 状態: `:state(virtual)`, `:state(empty)`
- **`jimble-table-header`** — 表の見出し行のまとまり（rowgroup）。
  - スロット: (既定)
  - 説明: `table` のページ
- **`jimble-table-body`** — 表の本体の行のまとまり（rowgroup）。
  - スロット: (既定)
  - 説明: `table` のページ
- **`jimble-table-row`** — 表の行（row）。
  - 属性: `selected`, `value=値`
  - スロット: (既定)
  - 説明: `table` のページ
- **`jimble-table-head-cell`** — 表の見出しセル（columnheader）。
  - 属性: `align=start|center|end`, `sortable`, `sort=ascending|descending|none`, `colspan=数値`, `key=値`
  - スロット: (既定)
  - イベント: `jimble-sort`
  - 説明: `table` のページ
- **`jimble-table-cell`** — 表のセル（cell）。
  - 属性: `align=start|center|end`, `header`, `colspan=数値`
  - スロット: (既定)
  - 説明: `table` のページ
- **`jimble-description-list`** — 項目名と値の一覧（詳細画面など）。
  - 属性: `layout=horizontal|vertical`
  - スロット: (既定)
- **`jimble-description-item`** — 一覧の 1 項目。
  - 属性: `label=値`
  - スロット: (既定), `label`
  - 説明: `description-list` のページ
- **`jimble-pagination`** — ページネーション。
  - 属性: `page=数値`, `total-pages=値`, `total=値`, `page-size=数値`, `sibling-count=数値`, `href-template=値`, `size=sm|md|lg`, `label=値`
  - イベント: `jimble-page-change`
- **`jimble-kanban`** — カンバンボード。
  - 属性: `label=値`, `readonly`
  - スロット: (既定)
  - イベント: `jimble-card-move`
- **`jimble-kanban-column`** — カンバンの列。
  - 属性: `value=値`, `heading=値`
  - スロット: (既定), `actions`, `empty`
  - 状態: `:state(over)`
  - 説明: `kanban` のページ
- **`jimble-kanban-card`** — カンバンのカード。
  - 属性: `value=値`, `label=値`, `locked`
  - スロット: (既定)
  - 状態: `:state(moving)`, `:state(dragging)`, `:state(locked)`
  - 説明: `kanban` のページ

## Do / Don't

部品ごとの、こうする（Do）と、避ける（Don't）。ドキュメントの各部品のページの「Do / Don't」と同じ内容。

### Badge（`jimble-badge`）

**Do**

- 状態（新規・発送済み）やカテゴリを、短い言葉で示す。
- 意味に合う `variant` を選ぶ（success = 完了、warning = 注意、danger = 失敗、info = 情報）。
- 表の中では `size="sm"` を使い、行の高さをそろえる。

**Don't**

- 文字のないバッジを置き、色だけで意味を伝える。
- 押せるもの（ボタン・リンク）の代わりに使う。バッジは操作できない。
- `--jimble-badge-bg` などで色を変えたとき、文字とのコントラスト（4.5:1）を確かめない。

### Avatar（`jimble-avatar`）

**Do**

- `name` に、その人の名前を書く（頭文字と、読み上げる名前になる）。
- 名前の文字を隣に並べるときは、アバターに `decorative` を付ける（同じ名前を 2 回読ませない）。
- 担当者など、何人かを並べるときは `jimble-avatar-group` に入れ、`label` で何の人たちかを書く。
- 組織やプロジェクトは `shape="square"` にして、人と区別する。

**Don't**

- アバターだけを、押せるボタンやリンクにする（包む `button` / `a` に、名前を含む文字か `aria-label` を付ける）。
- 色で人やグループを区別させる（名前か文字で区別する）。
- 状態（在席・権限など）を、アバターの見た目だけで伝える。

### Tag（`jimble-tag`）

**Do**

- 絞り込みの条件・付けたラベル・選んだ宛先など、利用者が付けたり外したりするものに使う。
- 何人か・いくつかを並べるときは `jimble-tag-group` に入れ、`label` で何の並びかを書く（最後のタグを外したときのフォーカスの行き先にもなる）。
- サーバーが外すのを断ったときは、`jimble-remove` を `preventDefault()` して残し、理由を伝える。
- ラベルは短くする（長いと省略される）。条件なら「地域: 東京」のように、何の条件か分かるように書く。

**Don't**

- 状態（公開中・期限切れ）を示すのに使う。それは `jimble-badge`。
- タグを押して別のページへ移動させる（タグはボタンでもリンクでもない。移動はリンクを置く）。
- 外したことを、色の変化だけで伝える（外したタグは消え、必要なら文字で知らせる）。

### Card（`jimble-card`）

**Do**

- 関連する情報（1 件の詳細、フォームの 1 まとまり）を 1 つの面にまとめる。
- 見出しは `slot="header"`、操作は `slot="footer"` に置く。
- 長いフォームでは `sticky-footer` で、保存のボタンを画面の下に見せ続ける。

**Don't**

- カードの中に、さらにカードを入れ子にする。区切りは見出しや余白で表す。
- カード全体をリンクやボタンにする（中のリンクと操作が押しにくくなる）。
- 余白をそろえるためだけに使う。並べ方は `jimble-stack` / `jimble-grid`。

### Alert（`jimble-alert`）

**Do**

- ページの中で、状況を伝え続ける必要があること（入力の誤りの要約、期限が近い、権限がない）に使う。
- `variant`（info / success / warning / danger）を、内容の重さに合わせて選ぶ。
- 見出しは `slot="title"`、関連する操作は `slot="actions"` に置く。
- 読んだら不要になるものだけ `dismissible` にする。

**Don't**

- 一時的な結果（保存しました）に使う。それは通知（`JimbleUI.toast()`）。
- 色だけで重さを伝える。本文に、何が起きたか・どうすればよいかを書く。
- 1 画面に何個も並べる。まとめて 1 つにする。

### Banner（`jimble-banner`）

**Do**

- 保守の予定・契約の期限・障害など、アプリ全体に関わることだけに使う。
- `jimble-app-shell` の中では `slot="banner"` に置く（ヘッダーの上に、幅いっぱいで出る）。
- 1 文で、何が起きているかと、次にすることを書く。詳しい説明はリンクの先に置く。
- 状況が終わったら（保守が済んだら）、バナーを外す。

**Don't**

- ページの一部への知らせや、入力の誤りに使う。それは `jimble-alert`。
- 操作の結果（保存しました）に使う。それは通知（`JimbleUI.toast()`）。
- バナーを何本も重ねる（1 つにまとめるか、いちばん重いものだけを出す）。
- 閉じたら二度と出ないようにしたい知らせを、`dismissible` だけで済ませる（閉じたことを覚えるのはアプリの役目）。

### Pagination（`jimble-pagination`）

**Do**

- 一覧の下に置き、ページを移動させる。全件数は `total` と `page-size` で渡す。
- サーバーで描くページでは `href-template`（`?page={page}`）でリンクにする。
- JavaScript で描き直すときは `jimble-page-change` を受け、`page` を変える。

**Don't**

- 数件しかない一覧に置く（1 ページで足りるなら出さない）。
- 1 ページに複数置くとき、`label` で名前を変えない。
- ページを変えたあと、一覧の先頭へフォーカスやスクロールを戻さない。

### Table（`jimble-table`）

**Do**

- 行と列に意味のあるデータ（注文の一覧など）に使い、表に `label` を付ける。
- 数値の列は `align="end"`。並べ替えは見出しに `sortable` を付け、`jimble-sort` を受けて、アプリが並べ替える。
- 行を選ばせるときは `selectable`（行に `value`）。数千行を超えるときは `columns` / `rows` プロパティで渡す。

**Don't**

- `<table>` を書いて、見た目を jimble-table に似せる。
- チェックボックスの列を自分で作る（`selectable` を使う）。
- セルの `width` で列の幅を決めようとする（`--jimble-table-columns`）。

### Description List（`jimble-description-list`）

**Do**

- 詳細画面で、項目名と値の組を並べる（氏名・メールアドレス・状態）。
- 項目名は `label` 属性、値は中身に書く。値にはリンクやバッジを置ける。
- 関連する組ごとに、カードなどでまとめる。

**Don't**

- 行と列の両方に意味があるデータ（一覧）に使う。それは `jimble-table`。
- 入力欄を並べてフォームにする。それは `jimble-field`。
- 値が空の項目を、何も書かずに置く。「未設定」などと書く。

### Spinner（`jimble-spinner`）

**Do**

- 読み込みに時間がかかる場所に置く（`role="status"` で「読み込み中」を伝える）。
- すぐ隣に「読み込み中…」の文字があるときは `decorative` にする。
- 形が決まっている内容なら、読み込み後と同じ大きさの場所を空けておく。

**Don't**

- ボタンの処理中に使う。それは `jimble-button` の `loading`。
- 1 画面に何個も同時に回す。
- 終わったあとも置いたままにする。

### Icon（`jimble-icon`）

**Do**

- ボタンやナビゲーションの項目に、文字と一緒に添える。
- 意味を持つアイコン（文字のない状態の印）だけ `label` を付ける。
- `name` は、ドキュメントのアイコンの一覧にあるものだけを使う。

**Don't**

- 文字の隣のアイコンに `label` を付ける（読み上げが二重になる）。
- アイコンだけのボタンで、名前（`aria-label`）をボタンに付け忘れる。
- 一覧にない名前を推測で書く（何も表示されない）。

### Kanban（`jimble-kanban`）

**Do**

- 状態の列（未着手・進行中・完了）の間でカードを動かす作業の管理に使う。
- カードを動かす直前の `jimble-card-move` を受けて、サーバーが断ったら `preventDefault()` で取り消す。
- 並びは `board` で読む。動かせないカードは `locked`。

**Don't**

- 順番のない一覧の表示に使う。それは `jimble-table` か `jimble-grid`。
- マウスのドラッグだけで動かせると考える（キーボードとボタンでも動く。説明を消さない）。
- カードの状態を、部品の外に二重に持つ（動かすと、要素そのものが入れ替わる）。

### Stepper（`jimble-stepper`）

**Do**

- 段階を踏む入力（登録・予約）で、今どこにいて、あと何段階かを示す。
- 今の段階は `value` で渡し、変えるのはアプリ（`navigable` なら `jimble-step-change` を受けて変える）。
- 誤りのある段階には `error` を付ける。

**Don't**

- ページ内のタブの代わりに使う。それは `jimble-tabs`。
- 部品が `value` を自動で進めると考える。
- 段階を 7 つ以上に増やす。まとめるか、ページを分ける。

### Progress（`jimble-progress`）

**Do**

- 取り込み・一括の処理など、数秒以上かかり、進み具合が分かる処理に使う。
- `label` か `aria-label` で、何の進み具合かを伝える。
- 終わりが分からないときは `value` を付けない（不確定）。分かるようになったら `value` を渡す。
- 失敗したら `variant="danger"` にし、理由を `jimble-alert` などで画面に出す。

**Don't**

- 数秒で終わる処理に使う。それは `jimble-spinner`（ボタンなら `loading`）。
- 進み具合と関係のない値（使用量・評価）を、棒で見せるために使う。
- 色だけで成功・失敗を伝える。

### Skeleton（`jimble-skeleton`）

**Do**

- 一覧・カード・文章など、形の決まった内容の読み込み中に、同じ形で置く。
- 包む要素に `aria-busy="true"` を付け、読み込み中であることは `jimble-spinner` や文字で伝える。
- あとから出る内容と、大きさ（行の数・高さ）をそろえる。

**Don't**

- 読み込み中であることを、仮の表示だけで伝えようとする（読み上げには出ない）。
- 長く終わらない処理や、失敗したあとも出し続ける。
- 形の分からない内容に、適当な形で置く。それは `jimble-spinner`。

### Empty State（`jimble-empty-state`）

**Do**

- 空の一覧・検索の結果なしで、何がないか（`heading`）と、次にすること（`description`）を書く。
- 最初の 1 件を作る、条件を外すなど、次の一歩を `slot="actions"` に置く。
- 見出しのレベル（`level`）を、置いた場所の見出しの構造に合わせる。
- 表が空のときは、`jimble-table` の `slot="empty"` に置く（見出しの行は残る）。

**Don't**

- 「データがありません」とだけ書き、理由や次にすることを書かない。
- 読み込み中や、エラーのときに使う。それは `jimble-skeleton` / `jimble-spinner`、`jimble-alert`。
- 表が空のとき、空の行を自分で作って「0 件」と書く（表の `empty` スロットを使う）。
