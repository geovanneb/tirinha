[English](../../README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · **简体中文** · [한국어](README.ko.md) · [Türkçe](README.tr.md)

# tirinha

**用 JSON 写漫画，得到画好的一页。**

[![test](https://github.com/geovanneb/tirinha/actions/workflows/test.yml/badge.svg)](https://github.com/geovanneb/tirinha/actions/workflows/test.yml)
[![MIT](https://img.shields.io/badge/license-MIT-ffd23f)](../../LICENSE)
[![Node 18.3+](https://img.shields.io/badge/node-18.3%2B-2a9d8f)](../../package.json)
[![0 dependencies](https://img.shields.io/badge/dependencies-0-ec5032)](../../package.json)

![左边是一小段 JSON，右边是它画出的画格：猫问狐狸，是谁吃了最后一块饼干](../gallery/hero.webp)

*Tirinha* 在巴西葡萄牙语里是“连环漫画”的意思。你只需写出谁在场、心情如何、说了什么，tirinha 就会画出人物、场景和对话气泡，并安排镜头。所有内容都由代码绘制，因此都可以修改和组合：没有图片文件，没有依赖，绘制时不使用 AI，同样的 JSON 总是得到同样的页面。可在 Node 和浏览器中运行。

[在浏览器中试用](https://geovanneb.github.io/tirinha/) · [在代码中使用](../API.md) · [所有字段和名称](../REFERENCE.md) · [写一个好故事](../WRITING.md) · [参与贡献](../../CONTRIBUTING.md)

## 开始使用

需要 Node 18.3 或更高版本。下面的命令会创建一个小故事并把它画出来：

```sh
npm install github:geovanneb/tirinha
npx tirinha init
npx tirinha render story.json --out page.svg
```

在代码中：

```js
import { readFileSync, writeFileSync } from 'node:fs'
import { render } from 'tirinha'
import { fonts } from 'tirinha/fonts'

const story = JSON.parse(readFileSync('story.json', 'utf8'))
writeFileSync('page.svg', render(story, { style: 'manga', fonts }))
```

在网页中，无需安装：

```html
<script type="module" src="https://cdn.jsdelivr.net/gh/geovanneb/tirinha@v0.1.0/src/element.js"></script>
<tirinha-comic src="story.json" art="manga"></tirinha-comic>
```

上图的故事是 [examples/cookie.json](../../examples/cookie.json)。[examples/stories](../../examples/stories) 里还有 21 个。

## 包含哪些内容

- **12 种画风**，从墨线、日漫到粉笔画和巴西木刻
- **82 种表情**，可以加强或混合；还有 **91 种姿势**
- **28 种角色种类**、36 套现成装扮、36 种发型，颜色任选
- **30 个场景**，其中大多数的光线会随时间变化
- **5 种版式**：整页、横条、方形、竖屏故事和条漫

![同一个故事的十二种画风](../gallery/one-story-many-styles.webp)

<details>
<summary>查看所有姿势、表情和装扮</summary>

![所有姿势](../gallery/poses.webp)
![所有表情](../gallery/faces.webp)
![现成装扮](../gallery/cast.webp)

</details>

## 角色就是数据

只有 `id` 是必填的。没写的部分由 tirinha 根据 `id` 决定，而且每次都一样，所以 Ana 永远是 Ana。改一个字段，就是另一个人。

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

![改一个字段，就是另一个人](../gallery/traits.webp)

表情可以是一个名称、更强烈的版本，或几种表情的混合。不写姿势时，会按表情自动选择。

```json
[
  { "id": "ana", "face": "happy" },
  { "id": "ana", "face": { "name": "happy", "intensity": 1.4 } },
  { "id": "ana", "face": { "sad": 0.6, "angry": 0.4 }, "pose": "armsCrossed" }
]
```

## 它还会分镜

- 气泡按阅读顺序排列，不遮挡脸，尾巴指向嘴。
- 镜头远近随画格变化，开头的画格会交代场景。
- 人物会看向彼此，不会挡住旁边的人。
- `review(story)` 会指出薄弱之处，例如字数太多，或连续三个相同的景别。

![完整的一页：夜晚的厨房、狐狸、猫和最后一块饼干](../gallery/midnight.webp)

## 同样适合语言模型

语言模型擅长写 JSON，却不擅长画画，所以只让它做前一半。把[写作指南](../WRITING.md)交给它，再请它写一个故事。[JSON Schema](../../schema.json) 可用于结构化输出，`validate` 会说明每个错误，方便模型自行修正：

```js
import { validate } from 'tirinha'

validate({ panels: [{ scene: 'kitchn' }] })
// [{ path: 'panels[0].scene', message: '"kitchn" is not a known scene. Did you mean "kitchen"?' }]
```

写错名称不会毁掉页面：tirinha 会跳过它，画出其余部分。大部分示例故事由 Claude 根据一句话写成。

## 它适合你吗？

| 你想要 | 使用 |
| --- | --- |
| 有画格、气泡和人物表演的完整页面 | tirinha |
| 只要根据用户名生成多种风格的头像 | [DiceBear](https://www.dicebear.com) |
| 手绘人物，自己组合 | [Open Peeps](https://www.openpeeps.com) |
| 用于幻灯片或图表的现成角色 | [Comicgen](https://github.com/gramener/comicgen) |

它不支持动画、照片，也不画真实人物的肖像。项目还很新：在 1.0 之前，新版本可能会改变画面，请固定你使用的版本。

## 社区

欢迎各种想法、问题、画作和翻译，使用任何语言都可以。

- [如何参与](../../CONTRIBUTING.md)：四步完成你的第一个姿势
- [路线图](../../ROADMAP.md)：哪些地方还薄弱，哪里最需要帮助
- [讨论区](https://github.com/geovanneb/tirinha/discussions)：提问，或展示你的作品
- [报告画错的地方](https://github.com/geovanneb/tirinha/issues/new/choose)
- [行为准则](../../CODE_OF_CONDUCT.md)和[安全](../../SECURITY.md)

如果 tirinha 帮你讲了一个故事，点一颗星可以让更多人发现它。

## 许可证

[MIT](../../LICENSE)。你可以出售自己画的作品。字体有各自的开放许可证，见 [fonts](../../fonts/README.md)。
