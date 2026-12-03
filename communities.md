---
title: Communities and partners
intro: "Research communities share MOLGENIS and decide together what we build next. Partners are the organisations and funded projects we build it with."
layout: blue
excerpt: "MOLGENIS research communities in biobanking, cohort studies, cancer, the human exposome, rare disease and real-world evidence, and the partners that build MOLGENIS with us."
---

{% assign communities = site.communities | sort: "order" %}<a id="top"></a>
<div class="page-nav">
<p>
{% for item in communities %}<a href="#{{ item.name | slugify }}">{{ item.title }}</a> · {% endfor %}<a href="#partners">Partners</a>
</p>
</div>

{% for item in communities %}
<div>
  <h2 id="{{ item.name | slugify }}">{% for a in item.old_anchors %}<span id="{{ a }}"></span>{% endfor %}{{ item.title }}</h2>
  <div class="community-detail">
<div class="community-content">
<p><b>What we build together:</b> {{ item.built }}</p>
{{ item.content | markdownify }}</div>
<div>
Partners:
<ul>
{% for partner in item.partners %}
{% assign partner_item = site.partners | where: "slug", partner | first %}
{% if partner_item %}
<li><a href="#{{ partner_item.name | strip | slugify }}">{{ partner_item.name | strip }}</a></li>
{% else %}
<li><span style="color:red" title="No partner file '_partners/{{ partner }}.md' found">{{ partner }} (missing)</span></li>
{% endif %}
{% endfor %}
</ul>
</div>
</div>
</div>
{% endfor %}

<h2 id="partners">Partners</h2>
{% assign sorted_partners = site.partners | sort: "name" %}
<div class="partner-grid">{% for item in sorted_partners %}
<div class="partner-block">
  <a href="#{{ item.name | strip | slugify }}"><img src="{{ item.logo }}" alt="{{ item.name }}">
    {{ item.name }}</a>
</div>
{% endfor %}</div>

{% for item in sorted_partners %}
  <h3 id="{{ item.name | strip | slugify }}">{{ item.name }}
    <small><small>{{ item.start }} - {{ item.end }}</small></small>
    <img class="partner-logo" src="{{ item.logo }}" alt="{{ item.name }}">
  </h3>
{% capture comms %}{% for c in communities %}{% if c.partners contains item.slug %}<a href="#{{ c.name | slugify }}">{{ c.title }}</a> {% endif %}{% endfor %}{% endcapture %}
<p>Communities: {{ comms | strip | replace: "</a> <a", "</a>, <a" }}</p>
  {{ item.content | markdownify }}
{% if item.tools %}
<p>MOLGENIS tools used:
{% for t in item.tools %}{% assign tool = site.tools | where: "name", t | first %}{% if tool %}<a href="{{ tool.url }}">{{ tool.title | split: ": " | first }}</a>{% elsif t == "hpc" %}<a href="/services/#hpc">HPC</a>{% else %}{{ t }}{% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}
</p>
{% endif %}
<p style="text-align: right;"><a href="#top">Back to top ↑</a></p>
{% endfor %}
