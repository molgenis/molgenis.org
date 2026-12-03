---
title: "MOLGENIS: data infrastructure for health research"
intro: 'We are the data infrastructure partner of university medical centres, research consortia, biobanks, cohort studies, and rare disease and other patient networks. We help them manage, find and analyse their data, with open-source <a href="#tools">tools</a>, <a href="#services">services</a> and the <a href="#communities">research communities</a> that build them.'
layout: blue
excerpt: "Open-source data infrastructure for health research: tools, hosting and communities for medical centres, biobanks, cohorts and rare disease networks."
---
<ul class="stat-band">
{% for n in site.data.numbers %}<li><b>{{ n.value }}</b>{{ n.label }}</li>
{% endfor %}</ul>

<h2 id="start">What do you need?</h2>
<div class="doors">
<div class="door"><h3>The 'data work package' for your project</h3><ul><li><a href="#services">Data modeling, management, hosting, storage, HPC and AI</a></li><li><a href="/services/#hpc">Secure research environments</a> or <a href="/armadillo/">federated analysis</a> for sensitive data</li><li>Sustainability after your project ends</li></ul></div>
<div class="door"><h3>Research data management platform</h3><ul><li>A <a href="/registry/">FAIR patient registry or research database</a> for your clinical, sample and experiment data, and their large omics and imaging files</li><li>A <a href="/catalogue/">FAIR catalogue</a> to publish your metadata as HealthDCAT-AP and a FAIR Data Point, ready for the EHDS</li></ul></div>
<div class="door"><h3>Run or build your own application</h3><ul><li><a href="/docs.html">Docs</a> and <a href="https://github.com/molgenis">source code</a></li><li><a href="/services/#surf">Our template on SURF Research Cloud</a></li><li>Build your own application from your own data model, and plug in your own apps</li></ul></div>
</div>

## Communities {#communities}

Research communities share MOLGENIS and the partners decide together what we build next.

| Community | What we build together |
|---|---|
{% assign communities = site.communities | sort: "order" %}{% for c in communities %}{% capture names %}{% for pid in c.partners %}{% assign p = site.partners | where: "slug", pid | first %}{% if p %}[{{ p.name | strip }}](/communities.html#{{ p.name | strip | slugify }}){% unless forloop.last %}, {% endunless %}{% endif %}{% endfor %}{% endcapture %}| [{{ c.title }}](/communities.html#{{ c.name | slugify }}) | {{ c.built }} Partners: {{ names | strip }}. |
{% endfor %}{: .parts-table .cols-2}

## Tools {#tools}

All tools are free and open source. You describe your data in a model, and the tools adapt to it. You can always download all your data and your model, so you are never locked in.

| Tool | What it does | Get started |
|---|---|---|
{% for tool in site.tools %}{% assign parts = tool.title | split: ": " %}| [{{ parts[0] }}]({{ tool.url }}) | {{ parts[1] | slice: 0 | upcase }}{{ parts[1] | slice: 1, 300 }} | {% for g in tool.get_started %}[{{ g.name }}]({{ g.url }}){% unless forloop.last %} · {% endunless %}{% endfor %} |
{% endfor %}{: .parts-table .cols-3}

## Services {#services}

We run MOLGENIS for you, or help you run it yourself. We provide data management, compute, storage, support and training. It runs at UMCG or at SURF, under their information security policies, which include ISO 27001 certification.

| Service | What you get | Terms |
|---|---|---|
| [Hosting](/services/#hosting) | A MOLGENIS server, run for you at UMCG. | Fee for service, or paid by the community |
| [HPC and AI](/services/#hpc) | High performance compute with GPUs for sensitive health data | Free base tier for UMCG; otherwise fee or in a project |
| [Large data storage](/services/#storage) | Omics and imaging files, next to our HPC and AI clusters | Free base tier for UMCG; otherwise fee for service |
| [FAIR data management and training](/services/#training) | Modelling, loading and harmonising your data; training sessions | Paid by a project; free help on fair use |
| [Sustainability](/services/#sustainability) | Your catalogue or database keeps running for at least 5 years after your project ends | Included when we are a project partner; otherwise fee for service |
| [Help for your IT](/services/#own-infrastructure) | We help your IT run MOLGENIS on your own servers or Kubernetes | Paid by a project or fee for service |
| [SURF Research Cloud](/services/#surf) | Start MOLGENIS from our template, for Dutch research institutions | You pay SURF, or a SURF grant covers it |
| [Run it yourself](/services/#run-it-yourself) | Install it with a Linux package, Docker Compose or a Helm chart, or run the Java jar as a developer | Free and open source, forever |
{: .parts-table .cols-services}

<h2 id="open-science">Build on open science infrastructure principles</h2>
<p>MOLGENIS aims to be open science infrastructure, in the three pillars of the <a href="https://openscholarlyinfrastructure.org/">Principles of Open Scholarly Infrastructure (POSI)</a>.</p>
<ul>
<li><b>Governance.</b> The communities of each field set its priorities. Today UMCG leads MOLGENIS, and we work towards a board of partner institutes. MOLGENIS cannot be bought: the software is open source under LGPLv3, and a public university medical centre hosts it.</li>
<li><b>Sustainability.</b> A team of 40+ people runs MOLGENIS. Service fees and base funding from UMCG pay for operations. MOLGENIS has run since 2002. When your project ends, we keep its catalogue or database running for at least 5 years.</li>
<li><b>Insurance.</b> You can download all your data and your model at any time, and run them yourself, on SURF Research Cloud, or with another host. If our team stops, your data and your model stay yours, and anyone can run the open-source tools.</li>
</ul>

<p>MOLGENIS is recognised as:</p>
<div class="recognition">
<a href="https://www.onderzoeksfaciliteiten.nl/en/facilities/molgenis"><img src="/assets/img/logo-gwi-blue.png" alt=""><span>NWO Large Scale<br>Research Infrastructure</span></a>
<a href="https://elixir-europe.org/platforms/interoperability/rirs"><img src="/images/elixir-rir.gif" alt=""><span>ELIXIR Recommended<br>Interoperability Resource</span></a>
</div>

<h2 id="partners">Partners</h2>
<p>These organisations and projects build MOLGENIS with us.</p>
{% assign sorted_partners = site.partners | sort: "name" %}
<div class="partner-grid">{% for item in sorted_partners %}
<div class="partner-block"><a href="/communities.html#{{ item.name | strip | slugify }}"><img src="{{ item.logo }}" alt="">{{ item.name }}</a></div>
{% endfor %}</div>
