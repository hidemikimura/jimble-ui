<!-- 生成物: scripts/gen-skill.ts が scripts/skill-template.md・scripts/skill-references・custom-elements.json・site/examples から作る。直接編集しない。 -->

# 入力（ボタン・フィールド・入力欄・選択・木・日付・色・ファイル・コードエディタ）

セレクト・コンボボックス・左右分割の選択・木・日付・色・ファイル添付・コードエディタの使い方。

- **セレクト**: 選択肢は `jimble-option`（`value`）。未選択はプレースホルダー（ネイティブと違い、最初の選択肢が自動で選ばれない）。
- **コンボボックス**（`jimble-combobox`）: 選択肢が多く、探して選ぶときに使う。選択肢は `jimble-select` と同じ `jimble-option`（読みは `keywords="とうきょう tokyo"`）。既定では**自由入力は値にならない**。文字入力では `input` / `change` は出ず、`jimble-search`（`detail.query`）が出る。
  - `load`（JS プロパティ、`(query, signal) => 項目[] | Promise`）: 入力から候補を取得する（サーバーへの問い合わせも同じ。`fetch` に `signal` を渡す）。項目は `{ value, label }`。返した項目がそのまま表示される。`load-delay`・`load-min-length`。初期値の表示は `items` プロパティで補う。
  - `multiple`: 複数選択（チップ表示、同じ `name` で複数送信、初期値は `value="a,b"`、現在値は `values` 配列）。
  - `max-items`: 選べる数の上限。`reorderable`: チップの並べ替え（Alt+左右の矢印、ドラッグ。`jimble-reorder`）。`jimble-option` の `group="関東"`: 見出し付きでまとまる。
  - `creatable`: 一覧にない文字を追加できる（`jimble-create`。`create` プロパティで作り方を決める）。
- **ファイル添付**（`jimble-file-input`）: ドロップエリア + 「ファイルを選択」ボタン + 一覧。`multiple`・`accept=".pdf,image/*"`・`max-size`（バイト）・`max-files`。合わないファイルは追加されず理由が出る（`jimble-reject`）。ファイルはそのままフォームに送られる。`multiple` ならフォルダーのドロップで中のファイルを追加し、ファイル名は相対パス（`docs/a.pdf`）になる（`upload` には `path` で渡る）。**`upload` プロパティ**（`(file, { onProgress, signal }) => Promise<id>`）を渡すと自動でサーバーへ送り（進捗・中止・再試行つき）、フォームには返した ID が送られる（アップロード中・失敗があると検証が通らない）。サーバー側の検証は必須。
- **左右分割の選択**（`jimble-dual-listbox`）: 左に未選択、右に選択済みを並べて「追加」「削除」で移す。項目は `jimble-option`、初期値は `value="a,b"`（カンマ区切り）、現在値は `values` 配列、同じ `name` で複数送信。`available-label` / `selected-label`・`move-all`・`max-items`。`reorderable` で右の一覧を並べ替え（ドラッグ・Alt+↑↓・「上へ」「下へ」。`jimble-reorder`）。`jimble-option` の `group` で見出し付きにまとめる（`search-group` でグループ名でも絞り込み）。項目が少なければ `jimble-select` や `jimble-combobox multiple`。
- **木**（`jimble-tree` > `jimble-tree-item`）: カテゴリ・部署・フォルダなど、データの階層を開閉して見て選ぶ（ページの移動には使わない）。項目は `label`（名前）と `value` で、子の項目はそのまま入れ子に書く（`expanded` で開いておく）。`selection`: `none`（既定。開閉だけ）・`single`・`multiple`（チェックボックス。親を付けると子孫がすべて付き、一部だけなら親は「一部」）。現在値は `values`（`single` は `value` も）、初期値は `value` 属性（`multiple` はカンマ区切り）。`checked-values="leaves"` で子の無い項目だけを値にする。`name` でフォームに送る（同じ名前で複数）。名前は `jimble-field` の `label` か `aria-label`。変わると `jimble-selection-change`（`detail.values`）。子を後から読み込む項目は `lazy`（開くと木から `jimble-expand`、`detail.item` に子を足し、無ければ `lazy` を外す）。アイコンは `slot="icon"`、件数などは `slot="end"`。
- **日付入力**（`jimble-date-input`）: 日付・日時・期間の選択（`<input type="date">` の代わり。`jimble-input` に `type="date"` はない）。値は文字列で、`Date` を渡さない。既定 `YYYY-MM-DD`、`time` で `YYYY-MM-DDTHH:mm`、`range` で `開始/終了`（`2026-09-01/2026-09-10`。`start` / `end` プロパティ）、`range time` で両方。`min` / `max`、`first-day-of-week`、`months="2"`、`minute-step`。期間は 2 回クリック（開始→終了）。カレンダーの見出しで月・年を直接選べる。`picker-only` で手入力不可（カレンダーだけで選ばせる。このときだけ入力欄のクリックで開く）。時刻ありはカレンダーが開いたままで「完了」で閉じる。秒・タイムゾーン・12 時間表記は未対応。
- **コードエディタ**（`jimble-code-editor`）: メールの文面・HTML・JSON のテンプレートの編集（CodeMirror 6）。**全部入りに含まれない**ので、別に読み込む（`import '@hidemikimura/jimble-ui/code-editor'`、CDN は `jimble-ui.js` に加えて `dist/cdn/code-editor.js`）。`language="text|html|json"`・`rows`・`line-numbers`・`placeholder`・`readonly`。変数は **`variables` プロパティ**（`[{ name, label, description }]`）で渡し、文書の `{{name}}` をラベルのチップで見せる。`{{` の入力か Ctrl+Space で候補が出る。ボタン・メニューから入れるときは `insertVariable(name)`（メニューの `jimble-select` から呼んでよい）。区切りは `variable-prefix` / `variable-suffix`。値は `{{name}}` を含む文字列のまま送信される。`input` は利用者の編集と `insertVariable()` で出る。Tab はインデントに使わない（次の項目へ移る）。
- **色選択**（`jimble-color-input`）: 値は小文字の `#rrggbb`。候補の色は `presets`。透明度も選ぶなら `alpha`（透けた色は `#rrggbbaa`、不透明は `#rrggbb`。候補にも `#rrggbbaa` を書ける）。

### セレクト

```html
<div class="stack">
  <jimble-field label="プラン" hint="あとから変更できます">
    <jimble-select name="plan" placeholder="プランを選択">
      <jimble-option value="free">無料</jimble-option>
      <jimble-option value="pro">Pro</jimble-option>
      <jimble-option value="biz" disabled>Business（準備中）</jimble-option>
      <jimble-option value="ent">Enterprise</jimble-option>
    </jimble-select>
  </jimble-field>
  <jimble-field label="都道府県" required>
    <jimble-select name="pref" value="tokyo">
      <jimble-option value="hokkaido">北海道</jimble-option>
      <jimble-option value="tokyo">東京都</jimble-option>
      <jimble-option value="osaka">大阪府</jimble-option>
      <jimble-option value="fukuoka">福岡県</jimble-option>
    </jimble-select>
  </jimble-field>
</div>
```

### コンボボックス（複数選択）

```html
<form
  class="stack"
  onsubmit="
    event.preventDefault()
    this.querySelector('output').textContent = JSON.stringify(new FormData(this).getAll('pref'))
  "
>
  <jimble-field
    label="対応エリア"
    hint="選ぶと × 付きで並びます。空の入力で Backspace を押すと最後の項目を外せます"
    required
  >
    <jimble-combobox name="pref" multiple value="tokyo,osaka" placeholder="都道府県を選択">
      <jimble-option value="hokkaido" keywords="ほっかいどう">北海道</jimble-option>
      <jimble-option value="tokyo" keywords="とうきょう tokyo">東京都</jimble-option>
      <jimble-option value="kyoto" keywords="きょうと kyoto">京都府</jimble-option>
      <jimble-option value="osaka" keywords="おおさか osaka">大阪府</jimble-option>
      <jimble-option value="fukuoka" keywords="ふくおか fukuoka">福岡県</jimble-option>
    </jimble-combobox>
  </jimble-field>
  <div class="row">
    <jimble-button type="submit" variant="primary">送信</jimble-button>
    <jimble-button type="reset">リセット</jimble-button>
  </div>
  <output aria-live="polite"></output>
</form>
```

### 木（チェックボックスで複数を選び、フォームで送る）

```html
<form
  onsubmit="
    event.preventDefault()
    this.querySelector('output').textContent = JSON.stringify(new FormData(this).getAll('category'))
  "
>
  <jimble-stack gap="3">
    <jimble-field
      label="表示するカテゴリ"
      hint="親を付けると、中のカテゴリがすべて付きます"
      required
    >
      <jimble-tree name="category" selection="multiple" checked-values="leaves" value="veg">
        <jimble-tree-item label="食品" value="food" expanded>
          <jimble-tree-item label="野菜" value="veg"></jimble-tree-item>
          <jimble-tree-item label="果物" value="fruit">
            <jimble-tree-item label="りんご" value="apple"></jimble-tree-item>
            <jimble-tree-item label="みかん" value="orange"></jimble-tree-item>
          </jimble-tree-item>
        </jimble-tree-item>
        <jimble-tree-item label="家電" value="appliance"></jimble-tree-item>
      </jimble-tree>
    </jimble-field>
    <jimble-stack direction="horizontal" gap="2">
      <jimble-button type="submit" variant="primary">送信</jimble-button>
      <jimble-button type="reset">リセット</jimble-button>
    </jimble-stack>
    <output aria-live="polite"></output>
  </jimble-stack>
</form>
```

### 日付入力（期間）

```html
<jimble-field label="期間" hint="1 回目のクリックで開始日、2 回目で終了日を選びます">
  <jimble-date-input name="period" range months="2" first-day-of-week="1"></jimble-date-input>
</jimble-field>
```

### ファイル添付（形式とサイズの制限）

```html
<jimble-field label="添付ファイル" hint="契約書や見積書を添付してください">
  <jimble-file-input
    name="attachments"
    multiple
    accept=".pdf,image/*"
    max-size="5242880"
    max-files="3"
  ></jimble-file-input>
</jimble-field>
```

### コードエディタ（変数の挿入と補完）

```html
<div class="stack">
  <jimble-field label="通知メールの本文" hint="{{ を入力するか Ctrl+Space で、変数を補完できます">
    <jimble-code-editor
      id="mail-body"
      name="body"
      rows="5"
      value="{{customer_name}} 様&#10;&#10;ご注文（{{order_id}}）を承りました。&#10;お届け予定日: {{delivery_date}}"
    ></jimble-code-editor>
  </jimble-field>
  <jimble-dropdown-menu id="mail-insert">
    <jimble-button slot="trigger" size="sm">変数を挿入</jimble-button>
    <jimble-menu-item value="customer_name">顧客名</jimble-menu-item>
    <jimble-menu-item value="order_id">注文番号</jimble-menu-item>
    <jimble-menu-item value="delivery_date">お届け予定日</jimble-menu-item>
    <jimble-menu-item value="shop_url">ショップの URL</jimble-menu-item>
  </jimble-dropdown-menu>
</div>
<script>
  {
    const editor = document.getElementById('mail-body')
    // 変数はプロパティで渡す(name は文書に書く名前、label はチップと候補に出す名前)
    editor.variables = [
      { name: 'customer_name', label: '顧客名' },
      { name: 'order_id', label: '注文番号', description: '#10001 の形式' },
      { name: 'delivery_date', label: 'お届け予定日' },
      { name: 'shop_url', label: 'ショップの URL' },
    ]
    // メニューで選んだ変数を、カーソルの位置に挿入する
    document.getElementById('mail-insert').addEventListener('jimble-select', (e) => {
      editor.insertVariable(e.detail.value)
    })
  }
</script>
```

## 属性・スロット・イベント・状態

各要素の詳しい説明と例は、ドキュメントの部品のページか `npx @hidemikimura/jimble-ui component <名前>`。

- **`jimble-button`** — ボタン。
  - 属性: `variant=primary|secondary|danger|ghost`, `size=sm|md|lg`, `type=button|submit|reset`, `disabled`, `loading`, `href=値`, `target=値`, `rel=値`, `download=値`, `icon-only`, `block`, `aria-label=値`, `aria-description=値`
  - スロット: (既定), `prefix`, `suffix`
  - 状態: `:state(loading)`, `:state(disabled)`, `:state(icon-only)`
- **`jimble-field`** — ラベル・ヒント・エラーを付けるための入れ物。
  - 属性: `label=値`, `hint=値`, `error=値`, `required`
  - スロット: (既定), `label`, `hint`, `error`
- **`jimble-input`** — 1 行のテキスト入力。
  - 属性: `type=text|email|password|search|tel|url|number`, `min=値`, `max=値`, `step=値`, `pattern=値`, `value=値`, `placeholder=値`, `readonly`, `minlength=値`, `maxlength=値`, `autocomplete=値`, `inputmode=値`, `enterkeyhint=値`, `name=値`, `disabled`, `required`, `size=sm|md|lg`, `aria-label=値`
  - スロット: `prefix`, `suffix`
  - イベント: `input`, `change`
  - 状態: `:state(readonly)`
- **`jimble-textarea`** — 複数行のテキスト入力。
  - 属性: `rows=数値`, `autosize`, `value=値`, `placeholder=値`, `readonly`, `minlength=値`, `maxlength=値`, `autocomplete=値`, `inputmode=値`, `enterkeyhint=値`, `name=値`, `disabled`, `required`, `size=sm|md|lg`, `aria-label=値`
  - イベント: `input`, `change`
  - 状態: `:state(readonly)`
- **`jimble-code-editor`** — コード・テンプレートの編集欄(CodeMirror 6)。
  - 属性: `value=値`, `placeholder=値`, `readonly`, `language=text|html|json`, `rows=数値`, `line-numbers`, `variable-prefix=値`, `variable-suffix=値`, `name=値`, `disabled`, `required`, `size=sm|md|lg`, `aria-label=値`
  - イベント: `input`, `change`
  - 状態: `:state(readonly)`
- **`jimble-select`** — セレクト(WAI-ARIA の collapsible dropdown listbox パターン)。
  - 属性: `value=値`, `placeholder=値`, `open`, `name=値`, `disabled`, `required`, `size=sm|md|lg`, `aria-label=値`
  - スロット: (既定)
  - イベント: `input`, `change`, `input`, `change`
- **`jimble-option`** — セレクトの選択肢。
  - 属性: `value=値`, `disabled`, `keywords=値`, `group=値`
  - スロット: (既定)
  - 状態: `:state(selected)`
  - 説明: `select` のページ
- **`jimble-combobox`** — 絞り込みできるセレクト(WAI-ARIA の combobox・list autocomplete パターン)。
  - 属性: `value=値`, `placeholder=値`, `readonly`, `clearable`, `multiple`, `creatable`, `match=contains|starts-with`, `search-group`, `open`, `load-delay=数値`, `load-min-length=数値`, `max-items=値`, `reorderable`, `name=値`, `disabled`, `required`, `size=sm|md|lg`, `aria-label=値`
  - スロット: (既定)
  - イベント: `change`, `input`, `jimble-search`, `jimble-create`, `jimble-load-error`, `jimble-reorder`, `jimble-open`, `jimble-close`, `input`, `change`
- **`jimble-dual-listbox`** — 左右に分かれた選択(デュアルリストボックス)。
  - 属性: `value=値`, `available-label=値`, `selected-label=値`, `move-all`, `max-items=値`, `match=contains|starts-with`, `reorderable`, `search-group`, `name=値`, `disabled`, `required`, `size=sm|md|lg`, `aria-label=値`
  - イベント: `input`, `change`, `jimble-reorder`, `input`, `change`
- **`jimble-date-input`** — 日付・日時・期間の入力。
  - 属性: `value=値`, `min=値`, `max=値`, `placeholder=値`, `readonly`, `picker-only`, `range`, `time`, `months=数値`, `minute-step=数値`, `first-day-of-week=数値`, `open`, `name=値`, `disabled`, `required`, `size=sm|md|lg`, `aria-label=値`
  - イベント: `type`, `input`, `change`, `input`, `change`
- **`jimble-color-input`** — 色の入力。
  - 属性: `value=値`, `placeholder=値`, `readonly`, `presets=値`, `alpha`, `open`, `name=値`, `disabled`, `required`, `size=sm|md|lg`, `aria-label=値`
  - イベント: `type`, `input`, `change`, `input`, `change`
- **`jimble-file-input`** — ファイルの添付。
  - 属性: `accept=値`, `multiple`, `max-size=値`, `max-files=値`, `preview`, `name=値`, `disabled`, `required`, `size=sm|md|lg`, `aria-label=値`
  - イベント: `input`, `change`, `jimble-reject`, `jimble-upload-start`, `jimble-upload-complete`, `jimble-upload-error`, `input`, `change`
  - 状態: `:state(has-files)`, `:state(dragging)`
- **`jimble-checkbox`** — チェックボックス。
  - 属性: `indeterminate`, `checked`, `value=値`, `name=値`, `disabled`, `required`, `size=sm|md|lg`, `aria-label=値`
  - スロット: (既定)
  - イベント: `change`, `input`, `change`
- **`jimble-radio-group`** — ラジオのグループ。
  - 属性: `value=値`, `orientation=vertical|horizontal`, `appearance=default|segmented`, `name=値`, `disabled`, `required`, `size=sm|md|lg`, `aria-label=値`
  - スロット: (既定)
  - イベント: `input`, `change`, `input`, `change`
- **`jimble-radio`** — ラジオ。
  - 属性: `value=値`, `disabled`, `size=sm|md|lg`
  - スロット: (既定)
  - 状態: `:state(checked)`, `:state(disabled)`, `:state(segmented)`
  - 説明: `radio-group` のページ
- **`jimble-switch`** — オン/オフのスイッチ。
  - 属性: `checked`, `value=値`, `name=値`, `disabled`, `required`, `size=sm|md|lg`, `aria-label=値`
  - スロット: (既定)
  - イベント: `change`, `input`, `change`
- **`jimble-tree`**（試験的） — 開閉できる階層の一覧（WAI-ARIA の Tree View パターン）。
  - 属性: `value=値`, `selection=none|single|multiple`, `checked-values=all|leaves`, `guides`, `name=値`, `disabled`, `required`, `size=sm|md|lg`, `aria-label=値`
  - スロット: (既定)
  - イベント: `input`, `change`, `jimble-selection-change`, `jimble-expand`, `jimble-collapse`, `input`, `change`
- **`jimble-tree-item`**（試験的） — 木の項目。
  - 属性: `label=値`, `value=値`, `expanded`, `lazy`, `disabled`
  - スロット: (既定), `icon`, `end`
  - 状態: `:state(expanded)`, `:state(selected)`, `:state(checked)`, `:state(mixed)`, `:state(disabled)`
  - 説明: `tree` のページ

## Do / Don't

部品ごとの、こうする（Do）と、避ける（Don't）。ドキュメントの各部品のページの「Do / Don't」と同じ内容。

### Button（`jimble-button`）

**Do**

- 1 つの画面で、主な操作 1 つだけを `variant="primary"` にする。ほかは secondary（既定）か ghost。
- 削除など取り消せない操作は `variant="danger"` にし、確認のダイアログを挟む。
- 処理中は `loading` を付ける（二度押しを防ぎ、フォーカスを保つ）。
- アイコンだけのボタン（`icon-only`）には `aria-label` を付ける。

**Don't**

- ページの移動に `onclick` で `location` を書き換える。`href` を付けてリンクにする。
- 送信ボタンの `name` / `value` を、サーバーで読もうとする（送信されない）。必要ならネイティブの `<button>`。
- `disabled` で押せない理由を伝えないまま置く。押したときに、足りない項目を示すほうが分かりやすい。

### Input（`jimble-input`）

**Do**

- 1 行の文字の入力に使い、`jimble-field` で名前を付ける。
- 内容に合う `type`（email・tel・url・number・password）と `autocomplete` を付ける。
- 単位や記号は `slot="prefix"` / `slot="suffix"` に置く。

**Don't**

- 日付に使う。それは `jimble-date-input`（`type="date"` はない）。
- 複数行の文章に使う。それは `jimble-textarea`。
- `placeholder` をラベルの代わりにする。

### Textarea（`jimble-textarea`）

**Do**

- 複数行の文章（メモ・説明）の入力に使い、`jimble-field` で名前を付ける。
- 書く量に合わせて高さを変えるなら `autosize`、最初の高さは `rows`。
- 上限があるときは `maxlength` を付ける。

**Don't**

- Enter で送信されると考える（Enter は改行）。
- 1 行で足りる入力に使う。それは `jimble-input`。
- コードやテンプレートの編集に使う。それは `jimble-code-editor`。

### Checkbox（`jimble-checkbox`）

**Do**

- 1 つの項目のオン・オフを、送信するときに確定させる（同意する、メールを受け取る）。
- ラベルは既定スロットの文字に書く。
- 複数から選ぶときは、`jimble-field` か `<fieldset>` でまとめ、まとまりに名前を付ける。
- 一部だけ選ばれている状態（すべて選ぶ、の親）は `indeterminate`。

**Don't**

- 押した瞬間に設定が変わるもの（通知を受け取る、などの即時の切り替え）に使う。それは `jimble-switch`。
- 1 つだけ選ばせる選択に使う。それは `jimble-radio-group`。
- `checked` 属性を書き換えて、利用者が変えた値を戻そうとする（属性は初期値。現在値は `checked` プロパティ）。

### Switch（`jimble-switch`）

**Do**

- 押した瞬間に効く、オン・オフの設定（通知を受け取る、など）に使う。
- ラベルは既定スロットの文字に、状態ではなく設定の名前を書く（「通知を受け取る」）。
- 変えたことを `change` で受けて、すぐ保存する（保存したことを伝える）。

**Don't**

- 送信して初めて効く同意・選択に使う。それは `jimble-checkbox`。
- ラベルに「オン」「オフ」の言葉を入れる（状態はスイッチ自身が伝える）。
- 複数の選択肢から 1 つを選ばせる。それは `jimble-radio-group`。

### Radio Group（`jimble-radio-group`）

**Do**

- 2〜6 個ほどの中から 1 つを選ばせる。選択肢は `jimble-radio`。
- グループに名前を付ける（`jimble-field` の `label`、または `aria-label`）。
- 短い選択肢を横に並べるときは `orientation="horizontal"`。表示の切り替えなど 2〜5 個の短い選択肢は `appearance="segmented"`。

**Don't**

- 選択肢が多いときに使う。それは `jimble-select` か `jimble-combobox`。
- 複数を選ばせる。それは `jimble-checkbox`。
- `appearance="segmented"` を、その場の操作（保存・削除）のボタンの並びに使う。それは `jimble-button`。
- 既定の選択がないまま、必須にもしない（送られない値ができる）。

### Field（`jimble-field`）

**Do**

- 入力部品を包み、`label`（名前）・`hint`（補足）・`error`（誤り）を付ける。
- 必須なら `required` を付ける（中の部品にも伝わる）。
- サーバーが返した誤りは `error` 属性に入れる。
- 独自の検証は `validate` プロパティ（関数）で書く。

**Don't**

- ラベルを `placeholder` だけで済ませる（入力すると消える）。
- 1 つの `jimble-field` に、別々の値の入力部品を何個も入れて、まとめて 1 つのラベルにする。
- `validate` を属性に書く（JavaScript のプロパティ）。

### Select（`jimble-select`）

**Do**

- 10 個ほどまでの選択肢から、1 つを選ばせる。選択肢は `jimble-option`。
- `jimble-field` で名前を付け、未選択を許さないなら `required`。
- 未選択のときの案内は `placeholder` に書く。

**Don't**

- 最初の選択肢が自動で選ばれると考える（未選択から始まる）。
- 選択肢が多いときに使う。それは `jimble-combobox`。
- その場の操作（編集・削除）を選ばせる。それは `jimble-dropdown-menu`。

### Date Input（`jimble-date-input`）

**Do**

- 日付・日時・期間（`range`）を選ばせる。
- 値は文字列（`YYYY-MM-DD`、期間は `開始/終了`）で扱う。
- 選べる範囲が決まっているときは `min` / `max` を付ける。

**Don't**

- `jimble-input` に `type="date"` を付ける（ない）。
- `Date` オブジェクトを `value` に渡す。
- 秒やタイムゾーンを扱う画面に使う（未対応）。

### Color Input（`jimble-color-input`）

**Do**

- ラベルの色・テーマの色など、利用者に色を選ばせる。
- よく使う色は `presets` で候補に出す。
- 透けた色も選ばせるときだけ `alpha` を付ける。

**Don't**

- 決まった色の中から選ばせるのに使う。それは選択肢（`jimble-radio-group` や `jimble-select`）。
- 選ばれた色の上に文字を載せるとき、コントラストを確かめない。
- 値を `#rrggbb` 以外の形（`rgb()`・色の名前）で渡す。

### Combobox（`jimble-combobox`）

**Do**

- 選択肢が多く（都道府県・顧客）、文字を打って探して選ぶときに使う。
- サーバーから候補を取るときは `load` プロパティで渡し、`signal` を `fetch` に渡す。
- 複数を選ぶなら `multiple`、一覧にない値も受け付けるなら `creatable`。

**Don't**

- 選択肢が 10 個ほどまでのときに使う。それは `jimble-select`。
- 打った文字がそのまま値になると思い込む（選んだ候補だけが値になる。打った文字は `jimble-search`）。
- 候補の取得で、前の問い合わせを止めない（`signal` を無視する）。

### File Input（`jimble-file-input`）

**Do**

- ファイルの添付に使う。受け付ける形式は `accept`、大きさは `max-size`、数は `max-files` で制限する。
- 送る前にサーバーへ上げるなら `upload` プロパティを渡す（進捗・中止・再試行がつく）。
- サーバー側でも、形式と大きさを必ず検証する。

**Don't**

- `accept` だけで、安全なファイルしか来ないと考える。
- アップロード中に、送信できるようにする（検証が通らない）。
- 1 つの画面に、同じ目的の添付欄を何個も並べる（`multiple` を使う）。

### Dual Listbox（`jimble-dual-listbox`）

**Do**

- 多くの候補から、いくつかを選んで並べる（表示する列・権限）に使う。
- 左右の一覧の名前を `available-label` / `selected-label` で付ける。
- 選んだ順に意味があるときは `reorderable`。

**Don't**

- 選択肢が少ないときに使う。それは `jimble-checkbox` の並び、または `jimble-combobox multiple`。
- 値を `values` 以外（右の一覧の DOM）から読む。
- 上限があるのに `max-items` を付けず、送信してから断る。

### Code Editor（`jimble-code-editor`）

**Do**

- メールの文面・HTML・JSON のテンプレートなど、変数を含むコードの編集に使う。
- 全部入りに含まれないので、別に読み込む（`@hidemikimura/jimble-ui/code-editor`、CDN は `dist/cdn/code-editor.js`）。
- 変数は `variables` プロパティで渡し、ボタンやメニューから入れるときは `insertVariable()` を呼ぶ。

**Don't**

- ふつうの複数行の文章に使う。それは `jimble-textarea`（読み込みが軽い）。
- Tab でインデントできることを前提にする（Tab は次の項目へ移る）。
- 送信された `{{name}}` を、サーバーで検証せずに使う。

### Tree（`jimble-tree`）

**Do**

- 商品カテゴリ・部署・フォルダなど、データの階層を見て選ぶのに使う。
- 木に名前を付ける（`jimble-field` の `label`、または `aria-label`）。
- 項目には `label` と `value` を付ける。よく見る枝は `expanded` で開いておく。
- 子が多い・遅い枝は `lazy` にし、`jimble-expand` で読み込む（子が無いと分かったら `lazy` を外す）。

**Don't**

- ページの移動（サイドバー）に使う。それは `jimble-sidebar-nav` の `jimble-nav-group`。
- 階層の無い一覧に使う。それは `jimble-table` や `jimble-checkbox` の並び。
- 階層を 5 段より深くする。浅くまとめるか、別の画面に分ける。
- 項目の中に、ボタンやリンクを置く（項目そのものが操作の対象になる）。
