---
title: "Publications"
layout: gridlay
sitemap: false
permalink: /publications/
---

<style>
.btn{
    margin-bottom:0;
}
.jumbotron{
    padding-bottom:0px;
    padding-top:5px;
    margin-top:10px;
    margin-bottom:10px
}
</style>

{% assign manuscript_sections = "Accepted Manuscripts|Under Review" | split: "|" %}
{% for section in manuscript_sections %}
{% if section == "Accepted Manuscripts" %}
{% assign manuscripts = site.data.preprints | where: "status", "Accepted Manuscript" %}
{% else %}
{% assign manuscripts = site.data.preprints | where_exp: "item", "item.status != 'Accepted Manuscript'" %}
{% endif %}
{% if manuscripts.size > 0 %}
## {{ section }}

{% for preprint in manuscripts %}
<div class="jumbotron">
<strong>{{ preprint.title }}</strong><br/>
{{ preprint.authors }}<br/>
<i>{{ preprint.venue }}</i>{% if preprint.status %} · {{ preprint.status }}{% endif %}{% if preprint.year %} ({{ preprint.year }}){% endif %}<br/>
{% if preprint.note %}<small>{{ preprint.note }}</small><br/>{% endif %}
<div markdown="0" style="display:flex; flex-wrap:wrap; align-items:center; gap:4px;">{% if preprint.url %}<a href="{{ preprint.url }}" target="_blank" class="btn btn-sm btn-primary" role="button">PREPRINT</a>{% endif %}{% if preprint.code %}<a href="{{ preprint.code }}" target="_blank" class="btn btn-sm btn-secondary" role="button">CODE</a>{% endif %}{% if preprint.video %}<a data-toggle="collapse" href="#{{ preprint.id }}-video" class="btn btn-sm btn-info" role="button" aria-expanded="false" aria-controls="{{ preprint.id }}-video">VIDEO</a>{% elsif preprint.video_url %}<a href="{{ preprint.video_url }}" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-info" role="button">VIDEO</a>{% endif %}</div>
{% if preprint.video %}
<div class="collapse" id="{{ preprint.id }}-video" markdown="0"><div class="well-collapse"><video controls playsinline preload="metadata" src="{{ preprint.video | relative_url }}" style="display:block; width:100%; max-width:800px; max-height:75vh;"></video><a href="{{ preprint.video | relative_url }}" target="_blank" rel="noopener" class="small">Open video in a new tab</a></div></div>
{% endif %}
</div>
{% endfor %}
{% endif %}
{% endfor %}

## Articles

{% assign yeartest = true %}
{% for publi in site.data.publist %}
  {% if publi.year %}{% else %}
   {% assign yeartest = false %}
  {% endif %}
{% endfor %}

{% if yeartest == false %}
### Under Review
{% endif %}

{% for publi in site.data.publist %}
{% if publi.year %}{% else %}

{% assign bibtest = false %}
{% if publi.url %}
{% assign bibfile = "/papers/" | append:  publi.url  | append: ".txt" %}
{% for file in site.static_files %}
  {% if file.path contains bibfile %}
   {% assign bibtest = true %}
  {% endif %}
{% endfor %}
{% endif %}

<div class="jumbotron">
<div class="row">
<div class="d-none d-md-block col-sm-2">
{% if publi.image %}
 <img src="{{ site.url }}{{ site.baseurl }}/images/pubpic/{{ publi.image }}" width="100%" style="margin-top:5px"/>
{% endif %}
</div>
<div class="col-md-10 col-sm-12 col-xs-12">
 <strong> {{ publi.title }}</strong><br/>
 {{ publi.authors | replace_first: 'S. H. Bryngelson', '<b>S. H. Bryngelson</b>'}}<br/>
 {% if publi.journal %}Under review at <i>{{ publi.journal }}</i>,{% endif %} {% if publi.doi %} doi {{ publi.doi }}{% endif %}<br/>
 {% if publi.url %}<a href="{{ site.url }}{{ site.baseurl }}/papers/{{ publi.url }}.pdf" target="_blank"><button type="button" class="btn btn-success btn-sm">PDF</button></a>{% endif %}
 {% if publi.arxiv %}<a href="https://arxiv.org/abs/{{ publi.arxiv }}" target="_blank"><button class="btn btn-sm btn-primary">ARXIV</button></a> {% endif %}
 {% if publi.abstract %} <a data-toggle="collapse" href="#{{publi.url}}" class="btn btn-sm btn-danger" role="button" aria-expanded="false" aria-controls="{{publi.url}}">ABSTRACT</a>{% endif %}
 {% if publi.code %} <a href="{{ publi.code }}" target="_blank"><button type="button" class="btn btn-sm btn-secondary">CODE</button></a>{% endif %}
 {% if bibtest == true %} <a data-toggle="collapse" href="#{{publi.url}}2" class="btn btn-sm btn-warning" role="button" aria-expanded="false" aria-controls="{{publi.url}}2">BIB</a> {% endif %}

{% if publi.abstract %}
<div class="collapse" id="{{publi.url}}"><div class="well-collapse">
 {{publi.abstract}}
</div></div>
{% endif %}

{% if bibtest == true %}
<div class="collapse" id="{{publi.url}}2"><div class="well-collapse">
 <iframe src='{{site.url}}{{site.baseurl}}/papers/{{publi.url}}.txt' scrolling='yes' width="100%" height="210" frameborder='0'></iframe>
</div></div>
{% endif %}
</div>
</div>
</div>
{% endif %}
{% endfor %}

{% if site.group_pub_by_year == true %}{% else %}
### Journal Papers and Proceedings 
{% endif %}

{% for myyear in site.data.years %}

{% assign yeartest = false %}
{% for publi in site.data.publist %}
  {% if publi.year == myyear.year %}
   {% assign yeartest = true %}
  {% endif %}
{% endfor %}

{% if site.group_pub_by_year == true %}
{% if yeartest == true %}
### {{ myyear.year }}
{% endif %}
{% endif %}

{% for publi in site.data.publist %}
{% if publi.year == myyear.year %}


{% assign bibtest = false %}
{% if publi.url %}
{% assign bibfile = "/papers/" | append:  publi.url  | append: ".txt" %}
{% for file in site.static_files %}
  {% if file.path contains bibfile %}
   {% assign bibtest = true %}
  {% endif %}
{% endfor %}
{% endif %}

<div class="jumbotron">
<div class="row">
<div class="d-none d-md-block col-sm-2">
  {% if publi.image %}
   <img src="{{ site.url }}{{ site.baseurl }}/images/pubpic/{{ publi.image }}" width="100%" style="margin-top:5px"/>
  {% endif %}
</div>
<div class="col-md-10 col-sm-12 col-xs-12">
  <b>{{ publi.title }}</b><br/>
  {{ publi.authors | replace_first: 'S. H. Bryngelson', '<b>S. H. Bryngelson</b>'}}<br/>
  <i>{{ publi.journal }}</i> {% if publi.info %}{{publi.info}}{% endif %} {% if publi.year %}({{publi.year}}){% endif %}<br/>
  {% if publi.url %}<a href="{{ site.url }}{{ site.baseurl }}/papers/{{ publi.url }}.pdf" target="_blank"><button type="button" class="btn btn-sm btn-success">PDF</button></a>{% endif %} {% if publi.doi %}<a href="{{ publi.doi }}" target="_blank"><button type="button" class="btn btn-sm btn-primary">DOI</button></a> {% endif %}{% if publi.abstract %} <a data-toggle="collapse" href="#{{publi.url | default: publi.id}}" class="btn btn-sm btn-danger" role="button" aria-expanded="false" aria-controls="{{publi.url | default: publi.id}}">ABSTRACT</a>{% endif %}{% if publi.code %} <a href="{{ publi.code }}" target="_blank"><button type="button" class="btn btn-sm btn-secondary">CODE</button></a>{% endif %}{% if bibtest == true %} <a data-toggle="collapse" href="#{{publi.url}}2" class="btn btn-sm btn-warning" role="button" aria-expanded="false" aria-controls="{{publi.url}}2">BIB</a> {% endif %}{% if publi.video %} <a data-toggle="collapse" href="#{{publi.url | default: publi.id}}-video" class="btn btn-sm btn-info" role="button" aria-expanded="false" aria-controls="{{publi.url | default: publi.id}}-video">VIDEO</a>{% elsif publi.video_url %} <a href="{{ publi.video_url }}" target="_blank" rel="noopener noreferrer" class="btn btn-sm btn-info" role="button">VIDEO</a>{% endif %}

{% if publi.abstract %}
<div class="collapse" id="{{publi.url | default: publi.id}}"><div class="well-collapse">
 {{publi.abstract}}
</div></div>
{% endif %}


{% if publi.video %}
<div class="collapse" id="{{publi.url | default: publi.id}}-video" markdown="0"><div class="well-collapse"><video controls playsinline preload="metadata" src="{{ publi.video | relative_url }}" style="display:block; width:100%; max-width:800px; max-height:75vh;"></video><a href="{{ publi.video | relative_url }}" target="_blank" rel="noopener" class="small">Open video in a new tab</a></div></div>
{% endif %}
{% if bibtest == true %}
<div class="collapse" id="{{publi.url}}2"><div class="well-collapse">
<iframe src='{{site.url}}{{site.baseurl}}/papers/{{publi.url}}.txt' scrolling='yes' width="100%" height="210px" frameborder='0'></iframe>
</div></div>
{% endif %}
</div>
</div>
</div>

{% endif %}
{% endfor %}

{% endfor %}

