---
layout: archive
title: "Sitemap"
permalink: /sitemap/
published: false
author_profile: true
---

{% include base_path %}

A list of every page on this site. There is also an [XML version]({{ base_path }}/sitemap.xml) for robots.

<h2>Pages</h2>
{% for post in site.pages %}
  {% if post.title and post.sitemap != false %}
    {% include archive-single.html %}
  {% endif %}
{% endfor %}

<h2>Publications</h2>
{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}

<h2>Teaching</h2>
{% for post in site.teaching reversed %}
  {% include archive-single.html %}
{% endfor %}
