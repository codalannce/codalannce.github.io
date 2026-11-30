---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
header:
  image: header-cv.jpg
cv_updated: "11/29/2026"   # shown above the PDF - update when you upload a new files/cv.pdf
redirect_from:
  - /resume
---

{% include base_path %}

{% comment %}
  CV viewer: upload your CV as files/cv.pdf and it is shown here automatically.
  Without that file, the text CV further below is shown instead.
{% endcomment %}
{% assign cv_pdf = site.static_files | where: "path", "/files/cv.pdf" | first %}
{% if cv_pdf %}
{% capture cv_url %}{{ base_path }}/files/cv.pdf?v={{ site.time | date: '%s' }}{% endcapture %}

<style>
  .cv-updated { margin: 0 0 1em; opacity: .8; }
  .cv-viewer { border: 1px solid rgba(127,127,127,.35); border-radius: 6px; overflow: hidden; }
  .cv-toolbar { display: flex; flex-wrap: wrap; gap: .5em; padding: .6em; background: rgba(127,127,127,.12); }
  .cv-toolbar a, .cv-toolbar button {
    font: inherit; font-size: .8em; padding: .4em .9em; border: 1px solid rgba(127,127,127,.5);
    border-radius: 4px; background: transparent; color: inherit; cursor: pointer; text-decoration: none;
  }
  .cv-toolbar .cv-download { margin-left: auto; }
  .cv-frame { display: block; width: 100%; height: 85vh; min-height: 500px; border: 0; background: #525659; }
  .cv-mobile-note { font-size: .8em; padding: .5em .7em; margin: 0; }
</style>

{% if page.cv_updated and page.cv_updated != "" %}<p class="cv-updated">Last updated: {{ page.cv_updated }}</p>{% endif %}

<div class="cv-viewer">
  <div class="cv-toolbar">
    <button type="button" onclick="var f=document.getElementById('cv-frame');(f.requestFullscreen||f.webkitRequestFullscreen||function(){window.open(f.src,'_blank')}).call(f)">Full Screen</button>
    <a href="{{ cv_url }}" target="_blank" rel="noopener">Open in New Tab</a>
    <a class="cv-download" href="{{ cv_url }}" download>Download</a>
  </div>
  <iframe id="cv-frame" class="cv-frame" src="{{ cv_url }}#view=FitH" title="CV (PDF)" allowfullscreen></iframe>
  <p class="cv-mobile-note">PDF not showing on your phone? <a href="{{ cv_url }}" target="_blank" rel="noopener">Open it directly</a>.</p>
</div>

{% else %}

Education
======
* B.S. in Electrical and Electronics Engineering, Bilkent University, Ankara (in progress)

Research Experience
======
<!-- Add your current research positions here, e.g.:
* Fall 2026 - present: Undergraduate Researcher
  * Lab / Professor name, Bilkent University
  * Short description of what you work on -->

Projects
======
See the [Projects]({{ base_path }}/projects/) page.

Awards
======
* 1st Place, TEKNOFEST Rocket Competition (high school)

Skills
======
* Embedded systems: STM32 (C, ARM assembly), Arduino
* Hardware description: VHDL
<!-- Add more: languages, tools, lab equipment... -->

{% endif %}
