---
title: MOLGENIS - the flexible research data platform
intro: "MOLGENIS is free, open-source software to manage, find and analyse health research data, used by biobanks, cohorts, rare disease registries and large (inter)national research consortia. All MOLGENIS tools implement standards and FAIR principles, and adapt to new research through model-based configuration."
layout: blue
excerpt: "MOLGENIS is free, open-source software to manage, find and analyse health research data, used by biobanks, cohorts, rare disease registries and large (inter)national research consortia."
---

## Tools
<p>MOLGENIS provides FAIR data infrastructure through flexible tools:</p>
<ul>
{% for tool in site.tools %}
  {% assign parts = tool.title | split: ": " %}
  <li><a href="{{ tool.url }}">{{ parts[0] }}</a>: {{ parts[1] }}</li>
{% endfor %}
</ul>
<p>Run MOLGENIS yourself, start it on SURF Research Cloud from our VM template, or let our team host and support it for you (see <a href="/services/">our services</a>).</p>
<div style="text-align: center">
<img src="/images/molgenis-cycle.png" alt="The MOLGENIS data lifecycle" style="width: 80%; height: auto;"/>
</div>

## Research communities
MOLGENIS accelerates research with flexible IT tools, support and hosting:

<!-- thanks to https://blog.logto.io/css-only-infinite-scroll -->
<div class="carousel">
<!-- endless scroll requires all twice -->
    <div class="carousel-group">
{% for item in site.communities %}
        <div class="carousel-card">
            <h2>{{ item.name }}</h2>
            <p>"{{ item.summary | capitalize}}"</p>
            <p class="carousel-card-footer"><a href="/communities.html#{{ item.name | strip | slugify }}">read more</a></p>
        </div>
{% endfor %}
    </div>
    <div aria-hidden="true" class="carousel-group">
{% for item in site.communities %}
        <div class="carousel-card">
            <h2>{{ item.name }}</h2>
            <p>"{{ item.summary | capitalize}}"</p>
            <p class="carousel-card-footer"><a href="/communities.html#{{ item.name | strip | slugify }}">read more</a></p>
     </div>
{% endfor %}
    </div>
</div>

<div style="text-align: center">
<a href="/communities.html" class="bluebutton">Discover all MOLGENIS communities</a>
</div>

## Partnerships
MOLGENIS is created and sustained through multi-center partnerships:

{% assign sorted_partners = site.partners | sort: "name" %}
<a id="top"/>
<div class="partner-grid">{% for item in sorted_partners %}
<div class="partner-block">
  <a href="/partners.html#{{ item.name | strip | slugify }}"><img src="{{ item.logo }}" alt="{{ item.name }}">
    {{ item.name }}</a>
 <span class="tooltip">{{ item.title }}</span>
</div>
{% endfor %}</div>

<div style="text-align: center">
<a href="/partners.html" class="bluebutton">Discover all MOLGENIS partners</a>
</div>

## Get involved

- Contact: <a href="mailto:support@molgenis.org">support@molgenis.org</a>
- Github: <a href="https://github.com/molgenis">https://github.com/molgenis</a>
- LinkedIn: <a href="https://www.linkedin.com/company/molgenis">https://www.linkedin.com/company/molgenis</a>
