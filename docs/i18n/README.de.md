[English](../../README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [한국어](README.ko.md) · [Türkçe](README.tr.md)

# tirinha

**Schreib einen Comic als JSON. Du bekommst die gezeichnete Seite.**

[![test](https://github.com/geovanneb/tirinha/actions/workflows/test.yml/badge.svg)](https://github.com/geovanneb/tirinha/actions/workflows/test.yml)
[![MIT](https://img.shields.io/badge/license-MIT-ffd23f)](../../LICENSE)
[![Node 18.3+](https://img.shields.io/badge/node-18.3%2B-2a9d8f)](../../package.json)
[![0 dependencies](https://img.shields.io/badge/dependencies-0-ec5032)](../../package.json)

![Links ein kurzes JSON, rechts das Bild, das daraus entsteht: Eine Katze fragt einen Fuchs, wer den letzten Keks gegessen hat](../gallery/hero.webp)

*Tirinha* heißt in Brasilien der Comicstrip. Du schreibst, wer da ist, was die Figuren fühlen und was sie sagen. tirinha zeichnet die Figuren, den Ort und die Sprechblasen und wählt die Kamera. Alles wird mit Code gezeichnet, also lässt sich alles ändern und mischen: keine Bilddateien, keine Abhängigkeiten, keine KI beim Zeichnen, und dasselbe JSON ergibt immer dieselbe Seite. Es läuft in Node und im Browser.

[Im Browser ausprobieren](https://geovanneb.github.io/tirinha/) · [Im eigenen Code nutzen](../API.md) · [Alle Felder und Namen](../REFERENCE.md) · [Eine gute Geschichte schreiben](../WRITING.md) · [Mitmachen](../../CONTRIBUTING.md)

## Loslegen

Du brauchst Node 18.3 oder neuer. Das hier legt eine kleine Geschichte an und zeichnet sie:

```sh
npm install github:geovanneb/tirinha
npx tirinha init
npx tirinha render story.json --out page.svg
```

Im Code:

```js
import { readFileSync, writeFileSync } from 'node:fs'
import { render } from 'tirinha'
import { fonts } from 'tirinha/fonts'

const story = JSON.parse(readFileSync('story.json', 'utf8'))
writeFileSync('page.svg', render(story, { style: 'manga', fonts }))
```

In einer Webseite, ganz ohne Installation:

```html
<script type="module" src="https://cdn.jsdelivr.net/gh/geovanneb/tirinha@v0.1.0/src/element.js"></script>
<tirinha-comic src="story.json" art="manga"></tirinha-comic>
```

Die Geschichte im Bild oben ist [examples/cookie.json](../../examples/cookie.json). 21 weitere liegen in [examples/stories](../../examples/stories).

## Was drin ist

- **12 Zeichenstile**, von Tusche und Manga bis Kreide und brasilianischem Holzschnitt
- **82 Gesichtsausdrücke**, die du verstärken oder mischen kannst, und **91 Posen**
- **28 Arten von Figuren**, 36 fertige Kostüme, 36 Frisuren und jede Farbe
- **30 Orte**, die meisten mit Licht, das sich mit der Tageszeit ändert
- **5 Formate**: Seite, Strip, Quadrat, Story und Webtoon

![Eine Geschichte in zwölf Zeichenstilen](../gallery/one-story-many-styles.webp)

<details>
<summary>Alle Posen, Gesichtsausdrücke und Kostüme ansehen</summary>

![Alle Posen](../gallery/poses.webp)
![Alle Gesichtsausdrücke](../gallery/faces.webp)
![Fertige Kostüme](../gallery/cast.webp)

</details>

## Figuren sind Daten

Nur die `id` ist nötig. Was du weglässt, wählt tirinha anhand der `id`, immer auf dieselbe Weise. So bleibt Ana immer Ana. Ändere ein Feld, und du hast eine andere Person.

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

![Ein Feld ändern, eine andere Person bekommen](../gallery/traits.webp)

Ein Gesicht ist ein Name, eine stärkere Version davon oder eine Mischung. Ohne Pose wählt das Gesicht eine passende.

```json
[
  { "id": "ana", "face": "happy" },
  { "id": "ana", "face": { "name": "happy", "intensity": 1.4 } },
  { "id": "ana", "face": { "sad": 0.6, "angry": 0.4 }, "pose": "armsCrossed" }
]
```

## Regie führt es auch

- Sprechblasen folgen der Leserichtung, verdecken keine Gesichter und zeigen zum Mund.
- Die Kamera wechselt von Bild zu Bild die Entfernung, und die ersten Bilder zeigen den Ort.
- Die Figuren sehen sich an, und niemand verdeckt den Nachbarn.
- `review(story)` sagt dir, was noch schwach ist, etwa zu viele Wörter oder dreimal dieselbe Einstellung.

![Eine ganze Seite: eine Nacht in der Küche, ein Fuchs, eine Katze und der letzte Keks](../gallery/midnight.webp)

## Auch für Sprachmodelle gemacht

Ein Modell schreibt gutes JSON und zeichnet schlecht. Überlass ihm also nur den ersten Teil. Gib ihm [die Schreibanleitung](../WRITING.md) und bitte um eine Geschichte. Das [JSON Schema](../../schema.json) funktioniert mit strukturierter Ausgabe, und `validate` erklärt jeden Fehler so, dass ein Modell ihn beheben kann:

```js
import { validate } from 'tirinha'

validate({ panels: [{ scene: 'kitchn' }] })
// [{ path: 'panels[0].scene', message: '"kitchn" is not a known scene. Did you mean "kitchen"?' }]
```

Ein falscher Name macht nie die Seite kaputt: tirinha lässt ihn weg und zeichnet den Rest. Die meisten Beispielgeschichten hat Claude geschrieben, jede aus einer einzigen Zeile.

## Ist es das Richtige für dich?

| Du möchtest | Nimm |
| --- | --- |
| Eine ganze Seite mit Bildern, Sprechblasen und Figuren, die handeln | tirinha |
| Nur einen Avatar aus einem Benutzernamen, in vielen Stilen | [DiceBear](https://www.dicebear.com) |
| Von Hand gezeichnete Menschen, die du selbst zusammensetzt | [Open Peeps](https://www.openpeeps.com) |
| Fertige Figuren für eine Folie oder ein Diagramm | [Comicgen](https://github.com/gramener/comicgen) |

Es macht keine Animationen, keine Fotos und keine Abbilder echter Menschen. Das Projekt ist jung: Vor 1.0 kann eine neue Version die Zeichnungen verändern. Leg die Version, die du nutzt, also fest.

## Community

Ideen, Fragen, Zeichnungen und Übersetzungen sind willkommen, in jeder Sprache.

- [So machst du mit](../../CONTRIBUTING.md), mit deiner ersten Pose in vier Schritten
- [Roadmap](../../ROADMAP.md): was schwach ist und wo Hilfe am meisten bringt
- [Diskussionen](https://github.com/geovanneb/tirinha/discussions) für Fragen und um deine Comics zu zeigen
- [Eine misslungene Zeichnung melden](https://github.com/geovanneb/tirinha/issues/new/choose)
- [Verhaltenskodex](../../CODE_OF_CONDUCT.md) und [Sicherheit](../../SECURITY.md)

Wenn tirinha dir beim Erzählen geholfen hat, hilft ein Stern anderen, es zu finden.

## Lizenz

[MIT](../../LICENSE). Du darfst verkaufen, was du zeichnest. Die Schriften haben eigene offene Lizenzen, siehe [fonts](../../fonts/README.md).
