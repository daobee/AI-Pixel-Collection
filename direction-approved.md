# 方向确认 · AI Pixel Collection

## 展示了什么

2026-12-07，展示三版完整初稿（每版含首屏 / 整页 / 375 宽截图）：

| 版本 | 来源 | 骨架 | 截图 |
|---|---|---|---|
| dir-1 | Aseprite 官网 | 深色应用工作台：图标栏 + 像素画布 + 帧条流程 | `design-demos/dir-1-hero.png`、`dir-1-full.png`、`dir-1-m.png` |
| dir-2 | Susan Kare · 1-bit | 浅色纸本索引：超大 pixel 字标 + 双栏编号条目 + 印章式阶段 | `design-demos/dir-2-hero.png`、`dir-2-full.png`、`dir-2-m.png` |
| dir-3 | 港式霓虹招牌 × 像素夜市 | 黄昏夜市：6 块竖招 = 6 阶段，13 个摊位 = 13 工具 | `design-demos/dir-3-hero.png`、`dir-3-full.png`、`dir-3-m.png` |

另附六格缩略图 `design-demos/thumbs.png`，含三个备选：等距像素城、PICO-8 卡带墙、横版关卡。

## 用户选择（原话）

> 使用单色索引风格，项目名称用AI PIXEL COLLECTION

## 落地决定

- 采用 **dir-2 / 单色索引** 作为最终站点，落到根目录 `index.html`，用于 GitHub Pages。
- 站名从初稿的「PIXEL INDEX」改为 **AI PIXEL COLLECTION**；索引/纸本的结构与视觉不变。
- 保留 13 个工具、6 个制作节点、阶段与类型筛选、搜索、收藏卡详情。
- 视觉基调：纸白 `#F2EEE2` + 墨黑 `#161513` + 朱红 `#B3261A`；Press Start 2P / Silkscreen / Noto Serif SC / Noto Sans SC。

## 最终落地

- 生产文件：根目录 `index.html`（单文件，无构建步骤）
- 线上地址：https://daobee.github.io/AI-Pixel-Collection/
- 部署：GitHub Pages，main 分支 / 根目录，`.nojekyll` 已就位；2026-12-07 部署成功
- 验证截图：`design-demos/live-hero.png`、`design-demos/live-m.png`

## 记录

- 用户这句偏好已写入本机品味档案（`learn.py`，topics: collection/index/pixel-art/color/direction）。
- 未选择：dir-1 深色工作台、dir-3 像素夜市；两者保留在 `design-demos/` 作为版本历史。
