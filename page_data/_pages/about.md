---
permalink: /
layout: single
title: " welcome to worksofkin."
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% include base_path %}

<ul>
  {% for post in site.articles reversed %}
    
      <a href="{{ base_path }}{{ post.url }}">
        {{ post.code_name | default: post.title }}
      </a>
  
  {% endfor %}
</ul>

