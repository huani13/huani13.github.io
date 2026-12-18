---
layout: default
---
{{ site.description }}

## Posts

<ul class="post-list">
{% assign posts = site.posts | where_exp: "post", "post.draft != true" %}
{% for post in posts %}
  <li>
    <span class="meta">{{ post.date | date: '%Y-%m-%d' }}</span>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </li>
{% endfor %}
</ul>
