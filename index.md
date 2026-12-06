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

## Tools {#tools}

All tools are free and open source. You describe your data in a model, and the tools adapt to it. You can always download all your data and your model, so you are never locked in.

<ul class="rows">{% for tool in site.tools %}{% assign parts = tool.title | split: ": " %}
<li class="t-item"><span class="ic"><svg aria-hidden="true" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">{{ tool.icon }}</svg></span><b><a href="{{ tool.url }}">{{ parts[0] }}</a></b><span>{{ parts[1] | slice: 0 | upcase }}{{ parts[1] | slice: 1, 300 }}</span><small>{% for g in tool.get_started %}<a href="{{ g.url }}">{{ g.name }}</a>{% unless forloop.last %} {% endunless %}{% endfor %}</small></li>{% endfor %}
</ul>

## Services {#services}

We run MOLGENIS for you, or help you run it yourself. We provide data management, compute, storage, support and training. It runs at UMCG or at SURF, under their information security policies, which include ISO 27001 certification.

<div class="groups">
<div class="group"><h3>We run it for you</h3><ul>
<li><b><a href="/services/#hosting">Hosting</a></b>: A MOLGENIS server, run for you at UMCG.</li>
<li><b><a href="/services/#hpc">HPC and AI</a></b>: High performance compute with GPUs for sensitive health data</li>
<li><b><a href="/services/#storage">Large data storage</a></b>: Omics and imaging files, next to our HPC and AI clusters</li>
<li><b><a href="/services/#sustainability">Sustainability</a></b>: Your catalogue or database keeps running for at least 5 years after your project ends</li>
</ul><p class="g-terms"><b>Terms:</b> Fee for service, or paid by your community or project.</p></div>
<div class="group"><h3>We help you</h3><ul>
<li><b><a href="/services/#training">FAIR data management and training</a></b>: Modelling, loading and harmonising your data; training sessions</li>
<li><b><a href="/services/#own-infrastructure">Help for your IT</a></b>: We help your IT run MOLGENIS on your own servers or Kubernetes</li>
</ul><p class="g-terms"><b>Terms:</b> Free help on fair use. Otherwise fee for service, or paid by your community or project.</p></div>
<div class="group you"><h3>You run it yourself</h3><ul>
<li><b><a href="/services/#run-it-yourself">On your own servers</a></b>: install it with a Linux package, Docker Compose or a Helm chart</li>
<li><b><a href="/services/#surf">On SURF Research Cloud</a></b>: start from our template, for Dutch research institutions. You pay SURF, or a SURF grant covers it</li>
<li><b><a href="/services/#run-it-yourself">As a developer</a></b>: run the Java jar</li>
</ul><p class="g-terms"><b>Terms:</b> Source code open and free, forever.</p></div>
</div>

## Join our communities {#communities}

Research communities share MOLGENIS and the partners decide together what we build next.

<div class="ccards-wrap"><div class="ccards">{% assign communities = site.communities | sort: "order" %}{% for c in communities %}
<div class="ccard"><h3><a href="/communities.html#{{ c.name | slugify }}">{{ c.title }}</a></h3><p>{{ c.short }}</p><div class="logo-wrap">{% for pid in c.partners %}{% assign p = site.partners | where: "slug", pid | first %}{% if p %}<a href="/communities.html#{{ p.name | strip | slugify }}" title="{{ p.name | strip }}: {{ p.title | strip | escape }}"><img src="{{ p.logo | strip }}" alt="{{ p.name | strip }}"></a>{% endif %}{% endfor %}</div></div>{% endfor %}
</div></div>

<h2 id="open-science">Build on open science infrastructure principles</h2>
<p>MOLGENIS aims to be open science infrastructure, in the three pillars of the <a href="https://openscholarlyinfrastructure.org/">Principles of Open Scholarly Infrastructure (POSI)</a>.</p>
<ul>
<li><b>Governance.</b> The communities of each field set its priorities. Today UMCG leads MOLGENIS, and we work towards a board of partner institutes. MOLGENIS cannot be bought: the software is open source under LGPLv3, and a public university medical centre hosts it.</li>
<li><b>Sustainability.</b> A team of 40+ people runs MOLGENIS. Service fees and base funding from UMCG pay for operations. MOLGENIS has run since 2002. When your project ends, we keep its catalogue or database running for at least 5 years.</li>
<li><b>Insurance.</b> You can download all your data and your model at any time, and run them yourself, on SURF Research Cloud, or with another host.</li>
</ul>

<p>MOLGENIS is recognised as:</p>
<div class="recognition">
<a href="https://www.onderzoeksfaciliteiten.nl/en/facilities/molgenis"><span class="seal"><img src="/assets/img/logo-gwi-blue.png" alt=""></span><span>NWO Large Scale<br>Research Infrastructure</span></a>
<a href="https://elixir-europe.org/platforms/interoperability/rirs"><span class="seal"><img src="/images/elixir-rir.gif" alt=""></span><span>ELIXIR Recommended<br>Interoperability Resource</span></a>
<a href="https://molgeniscatalogue.org/"><span class="seal"><img src="/assets/favicon/android-chrome-192x192.png" alt=""></span><span>Open access EU<br>health data catalogue</span></a>
<a href="/communities.html"><span class="seal"><svg viewBox="0 0 24 24" fill="none" stroke="#017FFD" stroke-width="1.6" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3c2.5 2.7 2.5 15.3 0 18M12 3c-2.5 2.7-2.5 15.3 0 18"/></svg></span><span>International research<br>infrastructures<small>Technology adopted by BBMRI-ERIC, GDI and European Reference Networks</small></span></a>
</div>

<h2 id="partners">Partners</h2>
<p>These organisations and projects build MOLGENIS with us.</p>
{% assign sorted_partners = site.partners | sort: "name" %}
<div class="partner-grid">{% for item in sorted_partners %}
<div class="partner-block"><a href="/communities.html#{{ item.name | strip | slugify }}"><img src="{{ item.logo }}" alt="">{{ item.name }}</a></div>
{% endfor %}</div>
