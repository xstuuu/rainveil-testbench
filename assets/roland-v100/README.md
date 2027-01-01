# 罗兰 (Roland) · v1.00 同人素材包

> **v1.0.4 新抠图替换**：使用用户新提供的全身941×1672、半身519×855、Q版887×1774（消息副本是黑底JPEG，通过T20黑底alpha恢复+反预乘边缘重做透明；原件在`portrait-chibi-v104/originals`）。`portrait.png`=半身，`illustration.webp`=全身，`chibi.png`=Q版。`tools/roland-v104-portrait.py`生成。下方旧版记录仅作历史。

> **v1.0.3 立绘/Q版更新**：用户新提供高分辨率立绘941×1672与Q版887×1774，已替换
> `characters/roland/portrait.png`、`illustration.webp`、`chibi.png`。从边缘连通近白底去底，
> 并清除了臂下封闭的纯白背景孔；脸/衬衫保留，原件在`portrait-chibi-v103/originals`与
> `portrait-chibi-v103/sources.generated.json`；脚本`tools/roland-v103-portrait.py`。
> 下方v1.0.0素材说明保留作历史。

> **v1.0.2 卡面更新**：用户新提供的10张410×310卡图已按顺序替换 `characters/roland/skill-1.png`…`skill-10.png`
> （九张工坊牌依次，然后Furioso）。新原件与sha256在 `card-art-v102/originals` 与
> `card-art-v102/sources.generated.json`；旧v1.0.0原图仍在 `originals/`，可回溯。生成脚本
> `tools/replace_roland_cards_v102.py`。仅JPEG解码→无损PNG，不裁剪/改色。下方15图说明是v1.0.0初版。

本目录与 `public/assets/characters/roland/`、`public/assets/udimo/roland.webp` 收录
v1.00 新增同人角色 **罗兰**（id `roland`）的用户提供素材。**全部素材由用户提供，未使用
AI 生成、重绘或补画**；角色原型为《废墟图书馆》的罗兰 / 漆黑噤默，并非《重返未来：1999》
官方角色或官方美术。

## 原始文件

`originals/<sha256>.jpg` 是与上传附件 **逐字节一致**的 15 个 JPEG 原件（附件存储的对象
名即 sha256）。上传顺序、尺寸、原件与派生文件的对应关系见
[`sources.generated.json`](./sources.generated.json)，也可由
`tools/roland-v100-assets.py` 重新生成。

| 顺序 | 角色 | 内容 |
| --- | --- | --- |
| 1 | `225b1505…` | 罗兰透明底全身立绘 → `characters/roland/portrait.png`、`illustration.webp` |
| 2 | `65868d24…` | 罗兰 Q 版小人 → `characters/roland/chibi.png` |
| 3 | `a9c5bc80…` | 发光王冠云纹徽记 → `udimo/roland.webp`、`roland-v100/udimo-emblem.webp` |
| 4 | `59e31438…` | 限定池封面 → `roland-v100/banner-cover.webp`、`characters/roland/background.jpg`、`characters/roland/banner-cover.webp` |
| 5 | `eb117719…` | 榉树工坊 → `characters/roland/skill-1.png` |
| 6 | `d4eb0b4f…` | 琅琊工坊 → `skill-2.png` |
| 7 | `facdbdf0…` | 老男孩工坊 → `skill-3.png` |
| 8 | `e3f78a4c…` | 阿拉斯工坊 → `skill-4.png` |
| 9 | `3cffb589…` | 墨工坊 → `skill-5.png` |
| 10 | `d5483486…` | 逻辑工作室 → `skill-6.png` |
| 11 | `732f2c6f…` | 杜兰达尔 → `skill-7.png` |
| 12 | `f0e353d9…` | 卡莉斯塔工作室 → `skill-8.png` |
| 13 | `8b91c157…` | 轮盘重工 → `skill-9.png` |
| 14 | `7638020f…` | **Furioso（用户实际提供的至终仪式卡面）** → `skill-10.png` |
| 15 | `2967de84…` | Furioso 增益小图标（手掌与心跳线）→ `characters/roland/furioso-buff.png` |

> 说明：上传顺序中的第 14 张是真实的 **Furioso** 卡面，因此没有生成占位图。
> 原始清单里的部分哈希与本地附件对象名不一致，实际映射以原件 sha256 与逐张看图结果为准。

## 派生规则

- 卡面、封面、立绘、Q 版：仅 JPEG 解码后转存 PNG / WebP，不裁剪、不重绘、不改色。
- 尤提姆徽记与 Furioso 增益图标：保留原像素，把纯黑底按亮度转为 alpha（颜色反预乘），
  这样能像其余透明尤提姆 / 图标一样叠在深色界面上；原始黑底 JPEG 仍在 `originals/`。
- `portrait.png` / `chibi.png` 在转换后另做了**仅边缘连通纯黑背景**的去底：从图片四边
  泛洪填充仅移除与边框连通且通道值≤1的背景，保留被轮廓围住的黑色西装像素；透明化后
  分别为 RGBA PNG，同时重写 `illustration.webp`。原 JPEG 仍逐字节保存在 `originals/`，
  可随时回溯。脚本：`tools/roland-v100-untrim.py`。

## 数据落点

- 角色行 / 档案 / 尤提姆 / 素材记录：`src/data/rolandV100.ts`（运行时合并进各 registry）。
- 十张光芒卡与 Furioso 机制：`src/game/rolandV100.ts`（engine agent 所有）。
- 成长表、共鸣块、全解锁角色名单：`tools/roland-v100-data.mjs` 幂等追加（沿用露西 3086）。
- 非官方声明：档案 `provenance: 'fan'`，每篇单品 / 文化文字末尾写明“同人 / 非官方”；
  角色页页脚、语音空态、衣着陈列、尤提姆条目均有同人标注。
