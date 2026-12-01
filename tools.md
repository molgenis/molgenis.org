---
title: Tools
intro: "MOLGENIS promotes best practice tools and services to implement Open Science and FAIR principles:"
layout: blue
permalink: /tools/
excerpt: "MOLGENIS tools: data catalogue, patient registry, federated analysis, and variant interpretation pipeline."
---

<a id="top"/>
<p>
{% for item in site.tools  %}
  <a href="#{{ item.name | strip | slugify }}">
    {{ item.name }}</a>{% unless forloop.last %} -{% endunless %}
{% endfor %}
</p>

{% for item in site.tools %}
  <h2 id="{{ item.name | strip | slugify }}"><a href="{{ item.url }}">{{ item.title }}</a></h2>
  <p>{{ item.excerpt }} <a href="{{ item.url }}">Read more about {{ item.title | split: ":" | first }}</a></p>
{% endfor %}
