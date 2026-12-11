---
layout: default
title: Ideas
permalink: /ideas/
---
# Ideas

{% assign idea_posts = site.posts | where_exp: "item", "item.categories contains 'ideas'" %}
{% if idea_posts.size > 0 %}
<ul class="list-plain">
  {% for post in idea_posts %}
  <li class="card">
    <a href="{{ post.url | relative_url }}"><strong>{{ post.title }}</strong></a><br />
    <time class="meta" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %-d, %Y" }}</time>
  </li>
  {% endfor %}
</ul>
{% else %}
No ideas posted yet.
{% endif %}
