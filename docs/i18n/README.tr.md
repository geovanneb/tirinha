[English](../../README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [한국어](README.ko.md) · **Türkçe**

# tirinha

**Çizgi romanı JSON olarak yaz. Çizilmiş sayfayı al.**

[![test](https://github.com/geovanneb/tirinha/actions/workflows/test.yml/badge.svg)](https://github.com/geovanneb/tirinha/actions/workflows/test.yml)
[![MIT](https://img.shields.io/badge/license-MIT-ffd23f)](../../LICENSE)
[![Node 18.3+](https://img.shields.io/badge/node-18.3%2B-2a9d8f)](../../package.json)
[![0 dependencies](https://img.shields.io/badge/dependencies-0-ec5032)](../../package.json)

![Solda kısa bir JSON, sağda onun çizdiği panel: bir kedi, son kurabiyeyi kimin yediğini bir tilkiye soruyor](../gallery/hero.webp)

*Tirinha*, Brezilya'da kısa çizgi romana verilen addır. Sahnede kimin olduğunu, ne hissettiğini ve ne söylediğini sen yazarsın. tirinha insanları, mekânı ve konuşma balonlarını çizer, kamerayı da kendisi seçer. Her şey kodla çizilir, bu yüzden her şey değiştirilebilir ve karıştırılabilir: görsel dosyası yok, bağımlılık yok, çalışırken yapay zekâ yok ve aynı JSON her zaman aynı sayfayı verir. Node'da da tarayıcıda da çalışır.

[Tarayıcında dene](https://geovanneb.github.io/tirinha/) · [Kodda kullan](../API.md) · [Bütün alanlar ve adlar](../REFERENCE.md) · [İyi bir hikâye yaz](../WRITING.md) · [Katkıda bulun](../../CONTRIBUTING.md)

## Başlangıç

Node 18.3 veya daha yenisi gerekir. Bu komutlar küçük bir hikâye yazar ve onu çizer:

```sh
npm install github:geovanneb/tirinha
npx tirinha init
npx tirinha render story.json --out page.svg
```

Kod içinden:

```js
import { readFileSync, writeFileSync } from 'node:fs'
import { render } from 'tirinha'
import { fonts } from 'tirinha/fonts'

const story = JSON.parse(readFileSync('story.json', 'utf8'))
writeFileSync('page.svg', render(story, { style: 'manga', fonts }))
```

Bir web sayfasında, hiçbir şey kurmadan:

```html
<script type="module" src="https://cdn.jsdelivr.net/gh/geovanneb/tirinha@v0.1.0/src/element.js"></script>
<tirinha-comic src="story.json" art="manga"></tirinha-comic>
```

Yukarıdaki resimde gördüğün hikâye [examples/cookie.json](../../examples/cookie.json) dosyasındadır. [examples/stories](../../examples/stories) klasöründe 21 hikâye daha var.

## İçinde ne var

- Mürekkepten mangaya, tebeşirden Brezilya ahşap baskısına kadar **12 çizim tarzı**
- Güçlendirebileceğin ya da karıştırabileceğin **82 yüz ifadesi** ve **91 poz**
- **28 tür**, 36 hazır kostüm, 36 saç modeli ve istediğin her renk
- Çoğunun ışığı günün saatine göre değişen **30 mekân**
- **5 sayfa biçimi**: sayfa, şerit, kare, story ve webtoon

![On iki çizim tarzında tek bir hikâye](../gallery/one-story-many-styles.webp)

<details>
<summary>Bütün pozları, bütün ifadeleri ve bütün kostümleri gör</summary>

![Bütün pozlar](../gallery/poses.webp)
![Bütün ifadeler](../gallery/faces.webp)
![Hazır kostümler](../gallery/cast.webp)

</details>

## Karakterler veridir

Yalnızca `id` gereklidir. tirinha, yazmadıklarını `id`'ye bakarak ve her zaman aynı şekilde seçer; yani Ana hep Ana'dır. Tek bir alanı değiştirirsen karşında başka biri olur.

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

![Tek bir alanı değiştir, başka biri ortaya çıksın](../gallery/traits.webp)

Yüz ifadesi bir ad, o adın daha güçlü hâli ya da bir karışım olabilir. Poz yazmazsan pozu yüz ifadesi seçer.

```json
[
  { "id": "ana", "face": "happy" },
  { "id": "ana", "face": { "name": "happy", "intensity": 1.4 } },
  { "id": "ana", "face": { "sad": 0.6, "angry": 0.4 }, "pose": "armsCrossed" }
]
```

## Yönetmenlik de yapar

- Balonlar okuma sırasını izler, yüzleri kapatmaz ve ağzı gösterir.
- Kameranın uzaklığı panelden panele değişir, ilk paneller mekânı gösterir.
- İnsanlar birbirine bakar ve kimse yanındakinin önünü kapatmaz.
- `review(story)` nelerin hâlâ zayıf olduğunu söyler; örneğin çok fazla sözcük ya da art arda üç aynı çekim.

![Tam bir sayfa: mutfakta bir gece, bir tilki, bir kedi ve son kurabiye](../gallery/midnight.webp)

## Dil modelleri için de yapıldı

Bir model iyi JSON yazar ama kötü çizer; o yüzden ona yalnızca ilk kısmı bırak. Ona [yazım rehberini](../WRITING.md) ver ve bir hikâye iste. [JSON Schema](../../schema.json) yapılandırılmış çıktıyla çalışır, `validate` da her hatayı bir modelin düzeltebileceği şekilde açıklar:

```js
import { validate } from 'tirinha'

validate({ panels: [{ scene: 'kitchn' }] })
// [{ path: 'panels[0].scene', message: '"kitchn" is not a known scene. Did you mean "kitchen"?' }]
```

Yanlış bir ad sayfayı asla bozmaz: tirinha onu atlar, geri kalanını çizer. Örnek hikâyelerin çoğunu, her biri için tek bir satırdan yola çıkarak Claude yazdı.

## Sana göre mi?

| İstediğin | Kullan |
| --- | --- |
| Panelleri, balonları ve rol yapan karakterleri olan tam bir sayfa | tirinha |
| Yalnızca kullanıcı adından, birçok tarzda bir avatar | [DiceBear](https://www.dicebear.com) |
| Kendin birleştireceğin, elle çizilmiş insanlar | [Open Peeps](https://www.openpeeps.com) |
| Bir slayt ya da grafik için hazır karakterler | [Comicgen](https://github.com/gramener/comicgen) |

Animasyon, fotoğraf ya da gerçek kişilere benzeyen çizimler yapmaz. Daha çok yeni: 1.0'dan önce yeni bir sürüm çizimlerin görünüşünü değiştirebilir, bu yüzden kullandığın sürümü sabitle.

## Topluluk

Fikirler, sorular, çizimler ve çeviriler her dilde memnuniyetle karşılanır.

- [Nasıl katkıda bulunulur](../../CONTRIBUTING.md): dört adımda ilk pozun da içinde
- [Yol haritası](../../ROADMAP.md): nelerin zayıf olduğu ve yardımın en çok nerede işe yarayacağı
- Sorular için ve yaptıklarını göstermek için [Discussions](https://github.com/geovanneb/tirinha/discussions)
- [Kötü bir çizimi bildir](https://github.com/geovanneb/tirinha/issues/new/choose)
- [Davranış kuralları](../../CODE_OF_CONDUCT.md) ve [güvenlik](../../SECURITY.md)

tirinha bir hikâye anlatmana yardım ettiyse, vereceğin bir yıldız başkalarının da onu bulmasına yardım eder.

## Lisans

[MIT](../../LICENSE). Çizdiklerini satabilirsin. Yazı tiplerinin kendi açık lisansları var, [fonts](../../fonts/README.md) sayfasına bak.
