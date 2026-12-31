[English](../../README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **日本語** · [简体中文](README.zh-CN.md) · [한국어](README.ko.md) · [Türkçe](README.tr.md)

# tirinha

**JSONで書くと、マンガのページが描き上がります。**

[![test](https://github.com/geovanneb/tirinha/actions/workflows/test.yml/badge.svg)](https://github.com/geovanneb/tirinha/actions/workflows/test.yml)
[![MIT](https://img.shields.io/badge/license-MIT-ffd23f)](../../LICENSE)
[![Node 18.3+](https://img.shields.io/badge/node-18.3%2B-2a9d8f)](../../package.json)
[![0 dependencies](https://img.shields.io/badge/dependencies-0-ec5032)](../../package.json)

![左に短いJSON、右にそこから描かれたコマ。ネコがキツネに、最後のクッキーを食べたのは誰かと聞いている](../gallery/hero.webp)

*Tirinha*(チリーニャ)は、ブラジルで「コママンガ」を意味する言葉です。誰がいて、どんな気持ちで、何を話すかを書くだけで、人物、場所、フキダシを描き、カメラの距離も決めます。すべてコードで描くので、何でも変えたり組み合わせたりできます。画像ファイルも依存パッケージもなく、描画にAIは使いません。同じJSONからは、いつも同じページができます。Nodeとブラウザで動きます。

[ブラウザで試す](https://geovanneb.github.io/tirinha/) · [コードから使う](../API.md) · [すべての項目と名前](../REFERENCE.md) · [よい物語を書く](../WRITING.md) · [参加する](../../CONTRIBUTING.md)

## はじめる

Node 18.3以上が必要です。短い物語を作り、描画します。

```sh
npm install github:geovanneb/tirinha
npx tirinha init
npx tirinha render story.json --out page.svg
```

コードから使う場合:

```js
import { readFileSync, writeFileSync } from 'node:fs'
import { render } from 'tirinha'
import { fonts } from 'tirinha/fonts'

const story = JSON.parse(readFileSync('story.json', 'utf8'))
writeFileSync('page.svg', render(story, { style: 'manga', fonts }))
```

Webページで使う場合(インストール不要):

```html
<script type="module" src="https://cdn.jsdelivr.net/gh/geovanneb/tirinha@v0.1.0/src/element.js"></script>
<tirinha-comic src="story.json" art="manga"></tirinha-comic>
```

上の画像の物語は [examples/cookie.json](../../examples/cookie.json) です。[examples/stories](../../examples/stories) にはほかに21本あります。

## できること

- **12種類の画風**: ペン画、マンガ調から、チョーク、ブラジルの木版画まで
- 強さを変えたり混ぜたりできる**82種類の表情**と、**91種類のポーズ**
- **28種類の種族**、36種類の衣装セット、36種類の髪型、自由な色
- **30種類の場所**。多くは時間帯によって光が変わります
- **5種類の形式**: ページ、横長のコママンガ、正方形、ストーリー、ウェブトゥーン

![ひとつの物語を12種類の画風で](../gallery/one-story-many-styles.webp)

<details>
<summary>すべてのポーズ、表情、衣装を見る</summary>

![すべてのポーズ](../gallery/poses.webp)
![すべての表情](../gallery/faces.webp)
![衣装セット](../gallery/cast.webp)

</details>

## キャラクターはデータ

必要なのは `id` だけです。書かなかった項目は `id` をもとに毎回同じように決まるので、アナはいつもアナのままです。項目をひとつ変えれば、別の人になります。

```json
{
  "id": "ana",
  "sex": "female",
  "skin": "brown",
  "hair": { "style": "curly", "color": "black" },
  "eyes": { "color": "green", "shape": "almond" },
  "glasses": "round",
  "outfit": { "top": "hoodie", "topColor": "teal", "bottom": "jeans" }
}
```

![項目をひとつ変えると、別の人になる](../gallery/traits.webp)

表情は、名前だけでも、強めても、混ぜても指定できます。ポーズを書かなければ、表情に合うものが選ばれます。

```json
[
  { "id": "ana", "face": "happy" },
  { "id": "ana", "face": { "name": "happy", "intensity": 1.4 } },
  { "id": "ana", "face": { "sad": 0.6, "angry": 0.4 }, "pose": "armsCrossed" }
]
```

## 演出もおまかせ

- フキダシは読む順番に並び、顔を隠さず、しっぽは口に向きます。
- コマごとにカメラの距離が変わり、最初のほうのコマで場所を見せます。
- 人物は互いに視線を向け、隣の人を隠しません。
- `review(story)` は、文字が多すぎる、同じ構図が3回続くなど、弱いところを教えてくれます。

![1ページの作例。夜のキッチン、キツネとネコ、そして最後のクッキー](../gallery/midnight.webp)

## 言語モデルとも相性がよい設計

言語モデルはJSONを書くのは得意でも、絵は苦手です。そこで、書くところだけを任せます。[書き方ガイド](../WRITING.md)を渡して、物語を頼んでください。[JSON Schema](../../schema.json) は構造化出力に使えます。`validate` は、モデルが自分で直せるように間違いを説明します。

```js
import { validate } from 'tirinha'

validate({ panels: [{ scene: 'kitchn' }] })
// [{ path: 'panels[0].scene', message: '"kitchn" is not a known scene. Did you mean "kitchen"?' }]
```

名前を間違えてもページは壊れません。その部分だけを省いて、残りを描きます。サンプルの物語の多くは、1行の指示からClaudeが書いたものです。

## こんな方に

| やりたいこと | おすすめ |
| --- | --- |
| コマ、フキダシ、演技する人物がそろったページを作りたい | tirinha |
| ユーザー名から、いろいろな画風のアバターだけを作りたい | [DiceBear](https://www.dicebear.com) |
| 手描きの人物を自分で組み合わせたい | [Open Peeps](https://www.openpeeps.com) |
| スライドやグラフに使える、できあいのキャラクターがほしい | [Comicgen](https://github.com/gramener/comicgen) |

アニメーション、写真、実在の人物の似顔絵には対応していません。まだ新しいプロジェクトで、1.0より前は新しいバージョンで絵が変わることがあります。使うバージョンは固定してください。

## コミュニティ

アイデア、質問、絵、翻訳を歓迎します。日本語で書いていただいて大丈夫です。

- [参加のしかた](../../CONTRIBUTING.md): 最初のポーズを4ステップで
- [ロードマップ](../../ROADMAP.md): まだ弱いところと、手伝ってほしいところ
- [ディスカッション](https://github.com/geovanneb/tirinha/discussions): 質問や作品の紹介に
- [おかしな絵を報告する](https://github.com/geovanneb/tirinha/issues/new/choose)
- [行動規範](../../CODE_OF_CONDUCT.md)と[セキュリティ](../../SECURITY.md)

物語づくりの役に立ったら、スターを付けていただけるとほかの人にも見つけてもらいやすくなります。

## ライセンス

[MIT](../../LICENSE)です。描いた作品は販売できます。フォントにはそれぞれのオープンライセンスがあります。[fonts](../../fonts/README.md)をご覧ください。
