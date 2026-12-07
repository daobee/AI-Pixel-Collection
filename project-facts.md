# 项目事实卡 · AI Pixel Collection

> 采集时间：2026-12-07。数据来源：GitHub API（README / 仓库元数据）与各项目官网。
> 星数为采集时快照；页面上如显示星数，标注「更新于 2026-12-07」。

## 一、13 个收藏项

| # | 名称 | 类型 | 一句话 | 制作节点 | 语言/许可/星 | 链接 |
|---|---|---|---|---|---|---|
| 1 | Pixel-Art Supplies | 资源库 | 免费像素资源批发部：位图字体、图像字体、教程、支持像素艺术的引擎清单 | 01 参考 | — / 各资源分别授权 / 51 | github.com/tajmone/pixel-art-supplies |
| 2 | Pixel Atlas · 像素星图 | 资源库 | 140 万张 16×16 精灵铺在一张可缩放星图上，按颜色检索；另有可玩游戏、工坊与 20 个社区工具 | 01 参考 | TypeScript / MPL-2.0 / 42 | github.com/polang233/pixel-atlas · pixelatlas.org |
| 3 | Texel Studio | AI 生成 | 不是扩散模型：AI agent 用笔刷逐像素作画，可对话修改、导出 autotile | 02 生成 | Python / 自定义 / 275 | github.com/EYamanS/texel-studio · texel.studio |
| 4 | Proper Pixel Art | 修复规整 | 把生成模型产出的「伪像素图」恢复成真分辨率像素资产，支持视频与 GIF | 03 修整 | Python / MIT / 618 | github.com/KennethJAllen/proper-pixel-art |
| 5 | unfake.js | 修复规整 | 浏览器里修 AI 像素图：智能比例检测、内容感知降采样、网格吸附，另带矢量化 | 03 修整 | JavaScript / MIT / 1009 | github.com/jenissimo/unfake.js |
| 6 | Perfect Pixel | 修复规整 | 自动检测网格，把 AI 像素图对齐到完美网格；OpenCV 与纯 NumPy 双后端 | 03 修整 | Python / MIT / 2405 | github.com/theamusing/perfectPixel |
| 7 | Pixel Iso Render | 场景渲染 | 用代码按 2:1 等距规则画像素场景：30° 俯视、统一光照、1px 描边 | 06 集成 | Python / MIT / 8 | github.com/taiji1985/pixel-iso-render |
| 8 | Agent Sprite Forge | 动画 · Agent Skill | 一张主图 → 一整套带关键帧、循环、计时的动作精灵表，导出 Godot / Aseprite / Web | 04 动画 | Python / MIT / 6579 | github.com/0x0funky/agent-sprite-forge |
| 9 | Anormal VFX Pix | 特效 · 音效 | 白模四层可组合像素特效引擎 + AI 文生特效 + 程序化音效 + Minecraft 导出 | 05 特效/光 | JavaScript / MIT / 137 | github.com/AlanUncommon/anormal-vfx-pix |
| 10 | sprite-stacking | 动画 · 伪 3D | 四视图合成可旋转的伪 3D 像素精灵，体素雕刻 → 切片 → 逐层渲染 | 04 动画 | HTML/Python / MIT / 1677 | github.com/danielwh2/sprite-stacking |
| 11 | Sprite Fusion Pixel Snapper | 修复规整 | 把像素吸附到完美网格并严格量化调色板；Rust CLI、在线版、桌面版 | 03 修整 | Rust / MIT / 3656 | github.com/Hugo-Dz/spritefusion-pixel-snapper · spritefusion.com/pixel-snapper |
| 12 | 像素坊 Pixfang | 资源 + 工具集 | 免费在线像素工具合集：140 万 CC0 素材、生图、动画、245 特效、274 音效、打光、可玩游戏与 SKILL 包 | 01/02/04/05/06 | 网站 / 素材 CC0 / — | pixfang.online |
| 13 | Pixel Art Lighter | 打光 | 像素图一键生成法线贴图与光照遮罩，支持手绘修正并导出到 Godot 4 | 05 特效/光 | 网站·开源 / MIT / — | moonfell-rpg.com/pixel-lighter-desktop |

## 二、页面分类体系

### 制作流水线（6 个节点）

1. **01 找参考 / REFERENCE** — 素材库、灵感、教程、调色板。决定画什么、长什么样。
2. **02 生成 / GENERATE** — 文生像素、agent 作画、参考图。产出第一版素材。
3. **03 修整 / CLEAN** — 网格对齐、去噪、调色板量化、矢量化。把「像像素」变成「真像素」。
4. **04 动画 / ANIMATE** — 精灵表、动作循环、伪 3D 旋转。让素材动起来。
5. **05 特效与光 / VFX & LIGHT** — 粒子特效、音效、法线贴图、动态打光。给场景加生命力。
6. **06 集成 / SHIP** — 等距场景搭建、引擎导出、游戏集成。把资产送进游戏。

### 类型标签

资源库 / AI 生成 / 修复规整 / 动画 / 特效音效 / 打光 / 场景渲染 / Agent Skill / 浏览器工具 / CLI

## 三、每个项目的备忘要点（收藏理由）

1. **Pixel-Art Supplies** — 老派但扎实的资源仓库，BMF 字体包（1132 个）是别处少见的；适合做复古 UI 时翻字体。
2. **Pixel Atlas** — 找参考的第一站。1.4M 张 CC0 精灵按颜色铺成星图，中文搜索可用；工坊可拿任意精灵试技法。
3. **Texel Studio** — 目前最接近「AI 当像素画师」的思路：工具调用而非扩散，输出调色板受控、边缘干净。
4. **Proper Pixel Art** — 修复链路里的重武器，能处理视频/GIF；适合把模型输出批量救回来。
5. **unfake.js** — 浏览器即开即用，无需装环境；同时能矢量化，适合做 UI 图标。
6. **Perfect Pixel** — 算法轻、pip 可装、有 ComfyUI 节点；适合塞进生成流水线。
7. **Pixel Iso Render** — 不生成美术，生成「透视正确的底稿」；等距地图打样很快。
8. **Agent Sprite Forge** — 收藏里星最多、完成度最高的 Agent Skill；从单张主图到完整动作集。
9. **Anormal VFX Pix** — 特效领域的异类：白模四层 + 节点编排 + AI 生成 + 音效一条龙，还能导出 Minecraft。
10. **sprite-stacking** — 把四视图变成可旋转资产，思路简单效果惊艳；适合做道具/载具。
11. **Pixel Snapper** — 最顺手的「一键真像素」工具，Rust CLI 可批处理，保留抖动细节。
12. **像素坊** — 中文用户的一站式工作台，素材/特效/音效/打光/生图全在网页里；SKILL 包可直接进 Codex。
13. **Pixel Art Lighter** — 打光环节的专用工具，法线贴图 + 光照遮罩导出 Godot；单文件离线可用。

## 四、事实核验备注

- Texel Studio 的许可证在 GitHub API 显示为 `NOASSERTION`，README 未给出标准 SPDX 名称；页面只写「自定义许可」，不臆断。
- Perfect Pixel 的 GitHub API `license` 为空，但 README 徽章标注 MIT；页面写「MIT（README 标注）」。
- Pixel-Art Supplies 仓库本身没有统一许可证，资源分别授权；页面写「各资源分别授权」。
- 像素坊的素材为 CC0；站内工具与 SKILL 包许可情况以其页面说明为准，页面不替它下结论。
- 星数为 2026-12-07 快照，会变化；页面上统一标注日期。
