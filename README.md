# AI PIXEL COLLECTION

> 13 个 AI 像素游戏工具与 Agent Skill 的私人索引，按 6 个制作阶段整理。

线上页面：**https://daobee.github.io/AI-Pixel-Collection/**

## 这是什么

一个单页静态站点，用来收藏、备忘我在 AI 像素游戏制作流程里真正会打开的工具。

页面把制作过程拆成 6 个节点：

| 节点 | 做什么 | 收藏数 |
|---|---|---|
| 01 找参考 / REFERENCE | 素材库、灵感、教程、调色板 | 3 |
| 02 生成 / GENERATE | 文生像素、agent 作画、参考图 | 2 |
| 03 修整 / CLEAN | 网格对齐、去噪、调色板量化 | 4 |
| 04 动画 / ANIMATE | 精灵表、动作循环、伪 3D 旋转 | 3 |
| 05 特效与光 / VFX & LIGHT | 粒子、音效、法线贴图、动态打光 | 3 |
| 06 集成 / SHIP | 等距场景、引擎导出、游戏集成 | 2 |

每个工具都标了所属阶段和类型（资源库 / AI 生成 / 修复规整 / 动画 / 特效音效 / 打光 / 场景渲染 / Agent Skill / 浏览器工具 / CLI），可以按阶段筛选，也可以直接搜索。

## 怎么更新

所有内容都在 `index.html` 里的 `TOOLS` 数组：

```js
{
  id:'03',
  name:'Texel Studio',
  cn:'逐像素画师',
  icon:'brush',           // book / star / brush / grid / browser / focus / cube / film / spark / layers / magnet / toolbox / bulb
  steps:[2],              // 1–6，可多个
  types:['AI 生成'],       // 用于类型标签和搜索
  desc:'…',                // 卡片上的一句话
  memo:'…',                // 收藏理由
  feats:['…','…'],         // 关键能力
  lang:'Python', license:'自定义许可', stars:275,
  repo:'https://github.com/…', site:'https://…'
}
```

新增工具时：加一条数据、给它选一个 `icon`、把 `steps` 指到对应阶段；页面会自动更新阶段计数和筛选结果。星数、许可信息请顺手更新页首的「UPDATED」日期。

## 数据说明

- 项目信息来自各仓库 README 与官网，采集日期 **2026-12-07**。
- 许可证按各仓库标注整理；`Texel Studio` 为自定义许可，`Perfect Pixel` 的 MIT 来自 README 徽章，`Pixel-Art Supplies` 为各资源分别授权，`像素坊` 素材为 CC0。商用前请以原项目为准。
