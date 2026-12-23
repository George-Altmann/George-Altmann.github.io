---
layout: default
permalink: /Publications/
title: Publications
seo_title: Publications of George Altmann in topology and knot theory
description: 
nav: true
nav_order: 4
---

{% assign publications = site.publications | sort: "publication_date" | reverse %}

{% for item in publications %}

- {{ item.authors }}. {% if item.link %}[{{ item.title }}]({{ item.link }}){% else %}{{ item.title }}{% endif %}. {% if item.venue %}{{ item.venue }}, {% endif %}*{{ item.publication_date | date: "%B %Y" }}*.

{% endfor %}
