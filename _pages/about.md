---
title: "About"
layout: gridlay
description: "About Ritam Raha: education, positions and contact links."
permalink: /about/
no_sidebar: true
---
{% for member in site.data.pi %}
<div class="jumbotron">
<div class="row">
<div class="col-sm-4 col-lg-3">
  <img
  class="about-photo"
  src="{{ site.url }}{{ site.baseurl }}/images/selfpic/{{ member.photo }}"
  width="100%"
  style="max-width:250px"
  loading="lazy"
  alt="{{ member.name }} portrait"
/>
</div>
<div class="col-sm-8 col-lg-9 col-xs-12">
  <h3>{{ member.name }}</h3>
  <h4><i>{{ member.info }}</i></h4>
  {% if member.email %}<a href="mailto:{{ member.email }}" aria-label="Email" target="_blank"><i class="fa fa-envelope-square fa-3x" aria-hidden="true"></i></a> {% endif %}
  {% if member.cv %} <a href="{{ site.url }}{{ site.baseurl }}/{{ member.cv }}" aria-label="CV (PDF)" target="_blank"><i class="ai ai-cv-square ai-3x" aria-hidden="true"></i></a> {% endif %}
  {% if member.scholar %} <a href="{{ member.scholar }}" aria-label="Google Scholar" target="_blank"><i class="ai ai-google-scholar-square ai-3x" aria-hidden="true"></i></a> {% endif %}
  {% if member.dblp %}    <a href="{{ member.dblp }}" aria-label="DBLP"    target="_blank" rel="noopener noreferrer"><i class="ai ai-dblp-square ai-3x" aria-hidden="true"></i></a> {% endif %}
  {% if member.github %} <a href="{{ member.github }}" aria-label="GitHub" target="_blank"><i class="fa fa-github-square fa-3x" aria-hidden="true"></i></a> {% endif %}
  {% if member.linkedin %} <a href="{{ member.linkedin }}" aria-label="LinkedIn" target="_blank"><i class="fa fa-linkedin-square fa-3x" aria-hidden="true"></i></a> {% endif %}

  <ul style="overflow: hidden">
  {% if member.number_educ == 1 %}
  <li> {{ member.education1 }} </li>
  {% endif %}
  {% if member.number_educ == 2 %}
  <li> {{ member.education1 }} </li>
  <li> {{ member.education2 }} </li>
  {% endif %}
  {% if member.number_educ == 3 %}
  <li> {{ member.education1 }} </li>
  <li> {{ member.education2 }} </li>
  <li> {{ member.education3 }} </li>
  {% endif %}
  {% if member.number_educ == 4 %}
  <li> {{ member.education1 }} </li>
  <li> {{ member.education2 }} </li>
  <li> {{ member.education3 }} </li>
  <li> {{ member.education4 }} </li>
  {% endif %}
  {% if member.number_educ == 5 %}
  <li> {{ member.education1 }} </li>
  <li> {{ member.education2 }} </li>
  <li> {{ member.education3 }} </li>
  <li> {{ member.education4 }} </li>
  <li> {{ member.education5 }} </li>
  {% endif %}
  {% if member.number_educ == 6 %}
  <li> {{ member.education1 }} </li>
  <li> {{ member.education2 }} </li>
  <li> {{ member.education3 }} </li>
  <li> {{ member.education4 }} </li>
  <li> {{ member.education5 }} </li>
  <li> {{ member.education6 }} </li>
  {% endif %}
  </ul>
</div>
</div>
</div>
{% endfor %}


{% if site.data.advisors %}
<div class="jumbotron">
<h3>Advisor</h3>
<ul>
{% for advisor in site.data.advisors %}
 <li> <a href="{{advisor.url}}" target="_blank">{{advisor.name}}</a> ({{advisor.title}})</li>
{% endfor %}
</ul>
</div>
{% endif %}


{% if site.data.grants %}
<div class="jumbotron">
<h3>Grants</h3>
<ul>
{% for grant in site.data.grants %}
 <li> {{ grant.name }} </li>
{% endfor %}
</ul>
</div>
{% endif %}



{% if site.data.people %}
<div class="jumbotron">
<h3>Students and mentoring</h3>
<ul>
{% for student in site.data.people %}
 <li> {{ student.name }}, {{student.location}} ({{student.degree}}, {{student.year}}) </li>
{% endfor %}
</ul>
</div>
{% endif %}


{% if site.data.collaborators %}
<div class="jumbotron">
<h3>Collaborators</h3>
<ul>
{% for collab in site.data.collaborators %}
 <li> <a href="{{collab.url}}" target="_blank">{{collab.name}}</a> ({{collab.title}})</li>
{% endfor %}
</ul>
</div>
{% endif %}