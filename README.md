# lin's blog

基于 **Hugo + Stack (v4)** 搭建的个人技术博客（域名：`https://linz.ink/`，仓库：`zhang98722/linz.ink`）。

## 目录结构

- `config/_default/`：站点基础配置、主题参数、菜单与代码高亮配置
- `content/post/`：技术文章（推荐每篇建一个目录 `slug/index.md`，图片放同目录）
- `content/categories/`：分类定义与徽章配色
- `content/page/`：归档、搜索、友链、关于等独立页面
- `layouts/partials/head/custom.html`：百度统计脚本（仅生产环境注入）
- `static/CNAME` & `static/favicon.ico`：自定义域名与站点图标
- `.github/workflows/deploy.yml`：GitHub Actions 自动构建与 GitHub Pages 部署工作流

## 本地预览

需要本地安装 **Go** 与 **Hugo Extended**（macOS 可通过 `brew install hugo` 安装）：

```bash
hugo server -D
```

## 部署到 GitHub Pages（`zhang98722/linz.ink`）

1. 在 GitHub 仓库 `zhang98722/linz.ink` 的 **Settings → Pages → Build and deployment** 中将 **Source** 设为 **GitHub Actions**（保留 Custom domain 为 `linz.ink`）
2. 推送本地代码到 `master` 分支即可自动触发构建发布
