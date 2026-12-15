# 概率论与数理统计（第四版）期末快速复习课程

本仓库包含从 Google Sites 导出的静态互动复习网站（单页应用），涵盖《概率论与数理统计（第四版）》全书 8 章核心内容、互动实验模拟器、公式速查表以及 32 道章节练习题。

## 本地预览

- **直接打开**：双击或在浏览器中直接打开 `index.html` 即可浏览。
- **使用本地静态服务器**（推荐）：
  ```bash
  # Python 3
  python -m http.server 8000
  ```
  然后访问 `http://localhost:8000`。

> 注：页面样式、数学公式与图表渲染依赖在线 CDN（Tailwind CSS、KaTeX、Chart.js），首次打开请保持联网。

## 部署到 GitHub Pages

在 GitHub 仓库中打开 **Settings → Pages**，将 Source 设置为 **Deploy from a branch**，选择 `main` 分支和 `/ (root)` 目录并保存，即可通过 GitHub Pages 在线访问。
