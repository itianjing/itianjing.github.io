---
layout: default
---

## 最新文章

[文章索引（按分类/标签）](/archive/) · [RSS 订阅](/feed.xml)

{% for post in site.posts %}
{% assign year = post.date | date: "%Y" %}
{% if year != current_year %}
{% assign current_year = year %}
### {{ year }}
{% endif %}
- [{{ post.title }}]({{ post.url }}) — {{ post.date | date: "%Y-%m-%d" }}
{% endfor %}
