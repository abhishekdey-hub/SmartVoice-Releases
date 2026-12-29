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

## How It Works & Features (Classic Build)

- **Focused Vocalizer Expressive build:** Tailored around Vocalizer Expressive rather than upstream robot voices or external TTS aggregation.
- **Per-voice tuning:** Volume, speech rate, and pitch can be adjusted individually for supported voices.
- **Emoji voice support:** Recognizes emojis and supports assigning a dedicated voice where available.
- **Notification panel helper:** Keeping notification access enabled during regular screen-reader use helps prevent the system from unloading the synthesizer too soon.
- **Language & fallback rules:** Supports automatic text-language detection with alphabet-group fallbacks (Latinic, Arabic, Cyrillic, CJK) and single-voice/default-voice overrides where applicable.

## Latest Updates (English)

<ul>
{% for post in site.posts %}
  {% if post.lang == "en" %}
    <li><a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a> ({{ post.date | date: "%Y-%m-%d" }})</li>
  {% endif %}
{% endfor %}
</ul>

{% include feedback-box.html lang="en" %}
