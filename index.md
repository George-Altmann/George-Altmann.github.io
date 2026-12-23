---
title: ""      
---

## About

<div style="display:none">
George Altmann topology knot theory motion groups homotopy theory University of Leeds mathematician
</div>

I am currently a second year PhD student in the Algebra Group of the School of Mathematics, University of Leeds, supervised by Dr João Faria Martins (University of Leeds), Dr Cristina Palmer-Anghel (Université Clermont Auvergne) and Dr Ilaria Colazzo (University of Leeds). My research mainly focuses on knot invariants, specifically invariants of welded links, and representations of the braid group and loop braid group. More generally I am interested in the fields of low-dimensional topology, representation theory, quantum topology and TQFTs.

My research is supported by the Programme Grant [Combinatorial Representation Theory: Discovering the Interfaces of Algebra with Geometry and Topology](https://sites.google.com/view/crt-leeds/home)

---

## [Publications](/Publications/)

{% assign papers = site.publications | sort: "sort_date" | reverse %}
{% for item in papers limit: 3 %}
- {% if item.preprint %}**Preprint:** {% endif %}{% if item.link %}[{{ item.title }}]({{ item.link }}){% else %}{{ item.title }}{% endif %}{% if item.authors.size > 0 %} (with {% for author in item.authors %}{{ author }}{% unless forloop.last %}, {% endunless %}{% endfor %}){% endif %}. {% if item.venue %}{{ item.venue }}, {% endif %}*{{ item.year }}*.
{% endfor %}

---

## [Recent & Upcoming Talks](/Talks/)

{% assign talks = site.talks | sort: "date" | reverse %}
{% for item in talks limit: 3 %}
- [{{ item.title }}]({{item.link}}), {{ item.location }}, *{{ item.date | date: "%B %-d, %Y" }}*, 
  {{ item.content }}
{% endfor %}

---

## [Teaching](/Teaching/)

{% assign teaching = site.teaching | sort: "order" | reverse %}
{% for item in teaching limit: 3 %}
- {{ item.title }}, *{{ item.year }}*, {{ item.institution }},
  {{ item.content }}
{% endfor %}

---

## [Organised Events](/Organised/)

{% assign organised = site.organised | sort: "order" | reverse %}
{% for item in organised %}
- [{{ item.title }}]({{item.link}}), {{ item.institution }}, *{{ item.year }}*
{% endfor %}
