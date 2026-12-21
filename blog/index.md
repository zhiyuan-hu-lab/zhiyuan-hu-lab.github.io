---
title: News
nav:
  order: 4
  tooltip: Lab news, events, and opportunities
---

# {% include icon.html icon="fa-regular fa-newspaper" %}News / 实验室新闻

论文发表、学术交流、团队活动与招生信息。

Publications, events, lab life, and opportunities.

{% include section.html %}

{% if site.posts.size > 0 %}

{% include search-box.html %}

{% include tags.html tags=site.tags %}

{% include search-info.html %}

{% include list.html data="posts" component="post-excerpt" %}

{% else %}

实验室动态将陆续在这里更新。

Lab updates will be posted here.

{% endif %}
