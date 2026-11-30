---
layout: single
title: "Sitemap"
permalink: /sitemap/
excerpt: "Sitemap of Iuliia Zaitova's site."
author_profile: true
---

An XML sitemap for search engines is at [sitemap.xml](/sitemap.xml).

## Pages

<ul>
{% for post in site.pages %}
  {% unless post.sitemap == false or post.url == "/sitemap/" %}
    {% assign leaf = post.url | split: "/" | last %}
    {% assign ext = leaf | split: "." | last %}
    {% unless post.title == nil or post.title == empty or post.url contains "/assets/" or ext == "css" or ext == "js" or ext == "json" or ext == "xml" or ext == "scss" %}
      <li><a href="{{ post.url }}">{{ post.title }}</a></li>
    {% endunless %}
  {% endunless %}
{% endfor %}
</ul>
