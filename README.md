Visit **[zhiyuan-hu-lab.github.io](https://zhiyuan-hu-lab.github.io)** 🚀

## 发布实验室新闻

新闻栏目显示为 **News / 实验室新闻**，地址为 [/blog/](https://zhiyuan-hu-lab.github.io/blog/)。
使用 Lab Website Template 原生的 [Blog posts](https://greene-lab.gitbook.io/lab-website-template-docs/basics/blog-posts) 功能。

1. 复制 [新闻草稿模板](_drafts/lab-news-template.md) 的内容，在 `_posts/` 下新建文件。
2. 文件名使用 `YYYY-MM-DD-english-slug.md`，例如 `2026-12-21-lab-news.md`。日期填写新闻发布日期，标题可以使用中文。
3. 填写 `title`（标题）、`excerpt`（一两句摘要）和正文；`tags` 用于筛选。作者可以填写姓名，也可以填写 `_members/` 中的文件名（不含 `.md`）。
4. 配图可选。需要配图时，先将图片上传到 `images/news/`，再填写实际的 `image` 路径；没有图片就省略该字段，文章会采用文字版式。正文图片可使用 `figure.html` 组件。
5. 准备发布时将 `published: false` 改为 `published: true`，删除模板中的填写说明，提交修改并合并到 `main`。部署完成后，新闻列表会自动更新，主页显示最近三条新闻。
6. 未完成的文章保留在 `_drafts/`，或保持 `published: false`；它们不会出现在正式网站。未来日期的文章默认不会显示，不应当作定时发布功能使用。

`last_modified_at: ""` 用于隐藏自动产生的更新时间；如需显示真实修订日期，可以改成实际日期。
仓库原有的三篇示例文章已设置为不发布。没有正式新闻时，栏目显示简洁的空状态，主页不显示空的新闻区块。

<h1 align="center">Lab Website Template</h1>
<p align="center">
<img height="200" src="https://raw.githubusercontent.com/greenelab/lab-website-template/main/images/share.jpg?raw=true" alt="Lab Website Template">
</p>

Lab Website Template (LWT) is an easy-to-use, flexible website template for labs.
Spend less time worrying about managing a website and citations, and more time running your lab.

👇👇 **Get Started** 👇👇

[**Documentation**](https://greene-lab.gitbook.io/lab-website-template-docs)

## Key Features

- 🤖 Based on Git, GitHub, and Jekyll.
- 📜 Automatically generated citations from simple identifiers (DOI, PubMed, ORCID, and many more) using Manubot. E.g. `doi:1234/5678` -> `title`, `authors`, `publisher`, `date`, etc.
- 🧱 A comprehensive and flexible suite of pre-made components (building blocks) for structuring and styling your website:
  - Formatted tables, code blocks, figures, and other basic elements.
  - Citations with thumbnails and other rich details.
  - List large sets of data with flexible filters and components.
  - ...many more
- 👁️ Automatic pull request previews.
- ⚙️ Easy and automated configuration.
- 👥 Team member pages with bios, roles, and social media links.
- 🖋️ Blog posts with tags and rich content.
- 📱 Works and looks good on desktop and mobile.
- 🤝 Great documentation and support (if we do say so ourselves).
- ... and much more!

![GitHub last commit](https://img.shields.io/github/last-commit/greenelab/lab-website-template)
