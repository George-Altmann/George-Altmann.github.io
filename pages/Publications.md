---
layout: default
permalink: /Publications/
title: Publications
seo_title: Publications of George Altmann in topology and knot theory
description: 
nav: true
nav_order: 4
---

{% assign publications = site.publications | sort: "sort_date" | reverse %}
{% for item in publications %}

- {% if item.preprint %}**Preprint:** {% endif %}{% if item.link %}[{{ item.title }}]({{ item.link }}){% else %}{{ item.title }}{% endif %}{% if item.authors.size > 0 %} (with {% for author in item.authors %}{{ author }}{% unless forloop.last %}, {% endunless %}{% endfor %}){% endif %}. {% if item.venue %}{{ item.venue }}, {% endif %}*{{ item.year }}*.

{% endfor %}
