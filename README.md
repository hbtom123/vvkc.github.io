# vvkc.com · 创新空间

「创新空间」静态站点源码，通过 GitHub Pages 发布，绑定自定义域名 **vvkc.com**。

- 线上地址：https://vvkc.com/
- 仓库：https://github.com/hbtom123/vvkc.github.io

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `index.html` | 首页。单文件，CSS / JS / SVG 图标全部内联，不依赖任何外部 CDN |
| `404.html` | 自定义 404 页面（GitHub Pages 会自动使用） |
| `favicon.svg` | 站点图标 |
| `robots.txt` | 搜索引擎抓取规则 |
| `sitemap.xml` | 站点地图 |
| `CNAME` | 自定义域名配置，**不要删除或修改** |
| `game.html` | 水果切割小游戏页面（2025-02 制作，2026-12-21 恢复入口） |
| `scripts/` | 小游戏资源：`game.js`、`pusound.ogg`、`Tribute.m4a` |

## 如何更新

1. 修改对应文件（通常是 `index.html`），提交到 `main` 分支；
2. GitHub Pages 自动重新发布，通常 1 分钟内生效；
3. 若更换域名，需要同步修改：`CNAME`、`index.html` 中的 `canonical` / `og:url`、`robots.txt` 中的 `Sitemap`、`sitemap.xml` 中的 `loc`。

## 维护记录

- **2026-12-21** 全面体检与修复：
  - 重写 `index.html`：移除对 cdnjs 上 Font Awesome 的外部依赖，图标改为内联 SVG；修复「联系我们」按钮指向不存在的锚点；修复点击 `#` 占位链接时的脚本报错；社交链接只保留真实可用的 GitHub 与邮箱；版权年份自动更新；补充 meta 描述、canonical、Open Graph、favicon；支持跟随系统深色模式与 `prefers-reduced-motion`。
  - 新增 `404.html`、`robots.txt`、`sitemap.xml`、`favicon.svg`、`README.md`。
  - 恢复小游戏：`scripts/game.js` 与音频文件此前因首页被模板覆盖而无法访问，现恢复为独立页面 `game.html`（https://vvkc.com/game.html），并移除了游戏说明里误留的邮箱一行。
