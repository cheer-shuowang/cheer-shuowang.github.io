# cheer-shuowang.github.io

Shuo (Allen) Wang 的个人网站：纯 HTML + CSS，没有构建步骤，GitHub Pages 直接发布。

## 文件

| 文件 | 内容 |
| --- | --- |
| `index.html` | 首页：自我介绍、news、最新三篇论文、经历摘要、fun facts |
| `research.html` | 研究方向、当前项目、全部论文和报告 |
| `experience.html` | 研究经历、实习、助教和奖项 |
| `blog.html` | 博客列表 |
| `css/site.css` | 所有页面共用的样式 |
| `fonts/` | 自托管字体 Bricolage Grotesque 和 Source Serif 4（SIL OFL 授权） |
| `img/` | 头像和网站图标 |
| `WANG_Shuo_Academic_CV.pdf` | 简历，页面上的 “cv ↓” 链接指向它 |

## 常见修改

- **加一条 news**：在 `index.html` 的 `<ol class="news-list ...">` 里复制一个 `<li>` 放到最前面。日期贴纸的颜色用 `is-yellow`、`is-pink`、`is-green`、`is-blue` 之一，`--r` 是倾斜角度。只有最新那条带 `class="is-lead"`，加新条目时把它挪过去。
- **加一篇论文**：在 `research.html` 对应年份的 `<div class="year__list">` 里复制一个 `<article class="entry">`。如果是最新的，也同步改首页 “publications” 里的三篇。
- **换简历**：用同名文件 `WANG_Shuo_Academic_CV.pdf` 覆盖即可。
- **换头像**：替换 `img/portrait.jpg`，建议 600×750 像素。
- **写博客**：把文章放在 `posts/` 文件夹，然后按 `blog.html` 里注释的格式加一行链接，并删掉 “Nothing here yet” 那一行。
- **页脚日期**：每个页面底部的 `Updated Dec 2026` 记得一起改。

页头和页脚在四个页面里各有一份，改导航或页脚时四个文件都要改。

## 不被搜索引擎收录

每个页面的 `<head>` 里都有 `<meta name="robots" content="noindex, nofollow, noarchive">`，告诉搜索引擎不要收录。不要再加禁止抓取的 `robots.txt`：搜索引擎读不到页面，就看不到这条 noindex。

注意：这只能挡住搜索引擎，知道地址的人仍然可以打开网站，这个仓库本身也是公开的。PDF 文件没办法加 noindex。
