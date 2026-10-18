# Retrom Images

[Retrom](https://github.com/retrom-project/retrom) 的公开实机截图、宣传插画与素材索引，供 README 和项目介绍引用。该仓库独立于应用的构建和运行依赖。

Git 中只保存精选 WebP 展示图及说明；完整 PNG 原图放在对应的 Release 附件中。

## 2026-10-18 · Retrom v0.0.133

实机截图来自演示账号的实际页面：CSS 视口为 2560×1440，设备像素比为 1.5，对应 4K、150% 缩放下的 3840×2160 输出。展示版等比缩小至 1920×1080，保留完整画面。

[查看全部原图](https://github.com/retrom-project/retrom-images/releases/tag/showcase-2026-10-18-v0.0.133) · [素材元信息与 SHA-256](showcase/2026-10-18-v0.0.133/manifest.json)

[![Retrom 首页，展示纯白之夏主视觉、最近玩过和个人收藏](showcase/2026-10-18-v0.0.133/03-home-purewhite.webp)](https://github.com/retrom-project/retrom-images/releases/download/showcase-2026-10-18-v0.0.133/03-home-purewhite.png)

| 场景 | 展示版 | 原图 |
| --- | --- | --- |
| 首页 · 纯白之夏 | [WebP](showcase/2026-10-18-v0.0.133/03-home-purewhite.webp) | [4K PNG](https://github.com/retrom-project/retrom-images/releases/download/showcase-2026-10-18-v0.0.133/03-home-purewhite.png) |
| 首页 · 索尼克 | [WebP](showcase/2026-10-18-v0.0.133/02-home-sonic.webp) | [4K PNG](https://github.com/retrom-project/retrom-images/releases/download/showcase-2026-10-18-v0.0.133/02-home-sonic.png) |
| 游戏库 · 全平台浏览 | [WebP](showcase/2026-10-18-v0.0.133/10-library-overview.webp) | [4K PNG](https://github.com/retrom-project/retrom-images/releases/download/showcase-2026-10-18-v0.0.133/10-library-overview.png) |
| 我的存档 · 多个即时进度 | [WebP](showcase/2026-10-18-v0.0.133/21-saves-sonic.webp) | [4K PNG](https://github.com/retrom-project/retrom-images/releases/download/showcase-2026-10-18-v0.0.133/21-saves-sonic.png) |
| 我的收藏 · 跨平台精选 | [WebP](showcase/2026-10-18-v0.0.133/30-favorites-all.webp) | [4K PNG](https://github.com/retrom-project/retrom-images/releases/download/showcase-2026-10-18-v0.0.133/30-favorites-all.png) |
| 最近游玩 · 时间顺序 | [WebP](showcase/2026-10-18-v0.0.133/40-recent-overview.webp) | [4K PNG](https://github.com/retrom-project/retrom-images/releases/download/showcase-2026-10-18-v0.0.133/40-recent-overview.png) |
| Retrom 宣传插画 | [WebP](showcase/2026-10-18-v0.0.133/retrom-promotion-20261018.webp) | [原尺寸 PNG](https://github.com/retrom-project/retrom-images/releases/download/showcase-2026-10-18-v0.0.133/retrom-promotion-20261018.png) |

Release 还包含其他首页、游戏库、存档、收藏及最近游玩的原图，共 11 张实机截图和 1 张宣传插画。完整文件名、尺寸、体积和摘要见素材索引。

宣传插画由 AI 生成，原尺寸为 1672×941，未使用游戏库的游戏素材；它用于表达平台用途，不是实机界面。[生成提示词](showcase/2026-10-18-v0.0.133/promotion-prompt.txt)随素材保留。

截图用于界面展示。作品兼容性、输入与存档恢复能力以 Retrom 的[验收记录](https://github.com/retrom-project/retrom/blob/master/docs/project-acceptance.md)及配套 runtime 的实际验证范围为准。

## 在 README 中引用

跨仓库引用展示图时，使用固定提交的 raw URL，并将图片链接到 Release 中的原图：

```markdown
[![Retrom 首页](https://raw.githubusercontent.com/retrom-project/retrom-images/<commit>/showcase/2026-10-18-v0.0.133/03-home-purewhite.webp)](https://github.com/retrom-project/retrom-images/releases/download/showcase-2026-10-18-v0.0.133/03-home-purewhite.png)
```

将 `<commit>` 替换为素材提交的完整 SHA。旧版本文档引用的提交和 Release 附件应继续保留。

## 更新素材

1. 按拍摄日期和应用版本建立新的 `showcase/<日期>-<版本>/` 目录，避免覆盖既有批次。
2. 从原图导出精选展示版；不裁切或改写实机界面，不放大低于目标尺寸的图片。当前批次使用 ImageMagick 7.1.1-43、libwebp 1.5.0，命令如下。
3. 更新该批次的 `manifest.json`，记录应用版本、画面来源、拍摄参数、原图与展示图的尺寸、体积和 SHA-256；宣传插画另行标注。
4. 将完整原图和公开索引上传到对应 Release，再更新 Retrom README 的固定提交链接。

```bash
magick original.png -resize '1920x1080>' -strip -quality 88 \
  -define webp:method=6 -define webp:use-sharp-yuv=true preview.webp
```

本仓库仅收录公开展示素材及其说明；原图工作目录和上传暂存目录不进入 Git。
