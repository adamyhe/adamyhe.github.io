---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar or site.author.orcid %}
  <div class="wordwrap">You can also find my articles on
    {% if site.author.googlescholar %}<a href="{{site.author.googlescholar}}">Google Scholar</a>{% endif %}{% if site.author.googlescholar and site.author.orcid %} and {% endif %}{% if site.author.orcid %}<a href="{{site.author.orcid}}">ORCID</a>{% endif %}.
  </div>
{% endif %}

{% include base_path %}

<h2 id="first-author" class="archive__subtitle">First-Author</h2>
{% for post in site.publications reversed %}
  {% if post.first_author %}
    {% include archive-single.html %}
  {% endif %}
{% endfor %}

<h2 id="co-authored" class="archive__subtitle">Co-Authored</h2>
{% for post in site.publications reversed %}
  {% unless post.first_author %}
    {% include archive-single.html %}
  {% endunless %}
{% endfor %}
