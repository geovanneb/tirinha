**English** · [Português](docs/i18n/README.pt-BR.md) · [Español](docs/i18n/README.es.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [日本語](docs/i18n/README.ja.md) · [简体中文](docs/i18n/README.zh-CN.md) · [한국어](docs/i18n/README.ko.md) · [Türkçe](docs/i18n/README.tr.md)

# tirinha

**Write a comic as JSON. Get a drawn page.**

[![test](https://github.com/geovanneb/tirinha/actions/workflows/test.yml/badge.svg)](https://github.com/geovanneb/tirinha/actions/workflows/test.yml)
[![MIT](https://img.shields.io/badge/license-MIT-ffd23f)](LICENSE)
[![Node 18.3+](https://img.shields.io/badge/node-18.3%2B-2a9d8f)](package.json)
[![0 dependencies](https://img.shields.io/badge/dependencies-0-ec5032)](package.json)

![On the left a short JSON, on the right the panel it draws: a cat asks a fox who ate the last cookie](docs/gallery/hero.webp)

*Tirinha* is the Brazilian word for a comic strip. You write who is there, how they feel and what they say. tirinha draws the people, the place and the balloons, and chooses the camera. Everything is drawn by code, so everything can be changed and mixed: there are no image files, no dependencies and no AI at run time, and the same JSON always gives the same page. It works in Node and in the browser.

[Try it in your browser](https://geovanneb.github.io/tirinha/) · [Use it from code](docs/API.md) · [Every field and name](docs/REFERENCE.md) · [Write a good story](docs/WRITING.md) · [Contribute](CONTRIBUTING.md)

## Start

You need Node 18.3 or newer. This writes a small story and draws it:

```sh
npm install github:geovanneb/tirinha
npx tirinha init
npx tirinha render story.json --out page.svg
```

From code:

```js
import { readFileSync, writeFileSync } from 'node:fs'
import { render } from 'tirinha'
import { fonts } from 'tirinha/fonts'

const story = JSON.parse(readFileSync('story.json', 'utf8'))
writeFileSync('page.svg', render(story, { style: 'manga', fonts }))
```

In a web page, with nothing to install:

```html
<script type="module" src="https://cdn.jsdelivr.net/gh/geovanneb/tirinha@v0.1.0/src/element.js"></script>
<tirinha-comic src="story.json" art="manga"></tirinha-comic>
```

The story in the picture above is [examples/cookie.json](examples/cookie.json). There are 21 more in [examples/stories](examples/stories).

## What is inside

- **12 art styles**, from ink and manga to chalk and Brazilian woodcut
- **82 expressions** that you can make stronger or mix, and **91 poses**
- **28 species**, 36 ready costumes, 36 hairstyles, and any color
- **30 places**, most with light that changes with the time of day
- **5 page formats**: page, strip, square, story and webtoon

![One story in twelve art styles](docs/gallery/one-story-many-styles.webp)

<details>
<summary>See every pose, every expression and every costume</summary>

![Every pose](docs/gallery/poses.webp)
![Every expression](docs/gallery/faces.webp)
![Ready costumes](docs/gallery/cast.webp)

</details>

## Characters are data

Only the `id` is needed. tirinha chooses what you leave out from the `id`, always in the same way, so Ana is always Ana. Change one field and you have another person.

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

![Change one field, get another person](docs/gallery/traits.webp)

A face is a name, a stronger version of it, or a mix. Without a pose, the face chooses one.

```json
[
  { "id": "ana", "face": "happy" },
  { "id": "ana", "face": { "name": "happy", "intensity": 1.4 } },
  { "id": "ana", "face": { "sad": 0.6, "angry": 0.4 }, "pose": "armsCrossed" }
]
```

## It directs too

- Balloons follow the reading order, stay off the faces, and point to the mouth.
- The camera changes distance from panel to panel, and the first panels show the place.
- People look at each other, and nobody covers a neighbor.
- `review(story)` tells you what is still weak, such as too many words or three equal shots in a row.

![A full page: a night in the kitchen, a fox, a cat and the last cookie](docs/gallery/midnight.webp)

## Made for language models too

A model writes good JSON and bad drawings, so let it do only the first part. Give it [the writing guide](docs/WRITING.md) and ask for a story. [The JSON Schema](schema.json) works with structured output, and `validate` explains each mistake in a way that a model can fix:

```js
import { validate } from 'tirinha'

validate({ panels: [{ scene: 'kitchn' }] })
// [{ path: 'panels[0].scene', message: '"kitchn" is not a known scene. Did you mean "kitchen"?' }]
```

A wrong name never breaks a page: tirinha leaves it out and draws the rest. Claude wrote most of the example stories, from one line each.

## Is it for you?

| You want | Use |
| --- | --- |
| A full page with panels, balloons and people who act | tirinha |
| Only an avatar from a user name, in many styles | [DiceBear](https://www.dicebear.com) |
| People drawn by hand, to compose yourself | [Open Peeps](https://www.openpeeps.com) |
| Ready characters for a slide or a chart | [Comicgen](https://github.com/gramener/comicgen) |

It does not do animation, photos or likenesses of real people. It is young: before 1.0, a new version can change how things are drawn, so fix the version that you use.

## Community

Ideas, questions, drawings and translations are welcome, in any language.

- [How to contribute](CONTRIBUTING.md), with a first pose in four steps
- [Roadmap](ROADMAP.md): what is weak and where help counts most
- [Discussions](https://github.com/geovanneb/tirinha/discussions) for questions, and to show what you made
- [Report a bad drawing](https://github.com/geovanneb/tirinha/issues/new/choose)
- [Code of conduct](CODE_OF_CONDUCT.md) and [security](SECURITY.md)

If tirinha helped you tell a story, a star helps other people find it.

## License

[MIT](LICENSE). You can sell what you draw. The fonts have their own open licenses, see [fonts](fonts/README.md).
