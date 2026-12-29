---
layout: default
lang: hi
permalink: /hi/
title: स्मार्टवॉइस रिलीज़
---

{% assign rel = site.data.classic %}

## {{ rel.title_hi }} ({{ rel.version }})

{{ rel.desc_hi }}

- **फ़ाइल:** `{{ rel.apk }}`
- **इन-बिल्ट आवाज़:** {{ rel.voice }}
- **अतिरिक्त वॉइस फ़ोल्डर:** `{{ rel.folder }}`
- **शॉर्टकट:** {{ rel.shortcuts }}
- **अपडेट तारीख़:** {{ rel.date }}

[APK डाउनलोड करें]({{ rel.url }})

## ताज़ा अपडेट (हिन्दी)

<ul>
{% for post in site.posts %}
  {% if post.lang == "hi" %}
    <li><a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a> ({{ post.date | date: "%Y-%m-%d" }})</li>
  {% endif %}
{% endfor %}
</ul>

{% include feedback-box.html lang="hi" %}
