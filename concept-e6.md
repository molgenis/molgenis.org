---
title: "MOLGENIS: research infrastructure for health research data"
intro: 'We are the data partner of health research institutions, consortia, biobanks, cohorts and networks. We help them manage, find and analyse their data, with open-source <a href="#tools" style="color:inherit;text-decoration:underline">tools</a>, <a href="#services" style="color:inherit;text-decoration:underline">services</a> and the <a href="#communities" style="color:inherit;text-decoration:underline">research communities</a> that build them.'
layout: blue
permalink: /concept-e6/
sitemap: false
groups:
  - name: Biobanking
    anchor: biobanking
    desc: "The BBMRI-ERIC Directory, which makes the samples of 470+ European biobanks findable, and catalogues for national biobanks."
    partners: [bbmri, lifelines, health-ri, integrate, cbch]
  - name: Cohort studies
    anchor: multi-center-cohort-studies
    desc: "Shared catalogues of cohorts and their harmonised variables, and federated analysis across cohorts without moving the data, as in the EU child cohort network of 17 cohorts."
    partners: [lifecycle, athlete, longitools, eucan-connect, cineca, stage, lifelines, cbch]
  - name: Cancer
    anchor: cancer
    desc: "Federated cancer research data hubs, and registries for hereditary and rare cancers."
    partners: [uncan-connect, eosc4cancer, force, genturis, nestor, health-ri]
  - name: Human exposome
    anchor: human-exposome
    desc: "The catalogue of exposome studies and their harmonised variables, and federated analysis across their cohorts."
    partners: [ehen, ihen, longitools, athlete]
  - name: Rare disease
    anchor: rare-disease
    desc: "Registries for 5 European Reference Networks, the database and HPC to reanalyse the genomes of 19,000+ undiagnosed patients, the VIP pipeline for genome diagnostics, and the FAIR Genomes standard."
    partners: [erdera, solve-rd, rd-connect, skin, ithaca, cranio, reconnet, genturis, cardioresource, vkgl, fairgenomes, gdi, gonl, gen2phen]
  - name: Real-world evidence
    anchor: real-world-evidence
    desc: "Catalogues of real-world data sources for studies of medicines and disease prevention."
    partners: [minerva, conception, intercept, health-ri]
---
<ul class="stat-band stat-band-white stat-band-4">
<li><b>100+</b>institutes</li>
<li><b>26</b>countries</li>
<li><b>900+</b>data collections</li>
<li><b>2002</b>open source since</li>
</ul>

{% include concept-shared.html %}

<h2 id="start">What do you need?</h2>
<div class="doors">
<div class="door"><h3>A data partner for your project</h3><ul><li>Data management as your data work package</li><li><a href="#services">Hosting, storage, HPC and AI</a></li><li>Your data stays available after the project ends</li></ul></div>
<div class="door"><h3>Make your data findable</h3><ul><li><a href="/tools/01catalogue.html">Catalogue</a> and <a href="/tools/02registry.html">Registry</a> for cohorts, biobanks and registries</li><li>Join the <a href="https://molgeniscatalogue.org/">European health data catalogue</a></li></ul></div>
<div class="door"><h3>Run MOLGENIS yourself</h3><ul><li><a href="/docs.html">Docs</a> and <a href="https://github.com/molgenis">source code</a></li><li>Our template on SURF Research Cloud</li></ul></div>
</div>

<h2 id="communities">Communities</h2>
<p class="part-intro">Research communities share MOLGENIS and decide together what we build next.</p>
<table class="community-table parts-table comm2">
<thead><tr><th scope="col">Community</th><th scope="col">What we build together</th></tr></thead>
<tbody>
{% for c in page.groups %}
<tr>
<td><a href="/communities.html#{{ c.anchor }}">{{ c.name }}</a></td>
<td>{{ c.desc }} Partners: {% capture pl %}{% include concept-community-projects.html community=c %}{% endcapture %}{{ pl | strip }}.</td>
</tr>
{% endfor %}
</tbody>
</table>

<h2 id="tools">Tools</h2>
<p class="part-intro">All tools are free and open source. You describe your data in a model, and the tools adapt to it. You can always download all your data and your model, so you are never locked in.</p>
<table class="community-table parts-table">
<thead><tr><th scope="col">Tool</th><th scope="col">What it does</th><th scope="col">Get started</th></tr></thead>
<tbody>
<tr><td><a href="/tools/00platform.html">MOLGENIS Research Data Platform</a></td><td>FAIR data management from your own data model</td><td><a href="https://molgenis.github.io/molgenis-emx2/#/molgenis/">Docs</a> · <a href="https://github.com/molgenis/molgenis-emx2">Source</a></td></tr>
<tr><td><a href="/tools/01catalogue.html">MOLGENIS Catalogue</a></td><td>FAIR catalogues of cohorts, biobanks, registries and their variables</td><td><a href="https://molgeniscatalogue.org/">Live catalogue</a> · <a href="https://molgenis.github.io/molgenis-emx2/#/catalogue/">Docs</a></td></tr>
<tr><td><a href="/tools/02registry.html">MOLGENIS Registry</a></td><td>Patient and case records, followed over time</td><td><a href="https://arvc.molgeniscloud.org">Example registry</a> · <a href="https://molgenis.github.io/molgenis-emx2/#/molgenis/">Docs</a></td></tr>
<tr><td><a href="/tools/04armadillo.html">MOLGENIS Armadillo</a></td><td>Federated analysis with DataSHIELD, so the data stays where it is</td><td><a href="https://molgenis.github.io/molgenis-service-armadillo/pages/install_management/">Install</a> · <a href="https://github.com/molgenis/molgenis-service-armadillo">Source</a></td></tr>
<tr><td><a href="/tools/03vip.html">MOLGENIS VIP</a></td><td>Variant interpretation pipeline for rare disease diagnostics</td><td><a href="https://molgenis.github.io/vip/get_started/installation/">Install</a> · <a href="https://github.com/molgenis/vip">Source</a></td></tr>
</tbody>
</table>

<h2 id="services">Services</h2>
<p class="part-intro">We run MOLGENIS for you, or help you run it yourself.</p>
<table class="community-table parts-table serv4">
<thead><tr><th scope="col">Service</th><th scope="col">What you get</th><th scope="col">By</th><th scope="col">Terms</th></tr></thead>
<tbody>
<tr><td><a href="/services/#hosting">Hosting</a></td><td>A private MOLGENIS server, run for you at UMCG</td><td>Our team</td><td>Fee for service</td></tr>
<tr><td><a href="/services/">Large data storage</a></td><td>Omics and imaging files, stored with their metadata</td><td>Our team</td><td><span style="color:#b00">to settle</span></td></tr>
<tr><td><a href="/services/#hpc">HPC and AI</a></td><td>Compute clusters with GPUs for sensitive health data</td><td>Our team, at UMCG</td><td>Free base tier for UMCG; otherwise fee or in a project</td></tr>
<tr><td><a href="/services/#training">Data management and training</a></td><td>Modelling, loading and harmonising your data; training sessions</td><td>Our team</td><td>Paid by a project; free help on fair use</td></tr>
<tr><td><a href="/services/">Sustainability</a></td><td>Your catalogue or database keeps running for at least 5 years after your project ends</td><td>Our team</td><td>Included when we are a project partner <span style="color:#b00">(to confirm)</span></td></tr>
<tr><td><a href="/services/#own-infrastructure">Help for your IT</a></td><td>We help your IT run MOLGENIS on your own servers or Kubernetes</td><td>Our team</td><td>Paid by a project</td></tr>
<tr><td><a href="/services/#surf">SURF Research Cloud</a></td><td>Start MOLGENIS from our template, for Dutch research institutions</td><td>SURF</td><td>You pay SURF, or a SURF grant covers it</td></tr>
<tr><td><a href="/services/#run-it-yourself">Run it yourself</a></td><td>Install it with a Linux package, Docker Compose or a Helm chart</td><td>You</td><td>Free and open source</td></tr>
</tbody>
</table>

<h2 id="open-science">Open science infrastructure</h2>
<p class="part-intro">MOLGENIS aims to be open science infrastructure: run for its communities, here for the long term, and with a way out.</p>
<ul>
<li><b>Governed with the communities.</b> The communities of each field set its priorities. Today UMCG leads MOLGENIS. We work towards a board of partner institutes.</li>
<li><b>Sustainable.</b> A team of 40+ people runs MOLGENIS. Service fees and base funding from UMCG pay for operations. MOLGENIS has run since 2002. When your project ends, we keep its catalogue or database running for at least 5 years.</li>
<li><b>An escape route.</b> You can download all your data and your model at any time, and run them yourself, on SURF Research Cloud, or with another host.</li>
<li><b>It cannot be bought.</b> The software is open source under LGPLv3, and a public university medical centre hosts it.</li>
<li><b>If the worst happens.</b> If our team stops, your data and your model stay yours, and anyone can run the open-source tools.</li>
</ul>

{% include concept-partners.html %}
