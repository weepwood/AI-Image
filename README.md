# AI-Image

用于长期保存和展示 AI 生成图片、提示词、元数据与创作版本的公开归档库。

## 管理方案

- **一张图一个作品目录**：图片、提示词与元数据放在同一路径，避免后期对应关系丢失。
- **一次创作一个 PR**：每次新增或修订作品都从 `main` 创建独立分支，通过 Pull Request 留下完整历史。
- **不覆盖旧版本**：重新生成时新增 `v2`、`v3` 目录或新的作品 ID，不直接替换已经归档的结果。
- **展示图与源图分层**：网页优先加载 `preview.webp`；条件允许时同时保存高分辨率 `image.png` 或 `image.webp`。
- **统一索引**：`docs/data/gallery.json` 是图库数据源，静态页面无需数据库或构建工具。

## 目录结构

```text
docs/
├─ index.html
├─ data/
│  └─ gallery.json
└─ artworks/
   └─ YYYY/MM/DD/<slug>/
      ├─ image.webp      # 归档图；可替换为 PNG
      ├─ preview.webp    # 网页预览图
      ├─ prompt.md       # 原始提示词、实际提示词与修正说明
      └─ metadata.json   # 尺寸、模型、标签、哈希与版本信息
```

## 每次新增图片的 PR 流程

1. 从最新 `main` 创建分支：`artwork/YYYYMMDD-<slug>`。
2. 新建 `docs/artworks/YYYY/MM/DD/<slug>/`。
3. 写入归档图、预览图、`prompt.md` 和 `metadata.json`。
4. 在 `docs/data/gallery.json` 的 `items` 开头增加记录。
5. 创建 PR，核对图片、提示词、标签、路径和展示效果后合并。

PR 标题建议使用：

```text
artwork: add <作品名称>
```

## 在线展示

仓库包含零构建依赖的静态图库。合并初始化 PR 后，在 GitHub 仓库中进入：

`Settings → Pages → Build and deployment → Deploy from a branch`

选择 `main` 分支与 `/docs` 目录。以后合并作品 PR 后，页面会自动更新。

## 容量策略

- 图库页面只加载 WebP 预览图，避免原图拖慢访问。
- 作品量较小时，归档图直接保存在 Git 中，便于追踪。
- 当归档图达到数 GB 时，将高分辨率源图迁移到 GitHub Releases 或对象存储；仓库继续保存预览图、提示词、元数据和下载地址。
- 不建议把 Git LFS 作为 GitHub Pages 图片展示层，长期展示和部署体验不够稳定。

## 当前连接器限制

本次由 ChatGPT 的 GitHub 连接器创建 PR。连接器不能直接上传本地 1.6 MB PNG 文件，因此首个作品提交的是 256×256 WebP 展示副本，同时在元数据中保留生成源尺寸 1254×1254。通过本地 Git、GitHub 网页或支持文件参数的自动化上传时，应优先保存完整分辨率源图。
