[English](../../README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · **한국어** · [Türkçe](README.tr.md)

# tirinha

**만화를 JSON으로 쓰면, 그려진 페이지가 나옵니다.**

[![test](https://github.com/geovanneb/tirinha/actions/workflows/test.yml/badge.svg)](https://github.com/geovanneb/tirinha/actions/workflows/test.yml)
[![MIT](https://img.shields.io/badge/license-MIT-ffd23f)](../../LICENSE)
[![Node 18.3+](https://img.shields.io/badge/node-18.3%2B-2a9d8f)](../../package.json)
[![0 dependencies](https://img.shields.io/badge/dependencies-0-ec5032)](../../package.json)

![왼쪽에는 짧은 JSON, 오른쪽에는 그 결과로 그려진 칸. 고양이가 여우에게 마지막 쿠키를 누가 먹었는지 묻고 있다](../gallery/hero.webp)

*Tirinha*는 브라질에서 짧은 연재 만화를 부르는 말입니다. 누가 있고, 어떤 기분이며, 무슨 말을 하는지 쓰면 tirinha가 인물과 장소, 말풍선을 그리고 카메라 거리도 정합니다. 모두 코드로 그리므로 무엇이든 바꾸고 섞을 수 있습니다. 이미지 파일도, 의존성도 없고, 그릴 때 AI를 쓰지 않으며, 같은 JSON은 언제나 같은 페이지가 됩니다. Node와 브라우저에서 동작합니다.

[브라우저에서 써 보기](https://geovanneb.github.io/tirinha/) · [코드에서 사용하기](../API.md) · [모든 필드와 이름](../REFERENCE.md) · [좋은 이야기 쓰기](../WRITING.md) · [기여하기](../../CONTRIBUTING.md)

## 시작하기

Node 18.3 이상이 필요합니다. 다음 명령은 짧은 이야기를 만들고 그립니다.

```sh
npm install github:geovanneb/tirinha
npx tirinha init
npx tirinha render story.json --out page.svg
```

코드에서:

```js
import { readFileSync, writeFileSync } from 'node:fs'
import { render } from 'tirinha'
import { fonts } from 'tirinha/fonts'

const story = JSON.parse(readFileSync('story.json', 'utf8'))
writeFileSync('page.svg', render(story, { style: 'manga', fonts }))
```

웹 페이지에서, 설치 없이:

```html
<script type="module" src="https://cdn.jsdelivr.net/gh/geovanneb/tirinha@v0.1.0/src/element.js"></script>
<tirinha-comic src="story.json" art="manga"></tirinha-comic>
```

위 그림의 이야기는 [examples/cookie.json](../../examples/cookie.json)입니다. [examples/stories](../../examples/stories)에 21개가 더 있습니다.

## 들어 있는 것

- **12가지 그림체**: 잉크와 망가부터 분필, 브라질 목판화까지
- 더 강하게 하거나 섞을 수 있는 **82가지 표정**과 **91가지 포즈**
- **28가지 종족**, 준비된 의상 36벌, 머리 모양 36가지, 원하는 색
- **30곳의 장소**. 대부분 시간대에 따라 빛이 달라집니다
- **5가지 형식**: 페이지, 가로 스트립, 정사각형, 스토리, 웹툰

![한 이야기를 열두 가지 그림체로](../gallery/one-story-many-styles.webp)

<details>
<summary>모든 포즈, 표정, 의상 보기</summary>

![모든 포즈](../gallery/poses.webp)
![모든 표정](../gallery/faces.webp)
![준비된 의상](../gallery/cast.webp)

</details>

## 캐릭터는 데이터입니다

`id`만 있으면 됩니다. 쓰지 않은 부분은 `id`를 바탕으로 늘 똑같이 정해지므로 Ana는 언제나 Ana입니다. 필드 하나만 바꾸면 다른 사람이 됩니다.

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

![필드 하나를 바꾸면 다른 사람이 됩니다](../gallery/traits.webp)

표정은 이름 하나로 쓰거나, 더 강하게 하거나, 섞을 수 있습니다. 포즈를 쓰지 않으면 표정에 맞는 포즈가 선택됩니다.

```json
[
  { "id": "ana", "face": "happy" },
  { "id": "ana", "face": { "name": "happy", "intensity": 1.4 } },
  { "id": "ana", "face": { "sad": 0.6, "angry": 0.4 }, "pose": "armsCrossed" }
]
```

## 연출도 합니다

- 말풍선은 읽는 순서를 따르고, 얼굴을 가리지 않으며, 꼬리는 입을 향합니다.
- 칸마다 카메라 거리가 바뀌고, 앞쪽 칸에서 장소를 보여 줍니다.
- 인물은 서로 바라보고, 옆 사람을 가리지 않습니다.
- `review(story)`는 글이 너무 많거나 같은 구도가 세 번 이어지는 등 약한 부분을 알려 줍니다.

![완성된 한 페이지: 밤의 부엌, 여우와 고양이, 그리고 마지막 쿠키](../gallery/midnight.webp)

## 언어 모델과도 잘 맞습니다

언어 모델은 JSON은 잘 쓰지만 그림은 서툽니다. 그러니 쓰는 일만 맡기세요. [글쓰기 안내서](../WRITING.md)를 주고 이야기를 부탁하면 됩니다. [JSON Schema](../../schema.json)는 구조화된 출력에 쓸 수 있고, `validate`는 모델이 고칠 수 있도록 실수를 하나씩 설명합니다.

```js
import { validate } from 'tirinha'

validate({ panels: [{ scene: 'kitchn' }] })
// [{ path: 'panels[0].scene', message: '"kitchn" is not a known scene. Did you mean "kitchen"?' }]
```

이름이 틀려도 페이지는 깨지지 않습니다. tirinha는 그 부분만 빼고 나머지를 그립니다. 예제 이야기 대부분은 Claude가 한 줄짜리 요청을 받아 썼습니다.

## 나에게 맞을까요?

| 원하는 것 | 추천 |
| --- | --- |
| 칸, 말풍선, 연기하는 인물이 있는 완성된 페이지 | tirinha |
| 사용자 이름으로 만드는 여러 스타일의 아바타만 | [DiceBear](https://www.dicebear.com) |
| 직접 조합할 수 있는 손그림 인물 | [Open Peeps](https://www.openpeeps.com) |
| 슬라이드나 차트에 넣을 준비된 캐릭터 | [Comicgen](https://github.com/gramener/comicgen) |

애니메이션, 사진, 실존 인물의 초상은 지원하지 않습니다. 아직 새로운 프로젝트라 1.0 전에는 새 버전에서 그림이 달라질 수 있으니, 사용하는 버전을 고정하세요.

## 커뮤니티

아이디어, 질문, 그림, 번역을 환영합니다. 어떤 언어로 써도 좋습니다.

- [기여 방법](../../CONTRIBUTING.md): 네 단계로 만드는 첫 포즈
- [로드맵](../../ROADMAP.md): 아직 약한 부분과 도움이 가장 필요한 곳
- [토론](https://github.com/geovanneb/tirinha/discussions): 질문하거나 작품을 보여 주세요
- [잘못 그려진 그림 알리기](https://github.com/geovanneb/tirinha/issues/new/choose)
- [행동 강령](../../CODE_OF_CONDUCT.md)과 [보안](../../SECURITY.md)

tirinha가 이야기를 만드는 데 도움이 되었다면, 별 하나가 다른 사람들이 찾는 데 큰 힘이 됩니다.

## 라이선스

[MIT](../../LICENSE)입니다. 그린 작품은 판매할 수 있습니다. 글꼴에는 각각의 오픈 라이선스가 있습니다. [fonts](../../fonts/README.md)를 참고하세요.
