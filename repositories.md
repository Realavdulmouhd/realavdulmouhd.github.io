---
layout: page
title: repositories
permalink: /repositories/
description: The code behind my projects, all public on GitHub.
nav: true
nav_order: 5
---

Everything below is public. Each README says what works today, what doesn't yet, and how to run it.

## GitHub

{% if site.data.repositories.github_users %}
<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for user in site.data.repositories.github_users %}
    {% include repository/repo_user.liquid username=user %}
  {% endfor %}
</div>
{% endif %}

## Security & AI Research

### [SentinelAI](https://github.com/Realavdulmouhd/SentinelAI)

**Python · C++ · FastAPI · React**

Flow-level intrusion detection research. A C++ packet decoder and flow table, Python models trained on CSE-CIC-IDS2018, and an analyst console for reviewing alerts. It runs offline on recorded traffic.

[Project page](https://portfolio.asuleiman.com/SentinelAI/) · [Code](https://github.com/Realavdulmouhd/SentinelAI)

---

### [QazaqShield-AI](https://github.com/Realavdulmouhd/QazaqShield-AI)

**Python · FastAPI · Next.js · Docker**

Checks messages and links for phishing and fraud in Kazakh, Russian and English, with an analyst workspace, ATT&CK mapping and STIX 2.1 export.

[Project page](https://portfolio.asuleiman.com/QazaqShield-AI/) · [Code](https://github.com/Realavdulmouhd/QazaqShield-AI)

---

### [wormlab](https://github.com/Realavdulmouhd/wormlab)

**TypeScript · Node.js**

Simulate an npm worm spreading through a real dependency graph, then switch on defences and run it again.

[Project page](https://portfolio.asuleiman.com/wormlab/about/) · [Code](https://github.com/Realavdulmouhd/wormlab)

---

### [AegisEye](https://github.com/Realavdulmouhd/AegisEye)

**Python**

Access control that weighs face, eye and voice evidence together.

[Project page](https://aegiseye.asuleiman.com/) · [Code](https://github.com/Realavdulmouhd/AegisEye)

---

## Applied Systems & Engineering

### [QalaAir](https://github.com/Realavdulmouhd/QalaAir)

**Python · PostgreSQL + PostGIS · Next.js**

PM2.5 history, quality checks and forecast backtests for Almaty, in English, Russian and Kazakh.

[Project page](https://portfolio.asuleiman.com/qalaair/) · [Code](https://github.com/Realavdulmouhd/QalaAir)

---

### [allo](https://github.com/Realavdulmouhd/allo)

**TypeScript · AGPL-3.0**

A free, offline Qur'an recitation and hifz app.

[Project page](https://portfolio.asuleiman.com/allo/) · [Code](https://github.com/Realavdulmouhd/allo)

---

### [aegishand-ai](https://github.com/Realavdulmouhd/aegishand-ai)

**Python · OpenCV · MediaPipe**

Hand-gesture control of a computer, with interaction modes, permission checks and an emergency stop.

[Project page](https://portfolio.asuleiman.com/aegishand-ai/) · [Code](https://github.com/Realavdulmouhd/aegishand-ai)

---

### [AI-VoiceForge](https://github.com/Realavdulmouhd/AI-VoiceForge)

**Python · FastAPI · Next.js**

A multilingual voice assistant with local speech recognition.

[Project page](https://portfolio.asuleiman.com/AI-VoiceForge/) · [Code](https://github.com/Realavdulmouhd/AI-VoiceForge)

---

### [RemindAm](https://github.com/Realavdulmouhd/RemindAm)

**Dart · Flutter**

A credit book for small shops, with WhatsApp reminders.

[Project page](https://portfolio.asuleiman.com/RemindAm/) · [Code](https://github.com/Realavdulmouhd/RemindAm)

---

### [realavdulmouhd.github.io](https://github.com/Realavdulmouhd/realavdulmouhd.github.io)

**Jekyll · al-folio**

This site.

---

## All repositories

[![GitHub](https://img.shields.io/badge/Explore_Public_Repositories-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Realavdulmouhd?tab=repositories)

[![GitHub Profile](https://img.shields.io/badge/Developer_Profile-30363D?style=flat-square&logo=github&logoColor=white)](https://github.com/Realavdulmouhd)
