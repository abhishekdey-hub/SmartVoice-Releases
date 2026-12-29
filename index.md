---
layout: default
lang: en
permalink: /
title: SmartVoice Releases
---

{% assign rel = site.data.classic %}

## {{ rel.title_en }} ({{ rel.version }})

{{ rel.desc_en }}

- **File:** `{{ rel.apk }}`
- **Built-in voice:** {{ rel.voice }}
- **Extra voices folder:** `{{ rel.folder }}`
- **Shortcuts:** {{ rel.shortcuts }}
- **Updated:** {{ rel.date }}

[Download APK]({{ rel.url }})

## Latest Updates (English)

<ul>
{% for post in site.posts %}
  {% if post.lang == "en" %}
    <li><a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a> ({{ post.date | date: "%Y-%m-%d" }})</li>
  {% endif %}
{% endfor %}
</ul>

{% include feedback-box.html lang="en" %}
