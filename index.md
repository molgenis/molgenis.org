---
title: "MOLGENIS: research infrastructure for health research data"
intro: 'We are the data partner of university medical centres, research consortia, biobanks, cohorts and rare disease networks. We help them manage, find and analyse their data, with open-source <a href="#tools">tools</a>, <a href="#services">services</a> and the <a href="#communities">research communities</a> that build them.'
layout: blue
excerpt: "Research infrastructure for health research data: open-source tools, services and research communities, for university medical centres, biobanks, cohorts and rare disease networks."
---
<ul class="stat-band">
{% for n in site.data.numbers %}<li><b>{{ n.value }}</b>{{ n.label }}</li>
{% endfor %}</ul>

<h2 id="start">What do you need?</h2>
<div class="doors">
<div class="door"><h3>A data partner for your project</h3><ul><li>Data management as your data work package</li><li><a href="#services">Hosting, storage, HPC and AI</a></li><li><a href="/services/#hpc">A secure research environment</a> to analyse sensitive data</li><li>Your data stays available after the project ends</li></ul></div>
<div class="door"><h3>Make your data findable</h3><ul><li>Publish your metadata as a HealthDCAT-AP catalogue and FAIR Data Point, ready for the EHDS</li><li><a href="/catalogue/">Catalogue</a> and <a href="/registry/">Registry</a> for cohorts, biobanks and registries</li><li>Join the <a href="https://molgeniscatalogue.org/">European health data catalogue</a></li></ul></div>
<div class="door"><h3>Run MOLGENIS yourself</h3><ul><li><a href="/docs.html">Docs</a> and <a href="https://github.com/molgenis">source code</a></li><li><a href="/services/#surf">Our template on SURF Research Cloud</a></li></ul></div>
</div>

<h2 id="communities">Communities</h2>
<p>Research communities share MOLGENIS and decide together what we build next.</p>
<table class="parts-table cols-2">
<thead><tr><th scope="col">Community</th><th scope="col">What we build together</th></tr></thead>
<tbody>
{% for c in site.communities %}{% capture names %}{% for pid in c.partners %}{% assign p = site.partners | where: "slug", pid | first %}{% if p %}<a href="/communities.html#{{ p.name | strip | slugify }}">{{ p.name | strip }}</a>{% unless forloop.last %}, {% endunless %}{% endif %}{% endfor %}{% endcapture %}
<tr><td><a href="/communities.html#{{ c.name | slugify }}">{{ c.title }}</a></td><td>{{ c.built }} Partners: {{ names | strip }}.</td></tr>
{% endfor %}
</tbody>
</table>

<h2 id="tools">Tools</h2>
<p>All tools are free and open source. You describe your data in a model, and the tools adapt to it. You can always download all your data and your model, so you are never locked in.</p>
<table class="parts-table cols-3">
<thead><tr><th scope="col">Tool</th><th scope="col">What it does</th><th scope="col">Get started</th></tr></thead>
<tbody>
{% for tool in site.tools %}{% assign parts = tool.title | split: ": " %}
<tr><td><a href="{{ tool.url }}">{{ parts[0] }}</a></td><td>{{ parts[1] | slice: 0 | upcase }}{{ parts[1] | slice: 1, 300 }}</td><td>{% for g in tool.get_started %}<a href="{{ g.url }}">{{ g.name }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</td></tr>
{% endfor %}
</tbody>
</table>

<h2 id="services">Services</h2>
<p>We run MOLGENIS for you, or help you run it yourself.</p>
<table class="parts-table cols-4">
<thead><tr><th scope="col">Service</th><th scope="col">What you get</th><th scope="col">By</th><th scope="col">Terms</th></tr></thead>
<tbody>
<tr><td><a href="/services/#hosting">Hosting</a></td><td>A private MOLGENIS server, run for you at UMCG</td><td data-label="By">Our team</td><td data-label="Terms">Fee for service</td></tr>
<tr><td><a href="/services/#storage">Large data storage</a></td><td>Omics and imaging files, next to our HPC and AI clusters</td><td data-label="By">Our team</td><td data-label="Terms">Fee for service</td></tr>
<tr><td><a href="/services/#hpc">HPC and AI</a></td><td>Compute clusters with GPUs for sensitive health data</td><td data-label="By">Our team, at UMCG</td><td data-label="Terms">Free base tier for UMCG; otherwise fee or in a project</td></tr>
<tr><td><a href="/services/#training">Data management and training</a></td><td>Modelling, loading and harmonising your data; training sessions</td><td data-label="By">Our team</td><td data-label="Terms">Paid by a project; free help on fair use</td></tr>
<tr><td><a href="/services/#sustainability">Sustainability</a></td><td>Your catalogue or database keeps running for at least 5 years after your project ends</td><td data-label="By">Our team</td><td data-label="Terms">Included when we are a project partner; otherwise fee for service</td></tr>
<tr><td><a href="/services/#own-infrastructure">Help for your IT</a></td><td>We help your IT run MOLGENIS on your own servers or Kubernetes</td><td data-label="By">Our team</td><td data-label="Terms">Paid by a project</td></tr>
<tr><td><a href="/services/#surf">SURF Research Cloud</a></td><td>Start MOLGENIS from our template, for Dutch research institutions</td><td data-label="By">SURF</td><td data-label="Terms">You pay SURF, or a SURF grant covers it</td></tr>
<tr><td><a href="/services/#run-it-yourself">Run it yourself</a></td><td>Install it with a Linux package, Docker Compose or a Helm chart</td><td data-label="By">You</td><td data-label="Terms">Free and open source</td></tr>
</tbody>
</table>

<h2 id="open-science">Open science infrastructure</h2>
<p>MOLGENIS aims to be open science infrastructure, in the three pillars of the <a href="https://openscholarlyinfrastructure.org/">Principles of Open Scholarly Infrastructure (POSI)</a>.</p>
<ul>
<li><b>Governance.</b> The communities of each field set its priorities. Today UMCG leads MOLGENIS, and we work towards a board of partner institutes. MOLGENIS cannot be bought: the software is open source under LGPLv3, and a public university medical centre hosts it.</li>
<li><b>Sustainability.</b> A team of 40+ people runs MOLGENIS. Service fees and base funding from UMCG pay for operations. MOLGENIS has run since 2002. When your project ends, we keep its catalogue or database running for at least 5 years.</li>
<li><b>Insurance.</b> You can download all your data and your model at any time, and run them yourself, on SURF Research Cloud, or with another host. If our team stops, your data and your model stay yours, and anyone can run the open-source tools.</li>
</ul>

<h2 id="partners">Partners</h2>
<p>These organisations and projects build MOLGENIS with us.</p>
{% assign sorted_partners = site.partners | sort: "name" %}
<div class="partner-grid">{% for item in sorted_partners %}
<div class="partner-block"><a href="/communities.html#{{ item.name | strip | slugify }}"><img src="{{ item.logo }}" alt="">{{ item.name }}</a></div>
{% endfor %}</div>
