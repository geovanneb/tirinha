[English](../../README.md) · [Português](README.pt-BR.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [한국어](README.ko.md) · [Türkçe](README.tr.md)

# tirinha

**Escribe un cómic en JSON. Recibe la página dibujada.**

[![test](https://github.com/geovanneb/tirinha/actions/workflows/test.yml/badge.svg)](https://github.com/geovanneb/tirinha/actions/workflows/test.yml)
[![MIT](https://img.shields.io/badge/license-MIT-ffd23f)](../../LICENSE)
[![Node 18.3+](https://img.shields.io/badge/node-18.3%2B-2a9d8f)](../../package.json)
[![0 dependencies](https://img.shields.io/badge/dependencies-0-ec5032)](../../package.json)

![A la izquierda un JSON corto, a la derecha la viñeta que dibuja: una gata le pregunta a un zorro quién se comió la última galleta](../gallery/hero.webp)

*Tirinha* es como se llama en Brasil a la tira cómica. Tú escribes quién está, qué siente y qué dice. tirinha dibuja a las personas, el lugar y los globos, y elige la cámara. Todo se dibuja con código, así que todo se puede cambiar y mezclar: no hay archivos de imagen, ni dependencias, ni IA al dibujar, y el mismo JSON siempre da la misma página. Funciona en Node y en el navegador.

[Pruébalo en el navegador](https://geovanneb.github.io/tirinha/) · [Úsalo desde tu código](../API.md) · [Todos los campos y nombres](../REFERENCE.md) · [Escribe una buena historia](../WRITING.md) · [Contribuye](../../CONTRIBUTING.md)

## Empieza

Necesitas Node 18.3 o más nuevo. Esto crea una historia corta y la dibuja:

```sh
npm install github:geovanneb/tirinha
npx tirinha init
npx tirinha render story.json --out page.svg
```

Desde tu código:

```js
import { readFileSync, writeFileSync } from 'node:fs'
import { render } from 'tirinha'
import { fonts } from 'tirinha/fonts'

const story = JSON.parse(readFileSync('story.json', 'utf8'))
writeFileSync('page.svg', render(story, { style: 'manga', fonts }))
```

En una página web, sin instalar nada:

```html
<script type="module" src="https://cdn.jsdelivr.net/gh/geovanneb/tirinha@v0.1.0/src/element.js"></script>
<tirinha-comic src="story.json" art="manga"></tirinha-comic>
```

La historia de la imagen de arriba es [examples/cookie.json](../../examples/cookie.json). Hay 21 más en [examples/stories](../../examples/stories).

## Qué incluye

- **12 estilos de arte**, desde la tinta y el manga hasta la tiza y el grabado popular brasileño
- **82 expresiones** que puedes intensificar o mezclar, y **91 poses**
- **28 especies**, 36 disfraces listos, 36 peinados y cualquier color
- **30 lugares**, la mayoría con luz que cambia según la hora del día
- **5 formatos**: página, tira, cuadrado, story y webtoon

![Una historia en doce estilos de arte](../gallery/one-story-many-styles.webp)

<details>
<summary>Mira todas las poses, expresiones y disfraces</summary>

![Todas las poses](../gallery/poses.webp)
![Todas las expresiones](../gallery/faces.webp)
![Disfraces listos](../gallery/cast.webp)

</details>

## Los personajes son datos

Solo hace falta el `id`. Lo que no digas, tirinha lo elige a partir del `id`, siempre de la misma manera, así que Ana siempre es Ana. Cambia un campo y tienes a otra persona.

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

![Cambia un campo y tienes a otra persona](../gallery/traits.webp)

Una cara es un nombre, una versión más fuerte o una mezcla. Sin pose, la cara elige una.

```json
[
  { "id": "ana", "face": "happy" },
  { "id": "ana", "face": { "name": "happy", "intensity": 1.4 } },
  { "id": "ana", "face": { "sad": 0.6, "angry": 0.4 }, "pose": "armsCrossed" }
]
```

## También dirige

- Los globos siguen el orden de lectura, no tapan las caras y apuntan a la boca.
- La cámara cambia de distancia de una viñeta a otra, y las primeras muestran el lugar.
- Las personas se miran, y nadie tapa a quien tiene al lado.
- `review(story)` te dice qué sigue flojo, como demasiadas palabras o tres planos iguales seguidos.

![Una página completa: una noche en la cocina, un zorro, una gata y la última galleta](../gallery/midnight.webp)

## Pensada también para modelos de lenguaje

Un modelo escribe buen JSON y dibuja mal, así que déjale solo la primera parte. Dale [la guía de escritura](../WRITING.md) y pídele una historia. El [JSON Schema](../../schema.json) funciona con salida estructurada, y `validate` explica cada error de forma que un modelo pueda corregirlo:

```js
import { validate } from 'tirinha'

validate({ panels: [{ scene: 'kitchn' }] })
// [{ path: 'panels[0].scene', message: '"kitchn" is not a known scene. Did you mean "kitchen"?' }]
```

Un nombre equivocado nunca rompe la página: tirinha lo omite y dibuja el resto. Claude escribió la mayoría de las historias de ejemplo, cada una a partir de una línea.

## ¿Es para ti?

| Quieres | Usa |
| --- | --- |
| Una página completa, con viñetas, globos y personas que actúan | tirinha |
| Solo un avatar a partir de un nombre de usuario, en muchos estilos | [DiceBear](https://www.dicebear.com) |
| Personas dibujadas a mano, para componer tú | [Open Peeps](https://www.openpeeps.com) |
| Personajes listos para una diapositiva o un gráfico | [Comicgen](https://github.com/gramener/comicgen) |

No hace animación, fotos ni retratos de personas reales. Es un proyecto joven: antes de la 1.0, una versión nueva puede cambiar los dibujos, así que fija la versión que uses.

## Comunidad

Las ideas, preguntas, dibujos y traducciones son bienvenidos, en cualquier idioma.

- [Cómo contribuir](../../CONTRIBUTING.md), con tu primera pose en cuatro pasos
- [Próximos pasos](../../ROADMAP.md): qué está flojo y dónde ayuda más tu trabajo
- [Discusiones](https://github.com/geovanneb/tirinha/discussions) para preguntar y mostrar lo que hiciste
- [Avisa de un dibujo que está mal](https://github.com/geovanneb/tirinha/issues/new/choose)
- [Código de conducta](../../CODE_OF_CONDUCT.md) y [seguridad](../../SECURITY.md)

Si tirinha te ayudó a contar una historia, una estrella ayuda a que otras personas la encuentren.

## Licencia

[MIT](../../LICENSE). Puedes vender lo que dibujes. Las fuentes tienen sus propias licencias abiertas, mira [fonts](../../fonts/README.md).
