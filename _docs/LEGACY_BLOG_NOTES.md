# 旧版手搓博客功能与开发记录

2026-12-08 整理自 `blog.docx`（21 页），并对照 [旧博客源码快照](https://github.com/flightlessness/flightlessness.github.io/tree/61060bd03bdd0a82ffd9fd301232e945062bb19e)。Word 保留了几轮开发总结，对 About、Archive、RSS 和 Sitemap 的说法反映了各阶段进度。以下状态以本仓库源码为依据。

## 功能现状

| 功能 | 状态 | 实现与备注 |
| --- | --- | --- |
| 发布、首页与文章 | 已实现 | GitHub Pages 托管 Jekyll 静态站点。文章放在 `_posts/`，使用日期文件名和 YAML Front Matter。[`index.md`](../index.md) 按日期倒序取最新 10 篇，并提供 Bookshelf 和 Categories 入口。README 是 GitHub 仓库入口。 |
| 归档、日期与 404 | 已实现 | [Archive](../archive/index.md) 按日期倒序列出可发布文章，显示日期。自定义 [404](../404.html) 提供返回首页和查看归档的入口。 |
| 类别与分类层级 | 部分实现 | [Categories](../categories/index.md) 从 `site.categories` 读取分类及篇数。Music 和 Test 有手写词条模板与空列表文案，首页和总览按类别名拼接 URL，其他词条仍要有相应页面。早期示例仍有 `type: test`，未全部迁移到 `categories`。Classical Music 只有页面元数据，Jazz 和自动父子分类未见实现。 |
| 导航、深色模式、响应式排版 | 部分实现 | 页头是 Home、About、Books、RSS 和主题切换。深色模式用 CSS 变量与 `.dark`，脚本读取系统偏好、保存手动选择，并切换太阳/月亮图标。移动端汉堡按钮、下拉面板和 Word 中的全局 `clamp()` 字号方案尚未接入。 |
| 布局、CSS 与图片 | 已实现基础 | [_layouts/default.html](../_layouts/default.html) 串联 head、nav、正文和 footer。线上模板实际引用根目录 `custom.css`，仓库也保留 `assets/css/style.css`。文章已有 Markdown 图片示例，资源在 `assets/images/`。仓库中没有独立 `post.html` 布局，文章详情的标签、评论和前后篇导航未见接入。 |
| About 与 Contact | 部分实现 | [About](../about.md) 已有个人博客介绍。页脚指向 `/contact/`，`contact.md` 目前只有空白内容。 |
| RSS、Sitemap 与 SEO | 已配置基础 | [`_config.yml`](../_config.yml) 启用 `jekyll-feed` 和 `jekyll-sitemap`，对应 `/feed.xml` 和 `/sitemap.xml`。页头有 RSS 图标入口及自动发现，head 输出标题、描述、基础 Open Graph、`theme-color` 和 `color-scheme`。站点专用 favicon、分享图、Twitter Card、统一 canonical、robots.txt 和 HTML Sitemap 未见接入。GitHub 仓库自己的 Social Preview 图片设置未核实。 |
| Google Search Console 与分析 | 部分准备 | 仓库保留 Search Console 的 HTML 验证文件。站点验证、Sitemap 提交与收录需从账户核实。`analytics.html` 是空占位，Word 提到的 GoatCounter、Plausible、GA4 均未接入。 |
| 书架与资源仓库 | 部分实现 | [书架](../books.md) 由 `books` collection 自动列书，有封面、作者和独立书页。已有《1984》示例，模板支持下载链接，当前示例指向 `example.com`。Word 设想 PDF/EPUB 与独立资源仓库分别管理电子书、图片和音频，本站尚未接入这套存储。 |
| 评论、音乐播放器、搜索与独立域名 | 尚未接入 | Word 讨论了 Giscus、Disqus、Staticman，APlayer、Spotify 嵌入和本地搜索。源码中的评论 include 为空。站点使用 `flightlessness.github.io`，`others/CNAME` 属于保留材料，根目录未见 CNAME。 |

## 开发与维护笔记

- 旧工作流从 VS Code 编辑 Markdown、Liquid 和 CSS 开始，经 Git 或 GitHub Desktop 提交并推送，再由 GitHub Pages 发布。Word 也讨论了 GitHub Actions 部署。本仓库当前未跟踪自定义 Actions workflow。
- 本地环境使用 Ruby、chruby、Bundler 和 `Gemfile.lock`，依赖见 [Gemfile](../Gemfile)。旧笔记用 `bundle exec jekyll serve` 在 `http://localhost:4000/` 预览，生成物在 `_site/`，由 Git 忽略。
- Word 比较了 Minima、Minimal Mistakes 与手写模板。当前站点沿用自定义布局和 CSS。旧设计强调避免为桌面和手机各维护一套 CSS，保持导航精简，并从文章元数据读取分类。
- 排错记录包括 Liquid 对空值排序、Git 在仓库外运行，以及 Ruby 的 `csv`、`bigdecimal`、`tainted?` 等兼容问题。Music 和 Test 词条模板先判断有无文章，再排序并显示列表。
- Word 区分了 Search Console 的曝光、点击和查询词，与 Analytics 的访问量和页面浏览量。被搜索引擎收录只是可以出现在结果里的前提。
- 历史优先级从归档、About、排版，转到 Sitemap、统一分类、音乐页和书架，再转到首页自动列表、标签、SEO 和搜索。关于统计、评论、音乐播放器和自定义域名，旧笔记多次提到可以等文章积累后再考虑。

[旧博客](https://flightlessness.github.io/) · [新版 Hugo 博客的功能对照](https://github.com/flightlessness/flightlessness-paper/blob/main/project-docs/PROJECT_MAP.md#旧版-jekyll-博客功能对照)
