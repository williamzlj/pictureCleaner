# Picture Cleaner · 图片去底灰

English | [简体中文](#简体中文)

A single-file, offline tool that turns phone photos of paper into clean scans. It whitens the paper with a locally adaptive threshold while keeping red pen corrections and blue pen marks in their original colors, then lets you straighten, crop, erase, annotate and export to images or a multi-page PDF.

**Live demo:** <https://williamzlj.github.io/pictureCleaner/> · **Download:** [latest release](https://github.com/williamzlj/pictureCleaner/releases/latest) · **Blog intro:** [picture-cleaner-intro.html](picture-cleaner-intro.html)

## Why

A phone camera meters for the whole scene, so a white sheet comes out gray, one side darker than the other, with shadows and curled corners. Raising contrast in a photo app brightens the page but muddies the strokes and shifts colored ink. Picture Cleaner computes a threshold per pixel from its local window, so paper is pushed to pure white, text stays solid black, and colored ink is detected separately (HSV saturation) and left untouched.

## Features

- **Local background removal** — Sauvola-style local threshold; adjustable strength; three soft-edge levels to avoid hard jaggies.
- **Colored ink preserved** — HSV saturation plus a color-difference threshold; lower it to keep pale red / pale blue, raise it to keep only strong marks.
- **Perspective correction & crop** — automatic sheet-corner detection, manual corner picking, free crop, 90° rotation, A4 / B5 paper ratios.
- **Erase / blur / ink / text** — white brush erase, blur brush, 5-color ink pen, draggable text labels with adjustable font size, all in one undo stack.
- **Folders, documents, images** — two-level folder tree plus documents; every image keeps its own parameters and strokes; sort by name, reverse order, delete single images.
- **WYSIWYG preview** — parameters, strokes and labels are stored relative to image width, so the ~1400 px preview, the full-resolution export and the PDF output all match.
- **Export** — current image, all images, or merge selected pages into one multi-page PDF; on mobile the PDF can go straight to the system share sheet.
- **Desktop and mobile builds** — two standalone HTML files sharing one code base. Mobile gets a full-screen canvas, settings in a drawer and bottom action bar.
- **Private by design** — no upload endpoint. Everything is decoded, processed and encoded in the browser; archives live in local IndexedDB.

## Requirements

| Item | Requirement |
|---|---|
| Browser | Chrome / Edge / Safari / Firefox, recent versions |
| Runtime | None — pure HTML / CSS / JavaScript |
| Network | Not required after the page is downloaded |

## Quick start

1. Open <https://williamzlj.github.io/pictureCleaner/> and pick **Desktop** or **Mobile**, or download `picture-cleaner-desktop.html` / `picture-cleaner-mobile.html` from the [latest release](https://github.com/williamzlj/pictureCleaner/releases/latest).
2. Click **选择图片 / 选择文件夹**, or paste an image from the clipboard (Ctrl+V).
3. Adjust **强度** (strength) and **色彩差异阈值** (color threshold) until the page is white and the ink you care about is kept.
4. Optional: use 局部涂抹 (erase / blur / ink / text) to remove names or add notes.
5. Click **导出当前**, **导出全部**, or **PDF分享**.

## Parameters

| Parameter | What it does | Default | Tuning |
|---|---|---|---|
| 强度 / Strength | Size of the local window used to judge brightness | 16 | Larger for very large characters or wrinkled paper |
| 色彩差异阈值 / Color threshold | How strongly colored ink must differ to be kept | 16 | Lower keeps pale ink, higher removes residual color noise |
| 边缘柔化 / Soft edge | Transition band around thresholded strokes | 弱 / weak | Off for a sharper "scanned" look |
| 对比增强 / Contrast boost | Piecewise mapping of dark tones | Off | On when the photo is bright and text looks thin |
| 自动白平衡 / Auto white balance | Estimates the paper's color temperature | On | Turn off to keep an originally warm/cream paper |

## Usage notes

- Each document keeps its own image order and each image keeps its own parameters — the same photo can be tuned twice without interference.
- Strokes and labels are stored as normalized coordinates, so they survive resolution changes and stay aligned in the export.
- Archives are stored in IndexedDB per browser. Export anything important; clearing site data removes the library.

## Development

The published HTML files are built from `src/`:

```
cd build
node build.mjs          # production build (obfuscated)
node build.mjs --dev    # readable build
```

Output (written to `dist/`): `picture-cleaner-desktop.html`, `picture-cleaner-mobile.html`.

| Path | Purpose |
|---|---|
| `src/core/cleaner-core.js` | Image algorithms (threshold, white balance, retouch rendering, labels, perspective) |
| `src/core/store.js` | IndexedDB layer (folders / documents / images) |
| `src/shared/app.js` | Shared UI logic used by both builds |
| `src/desktop/` | Desktop shell (template + styles) |
| `src/mobile/` | Mobile shell (template + styles + mobile-only UI glue) |
| `build/build.mjs` | Inlines everything into the single-file builds |

## FAQ

**Do I need to install anything?**
No. The published page is the tool, and the downloaded HTML file runs locally with no dependencies.

**Are images uploaded?**
No. There is no network call for processing; the page is fully client-side.

**Why does export differ from the preview?**
It should not — both use the same normalized parameters at different resolutions. If something looks off, check that you exported after the preview finished re-rendering.

**Pale ink disappears — what should I change?**
Lower 色彩差异阈值 (color threshold). Raising it keeps only strongly colored marks.

**Is it suitable for magazines or color pages?**
Not really. The tool targets black-text-on-paper documents; color pages and spread scans do not turn out well.

## License

[MIT](LICENSE)

---

<a id="简体中文"></a>
## 简体中文

一个单文件、可离线运行的图片去底灰工具：把手机拍的试卷、练习册洗成干净的白底扫描件，同时保留红笔批改、蓝笔圈画的原色，并支持透视校正、涂抹遮盖、文字标注与多页 PDF 导出。

**在线使用：** <https://williamzlj.github.io/pictureCleaner/> · **下载：** [最新版本](https://github.com/williamzlj/pictureCleaner/releases/latest) · **产品介绍页：** [picture-cleaner-intro.html](picture-cleaner-intro.html)

## 解决什么问题

手机拍照时相机会按整个画面测光，一张白纸往往被压成灰色，还会一边亮一边暗、带阴影和卷边。在相册里拉高对比度能让纸变亮，但字会跟着糊，彩色笔迹也会偏色。这个工具对每个像素按它周围一小块区域的均值和波动算一个局部阈值：该白的地方白到底，字仍然是实心黑，彩色笔迹再用 HSV 饱和度单独判定保留。

## 功能特性

- **局部去底灰**：Sauvola 思路的局部阈值，强度可调；边缘柔化三档，避免笔画出现硬锯齿。
- **保留彩色笔迹**：HSV 饱和度 + 色彩差异阈值，调小连浅红浅蓝都留下，调大只保留浓色。
- **透视校正与裁切**：自动检测纸张四角，也可手动拖点；自由裁切、90° 旋转、A4 / B5 纸张比例。
- **擦除 / 模糊 / 画笔 / 文字**：白色擦除盖掉人名手印，模糊处理二维码，5 色画笔圈重点，文字标签可拖动、改字、调字号，全部走同一个撤销栈。
- **文件夹 / 文档 / 图片**：两层文件夹加文档归档，每张图单独记参数与笔画；支持按文件名排序、整体反转、删除单张。
- **预览即所得**：参数、笔画、文字都按图宽比例存储，约 1400px 的预览、全分辨率导出与 PDF 输出保持一致。
- **导出与分享**：导出当前、导出全部，或勾选若干张合并成多页 PDF；手机端可直接调用系统分享。
- **电脑版 + 手机版**：两个独立单文件、共用一份逻辑。手机端画布占满屏幕，参数收进抽屉，动作按钮放在底部。
- **数据不出本机**：没有上传接口，解码、处理、导出全部在浏览器内完成；归档存在浏览器本地 IndexedDB。

## 环境要求

| 项目 | 要求 |
|---|---|
| 浏览器 | Chrome / Edge / Safari / Firefox 近两年版本 |
| 运行时 | 无——纯 HTML / CSS / JavaScript |
| 网络 | 下载到本地后不需要联网 |

## 快速开始

1. 打开 <https://williamzlj.github.io/pictureCleaner/>，点「电脑版」或「手机版」；也可以从[最新版本](https://github.com/williamzlj/pictureCleaner/releases/latest)下载 `picture-cleaner-desktop.html` / `picture-cleaner-mobile.html`。
2. 点「选择图片」「选择文件夹」，或直接 Ctrl+V 粘贴剪贴板里的截图。
3. 调「强度」与「色彩差异阈值」，直到纸面变白、想保留的笔迹还在。
4. 需要时用「局部涂抹」：图像擦除 / 图像模糊 / 画笔涂鸦 / 文字标签。
5. 点「导出当前」「导出全部」或「PDF分享」。

## 参数说明

| 参数 | 作用 | 默认 | 调整建议 |
|---|---|---|---|
| 强度 | 判断亮暗时看周围多大一片区域 | 16 | 字特别大或纸特别皱时调大 |
| 色彩差异阈值 | 彩色笔迹保留到什么程度 | 16 | 调小保留浅色笔迹，调大去掉残留彩色噪点 |
| 边缘柔化 | 阈值边缘的过渡带宽度 | 弱 | 想要更锐的扫描感可以关掉 |
| 对比增强 | 暗部分段映射，让字更实 | 关 | 拍照偏亮、字发虚时打开 |
| 自动白平衡 | 按纸面估算色温，去掉台灯的偏黄 | 开 | 想保留米黄色纸感时可以关 |

## 使用说明

- 每个文档有自己的图片顺序，每张图有自己的参数与笔画，互不影响。
- 笔画与文字用归一化坐标存储，换分辨率、导出、生成 PDF 都不会错位。
- 归档存在浏览器 IndexedDB 里（按浏览器隔离）。重要资料请导出保存，清除站点数据会清空文库。

## 开发

发布用的两个 HTML 由 `src/` 构建产出：

```
cd build
node build.mjs          # 发布版（中度混淆）
node build.mjs --dev    # 可读版本
```

产物（写到 `dist/`）：`picture-cleaner-desktop.html`、`picture-cleaner-mobile.html`。

| 路径 | 作用 |
|---|---|
| `src/core/cleaner-core.js` | 图像算法（阈值、白平衡、笔画与文字渲染、透视校正） |
| `src/core/store.js` | IndexedDB 数据层（文件夹 / 文档 / 图片） |
| `src/shared/app.js` | 桌面与手机共用的界面逻辑 |
| `src/desktop/` | 桌面壳（模板 + 样式） |
| `src/mobile/` | 手机壳（模板 + 样式 + 手机端专用交互） |
| `build/build.mjs` | 把各部分内联成单文件 |

## 常见问题

**需要安装吗？**
不需要。在线页面就是完整工具；下载的 HTML 文件本地双击即可打开，无任何依赖。

**图片会上传吗？**
不会，处理过程没有任何网络请求，全部在浏览器内完成。

**为什么导出和预览不一样？**
不应出现。两者用同一套按图宽比例存储的参数，只是分辨率不同。如果确有差异，请确认导出时预览已刷新完成。

**浅色笔迹被洗掉了怎么办？**
调小「色彩差异阈值」。值越大越只保留浓色笔迹。

**适合处理杂志或彩色书页吗？**
不适合。这个工具针对的是白纸黑字的文档，彩色书页与跨页扫描效果并不理想。

## 许可证

[MIT](LICENSE)
