---
layout: page
title: projects
permalink: /projects/
description: Security tools, machine learning systems and apps I've built.
nav: true
nav_order: 4
horizontal: false
---

Some of these are research systems, others are full apps people can use. Each one has its own page with the whole story, and the code is on GitHub. The numbers come straight from each project's repository.

## Security & AI Research

### SentinelAI: Intrusion Detection That Admits What It Misses

**2026 · Security Research**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

{% include figure.liquid loading="lazy" path="assets/img/projects/sentinelai.png" class="img-fluid rounded z-depth-1" alt="SentinelAI pipeline: packets go through a C++ decoder and flow table, then a calibrated model that raises alerts with SHAP explanations" %}

Most intrusion detectors look great on the dataset they were trained on and fall apart on a real network. I built SentinelAI to measure that gap instead of hiding it.

- Logistic regression, random forest and LightGBM baselines on CSE-CIC-IDS2018, with isotonic calibration and thresholds picked on validation data only.
- Time-blocked and held-out-day splits, so no test day leaks into training.
- Scores turn into detection events with a severity policy and TreeSHAP explanations, which an analyst reviews in a console backed by SQLite.
- A C++ packet decoder for Ethernet, VLAN, IPv4, IPv6, TCP, UDP and ICMP, with a PCAP/PCAPNG reader and a flow table. It's fuzzed and built with sanitizers in CI.

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/SentinelAI/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/SentinelAI">Code</a>

---

### QazaqShield: Scam Detection for Kazakh, Russian and English

**2026 · Threat Detection**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-333333?style=flat-square)

{% include figure.liquid loading="lazy" path="assets/img/projects/qazaqshield.webp" class="img-fluid rounded z-depth-1" alt="QazaqShield analyst workspace overview, dark theme, with demo data" %}

QazaqShield checks messages and links for phishing, fraud and social engineering. It reads Kazakh, Russian and English, and the mixed Kazakh-Russian that people really write. Every check comes back with a risk level, the evidence behind it and what to do next.

- On scam templates written after the rules were frozen, it caught **293 of 336**.
- 19 tactic rules, each mapped to MITRE ATT&CK.
- It sees through zero-width and bidi characters, mixed scripts, Latin look-alikes hidden in Cyrillic words, and s p a c e d letters.
- Links get static checks for homographs, IDN tricks and look-alike domains, without ever being opened.
- Analysts get cases, STIX 2.1 export, ATT&CK Navigator layers and an audit log. Kept messages are encrypted and deleted after 30 days.

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/QazaqShield-AI/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/QazaqShield-AI">Code</a>

---

### WormLab: How Far Could an npm Worm Spread?

**2026 · Supply-Chain Security**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

{% include figure.liquid loading="lazy" path="assets/img/projects/wormlab.webp" class="img-fluid rounded z-depth-1" alt="WormLab map of a simulated outbreak that started at chalk, with the waiting period switched on" %}

Pick an npm package, pretend its owner's account got stolen, and watch how far a worm could travel through the real dependency graph. Then switch on a defence and run the same outbreak again.

- The graph holds 21,637 real npm packages.
- Each case runs 2,000 times for four defences: a 24-hour waiting period, lockfiles, trusted publishing, and install scripts turned off.
- Starting from chalk, the worm reaches 1,423 packages with no defences and 25 with all four on.
- I checked it against the two real npm worms that have public counts, and the docs say where the model is wrong.

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/wormlab/about/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/wormlab">Code</a>

---

### AegisEye: Face, Eye and Voice Access Control

**2026 · Biometric Security**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-333333?style=flat-square)
![Biometrics](https://img.shields.io/badge/Biometrics-5B3F9E?style=flat-square)

{% include figure.liquid loading="lazy" path="assets/img/projects/aegiseye.png" class="img-fluid rounded z-depth-1" alt="AegisEye: face, eye and voice checks under one scanner line" %}

AegisEye weighs face, eye and voice evidence together, so one spoofed signal isn't enough to get in. The web front end shows a live scanner line while it checks each factor.

<a class="btn btn-sm z-depth-0" role="button" href="https://aegiseye.asuleiman.com/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/AegisEye">Code</a>

---

### FederatedGuard: Privacy-Preserving Machine Learning

**2025 · Applied ML Research**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Federated Learning](https://img.shields.io/badge/Federated_Learning-333333?style=flat-square)
![Privacy](https://img.shields.io/badge/Privacy-176B5B?style=flat-square)

FederatedGuard trains a model across separate clients without ever pulling their raw data into one place. I looked at local updates, aggregation and uneven data across clients, and at what you give up in accuracy and bandwidth to keep the data private.

**Focus:** Distributed training, federated optimization and privacy-aware ML.

---

### PromptShield: Adversarial LLM Testing

**2023 · AI Security Prototype**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LLM Security](https://img.shields.io/badge/LLM_Security-333333?style=flat-square)
![Red Teaming](https://img.shields.io/badge/Red_Teaming-176B5B?style=flat-square)

PromptShield turns hostile and misleading prompts into repeatable test cases, so I can see how a language model handles instruction overrides, injected context and unsafe requests, and run the same tests again after a change.

**Focus:** Prompt injection, model evaluation and adversarial testing.

---

### MalwareMind: Explainable Malware Classification

**2022 · Security & Machine Learning**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Static Analysis](https://img.shields.io/badge/Static_Analysis-333333?style=flat-square)
![Explainable AI](https://img.shields.io/badge/Explainable_AI-176B5B?style=flat-square)

MalwareMind classifies suspicious executables using only what you can pull out of them without running them. Feature attribution shows which parts of the file pushed each decision, so a person can check it.

**Focus:** Executable analysis, classification and explainability.

---

### VoiceTrust AI: Synthetic Speech Detection

**2021 · Audio Machine Learning**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Audio ML](https://img.shields.io/badge/Audio_ML-333333?style=flat-square)
![Signal Processing](https://img.shields.io/badge/Signal_Processing-176B5B?style=flat-square)

VoiceTrust AI looks for the acoustic differences between recorded speech and generated audio, using signal-processing features to tell a real voice from a fake one.

**Focus:** Audio features, synthetic speech detection and classifier evaluation.

---

## Applied Systems & Engineering

### QalaAir: Air-Quality Forecasts for Almaty

**2026 · Data & Forecasting**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_PostGIS-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

{% include figure.liquid loading="lazy" path="assets/img/projects/qalaair.webp" class="img-fluid rounded z-depth-1" alt="QalaAir home page with the PM2.5 reading at the Almaty reference monitor" %}

QalaAir collects PM2.5 from one reference monitor and 36 low-cost sensors in Almaty, plus NOAA weather, and keeps every raw value with its source. It forecasts daily PM2.5 one to three days ahead.

- Seven models, one picked per lead time on validation data: ridge at 24 hours, random forest at 48 and 72.
- It beats a persistence forecast by 8.8%, 23.0% and 19.9% at one, two and three days.
- Forecasts come with 80% conformal intervals, checked over 16 months.
- Quality rules and fault-day detection catch failing sensors. Nothing gets filled in, and the API refuses to forecast from stale data.
- The whole site works in English, Russian and Kazakh, in light and dark.

{% include figure.liquid loading="lazy" path="assets/img/projects/qalaair-forecast.webp" class="img-fluid rounded z-depth-1" alt="QalaAir forecast, history, dark mode, mobile and Kazakh views" %}

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/qalaair/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/QalaAir">Code</a>

---

### Allo: Offline Qur'an Recitation and Hifz

**2026 · Mobile & Web App**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Offline First](https://img.shields.io/badge/Offline_First-333333?style=flat-square)
![AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-A42E2B?style=flat-square)

{% include figure.liquid loading="lazy" path="assets/img/projects/allo.webp" class="img-fluid rounded z-depth-1" alt="Allo site, contact and links section" %}

Allo is a free Qur'an recitation and hifz app that works offline and follows your recitation word by word. I memorized the Qur'an as a boy, so this is the tool I wish I'd had back then.

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/allo/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/allo">Code</a>

---

### KanoLife: Browser-Based Life Simulation

**December 2025 · Full-Stack Engineering**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Simulation](https://img.shields.io/badge/Simulation-176B5B?style=flat-square)

KanoLife is a life simulation in the browser: characters, relationships, jobs, housing and a small economy that changes over time.

The hard part is keeping state consistent. When someone buys an item, accepts a request or levels up a character, the interface and the server have to agree, so the server owns the state and checks every action before it counts.

**Focus:** Backend architecture, persistent state and simulation logic.

---

### AegisHand AI: Gesture-Based Computer Control

**2024 · Computer Vision**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-333333?style=flat-square)

AegisHand AI lets you control a computer with hand gestures through a webcam, and it's built around permission and safety. A gesture has to hold for three frames before it does anything, risky actions are blocked in safe mode, and an emergency stop gives control back at once.

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/aegishand-ai/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/aegishand-ai">Code</a>

---

### AI VoiceForge: Multilingual Voice Assistant

**2025 · Conversational AI**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

A voice-first assistant with local speech recognition, conversation memory and AI replies in eight target languages, including Hausa, Arabic, Kazakh and Russian. Audio, language understanding, memory and replies are separate parts, so I can test or swap each one alone. It's careful with permissions and with people's recorded audio.

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/AI-VoiceForge/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/AI-VoiceForge">Code</a>

---

### RemindAm: Credit Book for Small Shops

**Dart · Flutter**

![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)

A credit book for small shops. It keeps track of who owes what and sends customers a WhatsApp reminder when it's time to pay.

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/RemindAm/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/RemindAm">Code</a>

---

### Face Recognition System

**2023 · Computer Vision & Identity Systems**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Face Recognition](https://img.shields.io/badge/Face_Recognition-333333?style=flat-square)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-176B5B?style=flat-square)

Face detection, feature representation and identity matching. I compared visual features across images and looked at how moving the match threshold trades false matches against missed ones.

**Focus:** Image preprocessing, biometric matching and recognition accuracy.

---

### Live GitHub Profile Card

**2026 · Automation**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

{% include figure.liquid loading="lazy" path="assets/img/projects/profile-card.webp" class="img-fluid rounded z-depth-1" alt="My GitHub profile card: an ASCII portrait with weekly stats" %}

My GitHub profile redraws itself every morning: an animated ASCII portrait, a scanner line and my stats for the week, pulled from the GitHub API and published with signed commits.

<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd">See it on GitHub</a>

---

## Engineering Profiles

Browse my public engineering work and development activity:

[![GitHub](https://img.shields.io/badge/View_GitHub_Profile-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Realavdulmouhd)

[![ORCID](https://img.shields.io/badge/Research_Identifier-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0008-8213-2555)
