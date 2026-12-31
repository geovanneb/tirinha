[English](../../README.md) · **Português** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [한국어](README.ko.md) · [Türkçe](README.tr.md)

# tirinha

**Escreva um quadrinho em JSON. Receba a página desenhada.**

[![test](https://github.com/geovanneb/tirinha/actions/workflows/test.yml/badge.svg)](https://github.com/geovanneb/tirinha/actions/workflows/test.yml)
[![MIT](https://img.shields.io/badge/license-MIT-ffd23f)](../../LICENSE)
[![Node 18.3+](https://img.shields.io/badge/node-18.3%2B-2a9d8f)](../../package.json)
[![0 dependencies](https://img.shields.io/badge/dependencies-0-ec5032)](../../package.json)

![À esquerda um JSON curto, à direita o quadro que ele desenha: uma gata pergunta a uma raposa quem comeu o último biscoito](../gallery/hero.webp)

Você escreve quem está na cena, o que cada um sente e o que diz. A tirinha desenha as pessoas, o lugar e os balões, e escolhe a câmera. Tudo é desenhado por código, então tudo pode ser mudado e misturado: não há arquivos de imagem, dependências nem IA na hora de desenhar, e o mesmo JSON sempre gera a mesma página. Funciona no Node e no navegador.

[Teste no navegador](https://geovanneb.github.io/tirinha/) · [Use no seu código](../API.md) · [Todos os campos e nomes](../REFERENCE.md) · [Escreva uma boa história](../WRITING.md) · [Contribua](../../CONTRIBUTING.md)

## Comece

Você precisa do Node 18.3 ou mais novo. Isto cria uma história pequena e a desenha:

```sh
npm install github:geovanneb/tirinha
npx tirinha init
npx tirinha render story.json --out page.svg
```

No código:

```js
import { readFileSync, writeFileSync } from 'node:fs'
import { render } from 'tirinha'
import { fonts } from 'tirinha/fonts'

const story = JSON.parse(readFileSync('story.json', 'utf8'))
writeFileSync('page.svg', render(story, { style: 'manga', fonts }))
```

Em uma página web, sem instalar nada:

```html
<script type="module" src="https://cdn.jsdelivr.net/gh/geovanneb/tirinha@v0.1.0/src/element.js"></script>
<tirinha-comic src="story.json" art="manga"></tirinha-comic>
```

A história da imagem acima é [examples/cookie.json](../../examples/cookie.json). Há mais 21 em [examples/stories](../../examples/stories).

## O que vem dentro

- **12 estilos de arte**, do nanquim e do mangá ao giz e ao cordel
- **82 expressões** que você pode reforçar ou misturar, e **91 poses**
- **28 espécies**, 36 figurinos prontos, 36 cabelos e qualquer cor
- **30 lugares**, a maioria com luz que muda com a hora do dia
- **5 formatos**: página, tira, quadrado, story e webtoon

![Uma história em doze estilos de arte](../gallery/one-story-many-styles.webp)

<details>
<summary>Veja todas as poses, expressões e figurinos</summary>

![Todas as poses](../gallery/poses.webp)
![Todas as expressões](../gallery/faces.webp)
![Figurinos prontos](../gallery/cast.webp)

</details>

## Personagens são dados

Só o `id` é obrigatório. O que você não disser, a tirinha escolhe a partir do `id`, sempre do mesmo jeito, então a Ana é sempre a Ana. Mude um campo e você tem outra pessoa.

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

![Mude um campo e tenha outra pessoa](../gallery/traits.webp)

Um rosto é um nome, uma versão mais forte dele ou uma mistura. Sem pose, o rosto escolhe uma.

```json
[
  { "id": "ana", "face": "happy" },
  { "id": "ana", "face": { "name": "happy", "intensity": 1.4 } },
  { "id": "ana", "face": { "sad": 0.6, "angry": 0.4 }, "pose": "armsCrossed" }
]
```

## Ela também dirige

- Os balões seguem a ordem de leitura, não cobrem rostos e apontam para a boca.
- A câmera muda de distância a cada quadro, e os primeiros quadros mostram o lugar.
- As pessoas se olham, e ninguém cobre o vizinho.
- `review(story)` diz o que ainda está fraco, como palavras demais ou três planos iguais seguidos.

![Uma página completa: uma noite na cozinha, uma raposa, uma gata e o último biscoito](../gallery/midnight.webp)

## Feita também para modelos de linguagem

Um modelo escreve bem em JSON e desenha mal, então deixe só a primeira parte com ele. Entregue [o guia de escrita](../WRITING.md) e peça uma história. O [JSON Schema](../../schema.json) funciona com saída estruturada, e `validate` explica cada erro de um jeito que o modelo consegue corrigir:

```js
import { validate } from 'tirinha'

validate({ panels: [{ scene: 'kitchn' }] })
// [{ path: 'panels[0].scene', message: '"kitchn" is not a known scene. Did you mean "kitchen"?' }]
```

Um nome errado nunca quebra a página: a tirinha ignora aquele campo e desenha o resto. O Claude escreveu a maioria das histórias de exemplo, cada uma a partir de uma linha.

## É para você?

| Você quer | Use |
| --- | --- |
| Uma página completa, com quadros, balões e gente que atua | tirinha |
| Só um avatar a partir de um nome de usuário, em muitos estilos | [DiceBear](https://www.dicebear.com) |
| Pessoas desenhadas à mão, para montar por conta própria | [Open Peeps](https://www.openpeeps.com) |
| Personagens prontos para um slide ou gráfico | [Comicgen](https://github.com/gramener/comicgen) |

Ela não faz animação, fotos nem retratos de pessoas reais. O projeto é novo: antes da 1.0, uma versão nova pode mudar os desenhos, então fixe a versão que você usa.

## Comunidade

Ideias, perguntas, desenhos e traduções são bem-vindos, em qualquer língua.

- [Como contribuir](../../CONTRIBUTING.md), com a sua primeira pose em quatro passos
- [Próximos passos](../../ROADMAP.md): o que está fraco e onde a ajuda vale mais
- [Discussões](https://github.com/geovanneb/tirinha/discussions) para perguntar e mostrar o que você fez
- [Avise sobre um desenho errado](https://github.com/geovanneb/tirinha/issues/new/choose)
- [Código de conduta](../../CODE_OF_CONDUCT.md) e [segurança](../../SECURITY.md)

Se a tirinha ajudou você a contar uma história, uma estrela ajuda outras pessoas a encontrá-la.

## Licença

[MIT](../../LICENSE). Você pode vender o que desenhar. As fontes têm licenças abertas próprias, veja [fonts](../../fonts/README.md).
