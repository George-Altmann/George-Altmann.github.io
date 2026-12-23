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
{% assign preprints = publications | where: "publication_type", "preprint" %}
{% assign accepted_articles = publications | where: "publication_type", "accepted" %}

{% if preprints.size > 0 %}

## Preprints

{% for item in preprints %}

- {% for author in item.authors %}{% if forloop.first %}{{ author }}{% elsif forloop.last %}{% if forloop.length > 2 %}, and {% else %} and {% endif %}{{ author }}{% else %}, {{ author }}{% endif %}{% endfor %}. {% if item.link %}[{{ item.title }}]({{ item.link }}){% else %}{{ item.title }}{% endif %}. {% if item.venue %}{{ item.venue }}, {% endif %}*{{ item.year }}*.

{% endfor %}
{% endif %}

{% if accepted_articles.size > 0 %}

## Accepted Articles

{% for item in accepted_articles %}

- {% for author in item.authors %}{% if forloop.first %}{{ author }}{% elsif forloop.last %}{% if forloop.length > 2 %}, and {% else %} and {% endif %}{{ author }}{% else %}, {{ author }}{% endif %}{% endfor %}. {% if item.link %}[{{ item.title }}]({{ item.link }}){% else %}{{ item.title }}{% endif %}. {% if item.venue %}{{ item.venue }}, {% endif %}*{{ item.year }}*.

{% endfor %}
{% endif %}
