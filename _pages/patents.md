---
layout: archive
title: "Patents"
permalink: /patents/
author_profile: true
---

## Invention Patents

{% assign patents = site.patents | where: "achievement_type", "Invention Patent" | sort: "date" | reverse %}

{% for item in patents %}

### [{{ item.title }}]({{ item.url }})

- **Patent Number:** {{ item.patent_number }}
- **Inventors:** {{ item.inventors }}
- **Status:** {{ item.status }}
- **Date:** {{ item.date | date: "%Y-%m-%d" }}

{% endfor %}

---

## Software Copyrights

{% assign software = site.patents | where: "achievement_type", "Software Copyright" | sort: "date" | reverse %}

{% for item in software %}

### [{{ item.title }}]({{ item.url }})

- **Registration Number:** {{ item.registration_number }}
- **Authors:** {{ item.authors }}
- **Registration Date:** {{ item.registration_date | date: "%Y-%m-%d" }}

{% endfor %}
