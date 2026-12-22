---
title: "Web 標準動向 2026年12月版"
emoji: "⛄"
type: "idea" # tech: 技術記事 / idea: アイデア
topics: ["cybozuwebstandards", "frontend"]
publication_name: "cybozu_frontend"
published: true
---

こんにちは！ サイボウズ株式会社 フロントエンドエンジニアの [Saji (@sajikix)](https://x.com/sajikix) です。

## はじめに

サイボウズは 2025 年 4 月より、W3C のメンバーに加入しました。

https://blog.cybozu.io/entry/joining-w3c

標準化プロセスに関わることができるようになるための最初の一歩として、フロントエンドエンジニアの一部のメンバーは積極的に Web 標準のキャッチアップを行っています。

そこで、毎月メンバーが興味を持った Web 標準に関する話題や、実際に標準化プロセスに関わることができた場合にはその報告などを 1 つの記事としてまとめ、紹介していきます。
また、ここでは W3C に限らず、TC39 や WHATWG などの標準化団体のトピックについても扱います。

:::message
今月の執筆者は以下の 5 名です。

- [Saji](https://x.com/sajikix)
  - 主にECMA402に関連するトピックを執筆
  - 今月の推しトピックは「[ECMA-402 should stop accepting language subtags with more than 3 letters](#%E3%80%90saji%E3%81%AE%E6%8E%A8%E3%81%97%E3%80%91ecma-402-should-stop-accepting-language-subtags-with-more-than-3-letters)」
- [saku](https://x.com/sakupi01)
  - HTML, CSS に関連するトピックを執筆
  - 今月の推しトピックは「[Proposal: display-visibility property](#%E3%80%90saku-%E3%81%AE%E6%8E%A8%E3%81%97%E3%80%91%5Bcss-display-4%5D-proposal%3A-display-visibility-property)」
- [mehm8128](https://x.com/mehm8128)
  - 主にアクセシビリティに関連するトピックを執筆
  - 今月の推しトピックは「[Add PC-Talker as an extended AT](#%E3%80%90mehm8128%E3%81%AE%E6%8E%A8%E3%81%97%E3%80%91add-pc-talker-as-an-extended-at-by-mehm8128-%C2%B7-pull-request-%23419-%C2%B7-accessibilitysupported%2Fa11ysupport.io)」
- [くらっち](https://x.com/kuracchi04)
  - 主にECMA262に関連するトピックを執筆
  - 今月の推しトピックは「[Bitwise Counting to stage 2](#%E3%80%90%E3%81%8F%E3%82%89%E3%81%A3%E3%81%A1%E3%81%AE%E6%8E%A8%E3%81%97%E3%80%91bitwise-counting-to-stage-2)」
- [こばりょー](https://x.com/re00871489)
  - 主にDesign tokenに関連するトピックを執筆
  - 今月の推しトピックは「[Ambiguity in merged group structure](#%E3%80%90%E3%81%93%E3%81%B0%E3%82%8A%E3%82%87%E3%83%BC%E3%81%AE%E6%8E%A8%E3%81%97%E3%80%91ambiguity-in-merged-group-structure)」

:::

## HTML

### Blink: Intent to Ship: Menu elements

https://groups.google.com/a/chromium.org/g/blink-dev/c/y3IiyoNChfE

Open UI で設計されてきたメニュー用の HTML 要素の Intent to Ship です。`<menubar>`、`<menulist>`、`<menuitem>`、`<submenu>`、`<menuitemradio>`、`<menuitemcheckbox>` の 6 要素で、Chrome 162 で ship される予定です。

popover と anchor positioning の上に作られており、メニューに必要なキーボード操作やアクセシビリティのロールを最初から備えています。これまで ARIA の作法に沿って自作していたメニューやメニューバーを、HTML 要素だけで組めるようになります。

### Blink: Intent to Ship: Customizable select multiple dropdown

https://groups.google.com/a/chromium.org/g/blink-dev/c/RhbHzCsGUHw

複数選択のドロップダウン (`<select multiple size=1>`) でも、`appearance: base-select` でスタイルをカスタマイズできるようにする Intent to Ship が出ました。これで `<select>` のすべての表示形式がカスタマイズできるようになります。

## CSS

### Blink: Intent to Ship: CSS `fit-content()` function for sizing properties

https://groups.google.com/a/chromium.org/g/blink-dev/c/NqTI1U7Znq0

`width` や `height` などのサイズ指定プロパティで `fit-content()` 関数を使えるようにする Intent to Ship です。Safari Technology Preview 259 でも対応しています。

```css
.card {
  width: fit-content(400px);
}
```

既存の `fit-content` キーワードは利用可能な領域を上限にしますが、関数形では引数の長さを上限にできます。これまでグリッドのトラック指定でしか使えなかった `fit-content()` が、通常のサイズ指定にも使えるようになる変更も兼ねています。

### First Public Working Draft: CSS Spatial Layout Module Level 1

https://www.w3.org/news/2026/first-public-working-draft-css-spatial-layout-module-level-1/

[2026年11月の記事](https://zenn.dev/cybozu_frontend/articles/web_standards_trends_202611)で紹介した spatial CSS が、CSS Spatial Layout Module Level 1 として First Public Working Draft になりました。

### 【saku の推し】\[css-display-4\] Proposal: `display-visibility` property

https://github.com/w3c/csswg-drafts/issues/12046

`display` とは独立して要素を非表示にする `display-visibility` プロパティの追加が決まりました。値は `normal | none` で、`none` を指定すると `display` が `none` として扱われます。

`display: none` で隠した要素を再表示するには、元の `display` の値が何かを知っている必要がありました。また、`hidden` 属性は `display: none` を指定するだけなので、`display: grid` などを指定すると隠れなくなってしまいます。`display-visibility` を使うと、`display` の値に関係なく表示・非表示を切り替えられます。

```css
.item { display: grid; }
.item.is-hidden { display-visibility: none; }
```

## ARIA・WCAG

### Add HTML Anchor Element with href Test Plan by mehm8128 · Pull Request #1419 · w3c-cg/aria-at

https://github.com/w3c-cg/aria-at/pull/1419

主にブラウザ・支援技術間の相互互換性に関する手動・自動テスト基盤の構築を進めているARIA-ATプロジェクトに、mehm8128が出していたテストケース追加のPRがマージされました。

従来のARIA-ATは[APG](https://www.w3.org/WAI/ARIA/apg/)を基にしたテストケースの作成に注力していましたが、最近はよりアトミックなケースの作成も進めています。これは[Accessibility Compat Data](https://acd.lolaslab.co/)プロジェクトと密接に関係があります。

Accessibility Compat DataやそのARIA-ATとの関係などは、[Accessibility Compat Data (ACD) Project - Adv2026 Accessibility Supported - mehm8128のWeblog](https://weblog.hm8128.me/adv2026-as/day5/)で解説しています。

### 【mehm8128の推し】Add PC-Talker as an extended AT by mehm8128 · Pull Request #419 · accessibilitysupported/a11ysupport.io

https://github.com/accessibilitysupported/a11ysupport.io/pull/419

ブラウザ・支援技術間の相互互換性に関する情報をまとめているa11ysupport.ioというWebサイトに、日本のスクリーンリーダーであるPC-Talkerを追加するPRをmehm8128が作成し、マージされました。

今はCore ATではなくてExtended ATという扱いなのでメインの表には掲載されていませんが、今後テスト結果が充実してきたらCore ATになる可能性もあります。テスト結果は誰でもissueとして送信することが可能なので、興味のある方はしてみてください。

## JavaScript

### ECMA402

#### Intl Supported Time Zone Options for Stage 1

https://github.com/tc39/proposal-intl-supported-time-zone-options

`EST5EDT` などの古いタイムゾーン ID は、IANA の TZDB で一度非推奨になっていましたが、TZDB 2026d で非推奨が取り消され、再び独立したゾーンとして扱われるようになりました。今の仕様のままだと、これらの ID が `Intl.supportedValuesOf("timeZone")` の結果に含まれ、タイムゾーンの選択 UI にも表示されてしまいます。また、この API が返すタイムゾーンの一覧はもともとブラウザごとに異なっていました。この提案は、`Intl.supportedValuesOf("timeZone")` が返す一覧を実装間でそろえるためのもので、先月の TG2 での支持を受けて、TC39 第 117 回の本会議（2026 年 11 月）で Stage 1 になりました。

今月の TG2 では、エイリアスや古いゾーンも含めた「すべての」タイムゾーンを返す option を最初の版に入れるかが議論されました。値の検証やキャッシュ、テストのために完全な一覧が欲しいというユースケースが挙がりましたが、その用途なら CLDR のデータを npm パッケージなどから取得すればよく、言語に組み込む理由としては弱いという意見が多く出ました。また、ICU4X のような実装は、エイリアスや非推奨のデータを列挙できる形で持つとは限らないという指摘もありました。

会議の結果、この提案では先月議論した「都市ベースのゾーン + `UTC`（エイリアスと古いゾーンは含めない）」という既定の挙動をそろえることに絞り、完全な一覧を返す option は将来の検討に回す方向になりました。

#### 【Sajiの推し】ECMA-402 should stop accepting language subtags with more than 3 letters

https://github.com/tc39/ecma402/issues/951

ロケール識別子の言語サブタグの部分（`en-US` の `en`など）は通常 2〜3 文字ですが、現在の ECMA-402 は 5〜8 文字の言語サブタグも受け付けます。この Issue は、こうした使い道のない長いサブタグを受け付けないようにしようというものです。ただし、受け付けなくすると既存のサイトが壊れるおそれがあるため、HTTP Archive のデータを使って、Web 上のコードで `Intl` のコンストラクタなどにどんな値が渡されているかが調査されました。

調査の結果、5 文字以上の値で最も多く使われていたのは `"default"` でした。`"default"` は 7 文字なので現在は言語のサブタグとして解釈され、結果的に処理系の既定のロケールにフォールバックしています。そのため、例外を投げるように変えるとこれらのサイトが壊れてしまいます。

会議では、5〜8 文字の言語のサブタグを受け付けたうえで、常に既定のロケールとして扱うという案が支持されました。こうすると現在の挙動を保ったまま、実装がこうした値をそのまま保持する必要がなくなります。調査データを各自で確認したうえで、数か月後に normative な PR を出す予定です。

#### Consider making ResolveLocale return the normalized requested locale instead of the available locale

https://github.com/tc39/ecma402/issues/830

現在のIntl仕様では、`resolvedOptions().locale` は、要求したロケールではなく、実装があらかじめ持っている「利用可能なロケールの一覧」の中から選んだロケールを返します。この Issue は、これを、要求したロケールを正規化したものを返すように変えようというものです。地域のサブタグ（`-CA` など）は時刻表記やカレンダーにも影響するので、一覧にあるロケールに丸めると情報が失われてしまいます。また、実装上、言語・地域・拡張の組み合わせをすべて一覧として持つのは現実的ではないという問題もあります。

この議論の中で、`localeMatcher` option の扱いも話題になりました。仕様では、ロケールを選ぶ方法として `"lookup"` と `"best fit"` を指定できますが、主要な 3 つのブラウザは `"lookup"` しか実装しておらず、`"best fit"` を指定しても `"lookup"` と同じ挙動になります。そのため、たとえば Chrome ではノルウェー語の `nn` を指定すると、本来使える `no`（ノルウェー語）ではなく英語にフォールバックしてしまいます。

```js
new Intl.DateTimeFormat("nn", { dateStyle: "full" }).format(new Date());
// 'Thursday, December 10, 2026'

new Intl.DateTimeFormat("no", { dateStyle: "full" }).format(new Date());
// 'torsdag 10. desember 2026'
```

`localeMatcher` は誰の役にも立っていないので削除してはどうかという意見も出ましたが、今回の Issue の範囲外として別に議論することになりました。会議の結果、2023 年にこの Issue が出されたときより変更への支持が増えていることが確認され、PR の草案を作って今後の会議で議論することになりました。

#### Semantics of year: "2-digit" and year style

https://github.com/tc39/proposal-intl-eradisplay/issues/16

eraDisplay は、`Intl.DateTimeFormat` で年に紀元（「紀元前」など）を表示するかどうかを制御できるようにする Stage 2 の提案です。先月の TG2 では、新しい option を追加せず、既存の `year` option の値を拡張する案を検討することになっていました。今月はその案をもとに、`year: "numeric"` と `year: "2-digit"` が、2026 年・1925 年・西暦 75 年・紀元前 2222 年といった年をそれぞれどう表示すべきかが議論されました。

会議では、次の方向でおおむね意見がまとまりました。

- `year: "numeric"` は年を省略せずに表示する（2026、1925、75 AD、2222 BC）
- `year: "2-digit"` は常に下 2 桁を表示する（2 桁の年は、前後の文脈から世紀がわかる場面でのみ意味があるため）
- 曖昧にならない範囲で年を短くする表示（26、1925、75 AD、2222 BC）は、新しい値 `year: "short"` で選べるようにする

紀元と `year: "2-digit"` を組み合わせた場合の扱いはまだ決まっておらず、新しい値との組み合わせではエラーにするという案も出ています。今後、`year: "short"` を提案に加えて、次回以降の会議で議論する予定です。

#### Decide how CurrencyFormatter marks the currency in write\_to\_parts

https://github.com/unicode-org/icu4x/issues/8743

ICU4X の Issue ですが、`Intl.NumberFormat.prototype.formatToParts()` の結果に関わるため TG2 で議論されました。通貨の書式の中には、通貨記号を小数点の位置に置くものがあります。たとえば、ポルトガルの旧通貨エスクード（`PTE`）は `12,345$00` のように表記します。現在の `formatToParts()` では、この `$` は `decimal`（小数点）として扱われ、`currency` の要素には幅のない空白（ZWSP）が入ります。この `$` を `currency` として扱うべきかが問題になりました。

`PTE` はすでにユーロに置き換えられて使われていないので、`formatToParts()` の構造を複雑にしてまで対応する必要はないという意見が多く出ました。ただし、CLDR がこうした書式を正式にサポートするようになれば考え直す余地はあるとされています。TG2 として特に意見がなければ、扱いは CLDR・ICU・ICU4X の判断に任せることになります。

#### Decide on relative weekday formatting support for RelativeTimeFormat

https://github.com/unicode-org/icu4x/issues/8823

こちらも ICU4X の Issue です。`Intl.RelativeTimeFormat` は「1 日前」と「昨日」を出し分けられますが、「先週の水曜日」や「2 つ前の月曜日」のような曜日を使った相対表現には対応していません。CLDR にはそのためのデータがあるため、ECMA-402 で扱う範囲に入るかが確認されました。

会議では、実際にそうした表現を使う場面が思い浮かばないという意見が多く、ICU4C にデータや機能があるという理由だけで機能を増やすべきではないという指摘もありました。会議の結果、この機能の優先度は高くないと判断され、ICU4X では現在の設計に無理なく収まる場合にのみ対応すればよい、という方向になりました。

### ECMA262

#### 【くらっちの推し】Bitwise Counting to stage 2

https://github.com/tc39/proposal-popcount

整数のビットを数える `Math.popcount32` と `Math.ctz32` を追加する提案です。TC39 第 117 回の MTG（2026 年 11 月）で Stage 0 から Stage 2 へ昇格しました。

ビット単位の数え上げとして、JavaScript には先頭の 0 の個数を返す `Math.clz32` しかありません。

1 になっているビットの個数（popcount）や末尾の 0 の個数（count trailing zeros）は、ビットマップや HAMT のデータ構造の計算に使われ、多くの CPU と WebAssembly が専用の命令を持っています。

しかし、JavaScript ではループやビット演算の組み合わせで自前で書くしかなく、読みにくいうえに効率も良くありません。

```js
// 自前で実装する
const popcount = (x) => {
  let n = x >>> 0;
  let count = 0;
  while (n !== 0) {
    n &= n - 1; // 最下位の 1 のビットを 1 つ落とす
    count++;
  }
  return count;
};
const ctz = (x) => {
  x |= 0;
  return x ? 31 - Math.clz32(x & -x) : 32;
};

// 提案: 組み込みの関数を使う
Math.popcount32(0b1011); // 3
Math.popcount32(-1); // 32（符号なし 32 ビット整数として数える）
Math.ctz32(0b1000); // 3
Math.ctz32(0); // 32
```

`popcount` は C++ の `std::popcount`、Rust の `count_ones`、Python の `int.bit_count()` など多くの言語の標準ライブラリにあります。64 ビット整数や BigInt への対応は、今後の検討事項として挙げられています。

#### Iterator Transfer to stage 1

https://github.com/tc39/proposal-iterator-transfer

イテレーターの状態を新しいイテレーターへ移し、元のイテレーターを閉じる `transfer()` メソッドを追加する提案です。TC39 第 117 回の MTG で Stage 0 から Stage 1 へ昇格しました。

`ReadableStream.from()` やイテレーターヘルパーの `.map()` のように、イテレーターを受け取る API の多くは、そのイテレーターから値を取り出すのは自分だけだという前提で動いています。

しかし、渡した側に元のイテレーターへの参照が残っていれば、そこから `next()` を呼んで値を横取りできてしまいます。受け取る側がこれを防ぐには、呼び出し元を信頼するか、先に全件をバッファへ読み出すしかなく、後者は遅延評価の利点を失い、無限のシーケンスも扱えません。

`transfer()` は `ArrayBuffer.prototype.transfer()` をモデルにしており、呼び出すと続きから読める新しいイテレーターを返し、元のイテレーターは完了済みとして振る舞うようになります。

```js
function* gen() {
  yield "a";
  yield "b";
}

// これまで: 元のイテレーターから値を横取りできてしまう
const g1 = gen();
const upper = g1.map((s) => s.toUpperCase());
g1.next(); // { value: "a", done: false }
upper.next(); // { value: "B", done: false } "A" が抜け落ちる

// 提案: transfer() で状態を移してから渡す
const g2 = gen();
const safe = g2.transfer().map((s) => s.toUpperCase());
g2.next(); // { value: undefined, done: true } 元は閉じている
safe.next(); // { value: "A", done: false }
```

`for-of` などで値を取り出している途中のイテレーターに対して `transfer()` を呼ぶと、`TypeError` を投げる方針です。

また、自分で定義したイテレーターは、状態をクラスのフィールドやクロージャに持っていてエンジンからは移せないため、状態の移し方を `Symbol.iteratorTransfer` メソッドとして自分で実装する案が検討されています。仕様テキストはまだ書かれておらず、細部はこれからの議論で変わる可能性があります。

## Design Tokens

仕様の新しいリリースや大きな変更がない落ち着いた月でした。新しいissueで、Resolverモジュールを使ったときの仕様の曖昧さが指摘されたほか、Style Dictionaryのパッチリリースがありました。

### 【こばりょーの推し】Ambiguity in merged group structure

https://github.com/design-tokens/community-group/issues/459

Resolverで複数のファイルを合成したときにこのルールをどう当てるのかが、仕様に書かれていないことを指摘するissueです。

Formatモジュールでは、1つのオブジェクトが`$value`と子（トークンやグループ）を同時に持つことを禁止しており、ツールはエラーとして報告することになっています。`color`と`color.at-rest`のように親子の名前のトークンを両方置きたいときは、`color`の値を`$root`に入れます。

`{ "color": { "$root": { "$value": "…" }, "at-rest": { "$value": "…" } } }`

※上の例は説明のために簡略化したものです。

このとき`color`のトークンを参照するには、`{color.$root}`と書きます。

Resolverで複数のファイルを合成する際、このルールをどう適用するのかが仕様に書かれていませんでした。

たとえば、setのファイルで`color.at-rest`などを定義し、modifierのファイルで`color`に`$value`を置くと、どちらのファイルも単独ではルールを守っているのに、合成すると`color`がトークンとグループを兼ねてしまいます。

起票者の提案は2つで、ルールを合成前のファイルと合成後の結果のどちらに当てるのかを仕様に明記することと、参照で`$root`を省略できるようにすることです。Resolverを使う製品が増えてきたことで、仕様に書かれていなかった部分が議論されるようになったのだと思います。

### Style Dictionary v5.8.1のリリース

https://github.com/style-dictionary/style-dictionary/releases/tag/v5.8.1

Style Dictionaryのv5.8.1がリリースされました。パッチリリースですがDTCGフォーマットに関わる修正が入っていました。

まず、`expand`オプションでtypographyやborderのような合成型のトークンを展開するときの、DTCGのdimension型やcolor型の値の扱いが変わりました。これまでは`fontSize`の`{ "value": 16, "unit": "px" }`が`-value`と`-unit`の2つのトークンに、color型の値が`colorSpace`と`components`に分かれていましたが、今回のリリース以降はオブジェクトのまま1つのトークンとして扱われます。

また、上書きするトークンの値がtypographyやshadowのようなオブジェクトや配列のときは、マージではなく置き換えになりました。v5.8.0で入った`source`と`include`の挙動の変更が、トークンの値にも広がった形です。これまでは2レイヤーのshadowを1レイヤーのshadowで上書きすると、2つ目のレイヤーが残ることがありましたが、1レイヤーになります。

### Tokens Studio for Figma 2.13.5のリリース

https://github.com/tokens-studio/figma-plugin/releases/tag/2.13.5

Tokens Studio for Figmaの2.13.5がリリースされました。shadowトークンの値をDTCGの`offsetX`・`offsetY`で書いたとき、Figmaのエフェクトスタイルが空のまま作られてしまう不具合が修正されました。

## Baseline

### 📃 December 2026 release notes

https://web-platform-dx.github.io/web-features-explorer/release-notes/december-2026/

## Misc

### Publish WSG as Statement

https://github.com/w3c/sustainableweb-ig/issues/312

WSG (Web Sustainability Guidelines) は12/14にDraft NoteからNoteに昇格しました。

そして現在、Statementへ昇格させることへの合意を取っています。NoteはGroupとして支持する文書ですが、StatementになるとW3C全体として支持する文書であるというステータスになります。

### Accessibility Japan Community Group

https://www.w3.org/community/a11yjp/

W3CにAccessibility Japan Community Groupが設立されました。

日本におけるアクセシビリティに関連する活動を行っていくCommunity Groupとのことです。
