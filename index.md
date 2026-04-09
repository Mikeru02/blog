---
layout: home
title: Home
---

# Welcome to My Blog ✨

Hi! This is my personal blog where I share stories, thoughts, and updates.

---

## Latest Posts

<ul>
  {% for post in site.posts limit:5 %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <small> — {{ post.date | date: "%B %-d, %Y" }}</small>
      <p>{{ post.excerpt }}</p>
    </li>
  {% endfor %}
</ul>