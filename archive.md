---
layout: default
title: 文章索引
permalink: /archive/
---

## 按分类

{% for cat in site.categories %}
### {{ cat[0] }}

{% for post in cat[1] %}
- [{{ post.title }}]({{ post.url }}) — {{ post.date | date: "%Y-%m-%d" }}
{% endfor %}

{% endfor %}

## 标签

{% assign sorted_tags = site.tags | sort %}
{% for t in sorted_tags %}
- `{{ t[0] }}`（{{ t[1].size }} 篇）
{% endfor %}

## 订阅

- [RSS 订阅](/feed.xml)
