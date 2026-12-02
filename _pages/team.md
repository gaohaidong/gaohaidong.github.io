---
layout: archive
title: "Team"
permalink: /team/
author_profile: true
---

## Team Members

这里介绍团队教师、博士生、硕士生和本科生。

## Competition Experience

Our team actively participates in national and provincial
academic competitions.

{% assign competitions = site.data.competitions | sort: "year" | reverse %}

{% for item in competitions %}

### {{ item.title }}

**{{ item.award_zh }}** ({{ item.year }})

- Students: {{ item.students }}
- Supervisor: {{ item.supervisor }}
- Description: {{ item.description }}

{% endfor %}

## Recruitment

欢迎对人工智能、计算机视觉与具身智能感兴趣的同学加入团队。
