---
layout: page
title: projects
permalink: /projects/
description: Security tools, machine learning systems and apps I've built.
nav: true
nav_order: 4
horizontal: false
---

Some of these tools are research tools whilst others are applications. Each tool has a web-page describing it and the code is available on GitHub. Data used comes from each project’s GitHub repository.

## Security & AI Research

### SentinelAI: Intrusion Detection That Admits What It Misses

**2026 · Security Research**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

{% include figure.liquid loading="lazy" path="assets/img/projects/sentinelai.png" class="img-fluid rounded z-depth-1" alt="SentinelAI pipeline: packets are decoded (using C++)  and passed through a flow-table, then a calibrated model produces alerts (with SHAP-based explanations) for SentinelAI" %}

Most intrusion detection tools perform well on the data that they were trained on but do not work well on an actual network. Instead of concealing this problem, I developed SentinelAI.


• Logistic regression, random forest and LightGBM models (for CSE-CIC-IDS2018) – isotonic calibration and thresholds are determined using only validation data.

• Data is split by time and ‘held out’ for a day – therefore test data does not leak into the training data.

• Detection events (with a policy to determine event severity) and TreeSHAP explanations are produced from model scores. An analyst analyses these using a SQLite-supported web-console.

• A C++ Ethernet, VLAN, IPv4, IPv6, TCP, UDP and ICMP packet decoder (with PCAP/PCAPNG support) and flow table is used. Code is fuzzed and compiled (with sanitizers) as part of Continuous Integration.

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

QazaqShield analyses e-mails and web-links to detect phishing, fraudulent and social engineering attacks. QazaqShield can analyse Kazakh, Russian and English (as well as a combination of Kazakh and Russian) – as people actually use them. For each analysed item QazaqShield provides an assessment of its risk, information to support this assessment and recommendations.

- **293 out of 336** scam ‘templates’ (developed following freezing of the rules) were identified.
- 19 rules (associated with MITRE ATT&CK) are used.
- QazaqShield recognises zero-width and bi-directional characters, multi-script text and Latin characters embedded within Cyrillic text as well as spaced letters.
- Web-links undergo analysis (without being opened) for homograph, IDN and similar domain names.
- Analysts can export information (in STIX 2.1 format) and create layers for ATT&CK Navigator. Encrypted information is deleted 30 days after analysis.

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/QazaqShield-AI/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/QazaqShield-AI">Code</a>

---

### WormLab: How Far Could an npm Worm Spread?

**2026 · Supply-Chain Security**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

{% include figure.liquid loading="lazy" path="assets/img/projects/wormlab.webp" class="img-fluid rounded z-depth-1" alt="WormLab map of a simulated outbreak that started at chalk, with the waiting period switched on" %}

Select an npm package and assume that the owners’ account has been stolen. Observe how far a worm can propagate across the npm dependency graph. Then enable a defence and re-run the worm.

- There are 21,637 npm packages within the graph.
- Each experiment is repeated 2,000 times for 4 different defences (24hrs, lock files, trusted publishing and disabled install scripts).
- Starting from ‘chalk’, 1,423 packages can be reached without any defences being enabled and only 25 with all 4 defences enabled.
- I analysed this against 2 actual npm worms (with publicly available statistics) and the documentation indicates where our model differs.

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/wormlab/about/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/wormlab">Code</a>

---

### AegisEye: Face, Eye and Voice Access Control

**2023 · Biometric Security**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-333333?style=flat-square)
![Biometrics](https://img.shields.io/badge/Biometrics-5B3F9E?style=flat-square)

{% include figure.liquid loading="lazy" path="assets/img/projects/aegiseye.png" class="img-fluid rounded z-depth-1" alt="AegisEye: face, eye and voice checks under one scanner line" %}

AegisEye analyses face, eye and voice information. A single faked signal will not allow someone to access a system. Whilst analysing these data, a scanning line is displayed on a web page.

<a class="btn btn-sm z-depth-0" role="button" href="https://aegiseye.asuleiman.com/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/AegisEye">Code</a>

---

### FederatedGuard: Privacy-Preserving Machine Learning

**2025 · Applied ML Research**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Federated Learning](https://img.shields.io/badge/Federated_Learning-333333?style=flat-square)
![Privacy](https://img.shields.io/badge/Privacy-176B5B?style=flat-square)

FederatedGuard learns a model using information from multiple clients – without bringing that information together. I analysed information and data (and differences in data) across clients, and considered what is lost in terms of both accuracy and network usage in order to maintain data privacy.

**Focus:** Distributed learning and federated learning; privacy aware machine learning.

---

### PromptShield: Adversarial LLM Testing

**2023 · AI Security Prototype**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LLM Security](https://img.shields.io/badge/LLM_Security-333333?style=flat-square)
![Red Teaming](https://img.shields.io/badge/Red_Teaming-176B5B?style=flat-square)

PromptShield converts malicious and incorrect prompts into test examples. I can then analyse how a language model deals with overriding prompts, added information and unsafe requests. The same tests can be re-run following changes to the model.

**Focus:** PPrompt injection; model and adversarial testing.

---

### MalwareMind: Explainable Malware Classification

**2022 · Security & Machine Learning**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Static Analysis](https://img.shields.io/badge/Static_Analysis-333333?style=flat-square)
![Explainable AI](https://img.shields.io/badge/Explainable_AI-176B5B?style=flat-square)

MalwareMind analyses executable files (without executing them) to determine whether they are suspicious. Feature-based analysis identifies which sections of an executable contributed to a particular decision – enabling a person to review these decisions.

**Focus:** Executable analysis, and classification; explainable AI.

---

### VoiceTrust AI: Synthetic Speech Detection

**2021 · Audio Machine Learning**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Audio ML](https://img.shields.io/badge/Audio_ML-333333?style=flat-square)
![Signal Processing](https://img.shields.io/badge/Signal_Processing-176B5B?style=flat-square)

VoiceTrust AI analyses both real and synthetically generated voices to identify differences between them. Signal processing features are used to distinguish real and fake voices

**Focus:** Audio features; synthetic voice and classifier analysis.

---

## Applied Systems & Engineering

### QalaAir: Air-Quality Forecasts for Almaty

**2025-26 · Data & Forecasting**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_PostGIS-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

{% include figure.liquid loading="lazy" path="assets/img/projects/qalaair.webp" class="img-fluid rounded z-depth-1" alt="QalaAir home page with the PM2.5 reading at the Almaty reference monitor" %}

QalaAir gathers PM2.5 information (from 1 ‘reference’ and 36 ‘low-cost’ sensors) in Almaty, as well as NOAA meteorological information. All data is stored with its origin. QalaAir provides 1-3 day-ahead PM2.5 forecasts.

- Seven different models (one model selected for each lead-time from validated data) are used – ridge (24h), random forest (48h and 72h).
- QalaAir outperforms a persistence model by 8.8%, 23.0% and 19.9% for 1, 2 and 3 day forecasts respectively.
- 80% ‘conformal’ prediction intervals accompany the forecasts (data has been analysed for 16 months).
- Quality and ‘faulty day’ procedures identify non-working sensors. No data is imputed and the QalaAir API will not produce forecasts from old data.
- The QalaAir web-site is available in English, Russian and Kazakh – both in light and dark modes.

{% include figure.liquid loading="lazy" path="assets/img/projects/qalaair-forecast.webp" class="img-fluid rounded z-depth-1" alt="QalaAir forecast, history, dark mode, mobile and Kazakh views" %}

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/qalaair/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/QalaAir">Code</a>

---

### Allo: Offline Qur'an Recitation and Hifz

**Mobile & Web App**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Offline First](https://img.shields.io/badge/Offline_First-333333?style=flat-square)
![AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-A42E2B?style=flat-square)

{% include figure.liquid loading="lazy" path="assets/img/projects/allo.webp" class="img-fluid rounded z-depth-1" alt="Allo site, contact and links section" %}

Allo is a free Qur'an recitation and hifz app that works offline and follows your recitation word by word. I memorized the Qur'an as a boy, so this is the tool I wish I'd had back then.

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/allo/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/allo">Code</a>

---

### KanoLife: Browser-Based Life Simulation

**Full-Stack Engineering**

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

AegisHand enables users to control their computer (via a webcam) using hand movements. Three consecutive frames of a hand movement are required before AegisHand performs an action. Risky operations are restricted in ‘safe’ mode and an ‘emergency stop’ returns control to the user immediately.

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/aegishand-ai/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/aegishand-ai">Code</a>

---

### AI VoiceForge: Multilingual Voice Assistant

**2025 · Conversational AI**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

An ‘voice-first’ assistant provides localised speech recognition, and stores information relating to conversations. AI-generated responses are available in 8 languages (including Hausa, Arabic, Kazakh and Russian). Audio, speech analysis, conversation information and responses can all be individually analysed and replaced. Appropriate permissions and an individual’s audio information are both carefully managed.

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/AI-VoiceForge/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/AI-VoiceForge">Code</a>

---

### RemindAm: Credit Book for Small Shops

**Dart · Flutter**

![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)

A credit management tool for small businesses records who owes what and sends a WhatsApp message to customers to remind them to make payments.

<a class="btn btn-sm z-depth-0" role="button" href="https://portfolio.asuleiman.com/RemindAm/">See the project</a>
<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd/RemindAm">Code</a>

---

### Face Recognition System

**2023 · Computer Vision & Identity Systems**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Face Recognition](https://img.shields.io/badge/Face_Recognition-333333?style=flat-square)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-176B5B?style=flat-square)

Face detection, feature representation and identity matching. I analysed features from a range of images and examined how changing the matching criterion affects the numbers of false and missed matches.

**Focus:** Image pre-processing; biometric and recognition analysis.

---

### Live GitHub Profile Card

**Automation**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

{% include figure.liquid loading="lazy" path="assets/img/projects/profile-card.webp" class="img-fluid rounded z-depth-1" alt="My GitHub profile card: an ASCII portrait with weekly stats" %}

My GitHub profile is re-generated each morning – including an animated ‘ASCII’ picture, a scanning line and weekly statistics (from the GitHub API) – and is published using signed commits.

<a class="btn btn-sm z-depth-0" role="button" href="https://github.com/Realavdulmouhd">See it on GitHub</a>

---

## Engineering Profiles

Browse my public engineering work and development activity:

[![GitHub](https://img.shields.io/badge/View_GitHub_Profile-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Realavdulmouhd)

[![ORCID](https://img.shields.io/badge/Research_Identifier-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0008-8213-2555)
