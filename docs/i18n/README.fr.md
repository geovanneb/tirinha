[English](../../README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [한국어](README.ko.md) · [Türkçe](README.tr.md)

# tirinha

**Écrivez une BD en JSON. Recevez la page dessinée.**

[![test](https://github.com/geovanneb/tirinha/actions/workflows/test.yml/badge.svg)](https://github.com/geovanneb/tirinha/actions/workflows/test.yml)
[![MIT](https://img.shields.io/badge/license-MIT-ffd23f)](../../LICENSE)
[![Node 18.3+](https://img.shields.io/badge/node-18.3%2B-2a9d8f)](../../package.json)
[![0 dependencies](https://img.shields.io/badge/dependencies-0-ec5032)](../../package.json)

![À gauche un court JSON, à droite la case qu'il dessine : une chatte demande à un renard qui a mangé le dernier biscuit](../gallery/hero.webp)

*Tirinha* est le mot brésilien pour un strip de bande dessinée. Vous écrivez qui est là, ce que chacun ressent et ce qu'il dit. tirinha dessine les personnages, le lieu et les bulles, et choisit le cadrage. Tout est dessiné par du code, donc tout peut être changé et mélangé : pas de fichiers image, pas de dépendances, pas d'IA au moment du dessin, et le même JSON donne toujours la même page. Elle fonctionne dans Node et dans le navigateur.

[Essayer dans le navigateur](https://geovanneb.github.io/tirinha/) · [L'utiliser dans votre code](../API.md) · [Tous les champs et les noms](../REFERENCE.md) · [Écrire une bonne histoire](../WRITING.md) · [Contribuer](../../CONTRIBUTING.md)

## Commencer

Il faut Node 18.3 ou plus récent. Ceci crée une petite histoire et la dessine :

```sh
npm install github:geovanneb/tirinha
npx tirinha init
npx tirinha render story.json --out page.svg
```

Dans votre code :

```js
import { readFileSync, writeFileSync } from 'node:fs'
import { render } from 'tirinha'
import { fonts } from 'tirinha/fonts'

const story = JSON.parse(readFileSync('story.json', 'utf8'))
writeFileSync('page.svg', render(story, { style: 'manga', fonts }))
```

Dans une page web, sans rien installer :

```html
<script type="module" src="https://cdn.jsdelivr.net/gh/geovanneb/tirinha@v0.1.0/src/element.js"></script>
<tirinha-comic src="story.json" art="manga"></tirinha-comic>
```

L'histoire de l'image ci-dessus est [examples/cookie.json](../../examples/cookie.json). Il y en a 21 autres dans [examples/stories](../../examples/stories).

## Ce qu'il y a dedans

- **12 styles graphiques**, de l'encre et du manga à la craie et à la gravure populaire brésilienne
- **82 expressions** à renforcer ou à mélanger, et **91 poses**
- **28 espèces**, 36 costumes prêts à l'emploi, 36 coiffures et toutes les couleurs
- **30 lieux**, la plupart avec une lumière qui change selon l'heure
- **5 formats** : page, strip, carré, story et webtoon

![Une histoire en douze styles graphiques](../gallery/one-story-many-styles.webp)

<details>
<summary>Voir toutes les poses, expressions et costumes</summary>

![Toutes les poses](../gallery/poses.webp)
![Toutes les expressions](../gallery/faces.webp)
![Costumes prêts à l'emploi](../gallery/cast.webp)

</details>

## Les personnages sont des données

Seul l'`id` est obligatoire. tirinha choisit le reste à partir de l'`id`, toujours de la même façon : Ana est toujours Ana. Changez un champ et vous avez quelqu'un d'autre.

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

![Changez un champ, obtenez quelqu'un d'autre](../gallery/traits.webp)

Un visage est un nom, une version plus forte ou un mélange. Sans pose, le visage en choisit une.

```json
[
  { "id": "ana", "face": "happy" },
  { "id": "ana", "face": { "name": "happy", "intensity": 1.4 } },
  { "id": "ana", "face": { "sad": 0.6, "angry": 0.4 }, "pose": "armsCrossed" }
]
```

## Elle met aussi en scène

- Les bulles suivent l'ordre de lecture, évitent les visages et pointent vers la bouche.
- Le cadrage change d'une case à l'autre, et les premières cases montrent le lieu.
- Les personnages se regardent, et personne ne cache son voisin.
- `review(story)` signale ce qui reste faible, comme trop de mots ou trois plans identiques à la suite.

![Une page complète : une nuit dans la cuisine, un renard, une chatte et le dernier biscuit](../gallery/midnight.webp)

## Pensée aussi pour les modèles de langage

Un modèle écrit bien le JSON et dessine mal : laissez-lui seulement la première partie. Donnez-lui [le guide d'écriture](../WRITING.md) et demandez une histoire. Le [JSON Schema](../../schema.json) fonctionne avec les sorties structurées, et `validate` explique chaque erreur de façon à ce qu'un modèle puisse la corriger :

```js
import { validate } from 'tirinha'

validate({ panels: [{ scene: 'kitchn' }] })
// [{ path: 'panels[0].scene', message: '"kitchn" is not a known scene. Did you mean "kitchen"?' }]
```

Un nom faux ne casse jamais la page : tirinha l'ignore et dessine le reste. Claude a écrit la plupart des histoires d'exemple, chacune à partir d'une seule ligne.

## Est-ce pour vous ?

| Vous voulez | Utilisez |
| --- | --- |
| Une page complète, avec des cases, des bulles et des personnages qui jouent | tirinha |
| Seulement un avatar à partir d'un nom d'utilisateur, dans beaucoup de styles | [DiceBear](https://www.dicebear.com) |
| Des personnages dessinés à la main, à composer vous-même | [Open Peeps](https://www.openpeeps.com) |
| Des personnages prêts pour une diapositive ou un graphique | [Comicgen](https://github.com/gramener/comicgen) |

Elle ne fait ni animation, ni photos, ni portraits de personnes réelles. Le projet est jeune : avant la 1.0, une nouvelle version peut changer les dessins, alors fixez la version que vous utilisez.

## Communauté

Les idées, questions, dessins et traductions sont les bienvenus, dans toutes les langues.

- [Comment contribuer](../../CONTRIBUTING.md), avec une première pose en quatre étapes
- [Feuille de route](../../ROADMAP.md) : ce qui est faible et où l'aide compte le plus
- [Discussions](https://github.com/geovanneb/tirinha/discussions) pour poser des questions et montrer vos pages
- [Signaler un dessin raté](https://github.com/geovanneb/tirinha/issues/new/choose)
- [Code de conduite](../../CODE_OF_CONDUCT.md) et [sécurité](../../SECURITY.md)

Si tirinha vous a aidé à raconter une histoire, une étoile aide d'autres personnes à la trouver.

## Licence

[MIT](../../LICENSE). Vous pouvez vendre ce que vous dessinez. Les polices ont leurs propres licences libres, voir [fonts](../../fonts/README.md).
