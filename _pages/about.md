---
layout: archive
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

# About

Hi! I'm Mike, a software engineer working across **AI systems**, **frontier LLM evaluation**, and **mobile systems**. I'm currently a Senior AI Evaluation Engineer at [Surge AI](https://www.surgehq.ai/) and an AI Evaluation Engineer at [Snorkel AI](https://snorkel.ai/), where I design benchmarks, agent evaluations, and machine learning and security tasks used to measure and train frontier AI models.

> "Writing code is becoming increasingly automated. Engineering judgment is a much harder problem to solve."

I also spend a lot of time **running models locally** with MLX, llama.cpp, and Ollama, doing LoRA fine-tuning and quantization, and building agent harnesses with tool calling and MCP.

Before moving to the evaluation side of AI, I spent years building production iOS apps and AI-powered pipelines. I was a **founding engineer at Sitch**, where I built the on-device OCR library that turned raw conversation screenshots into clean, structured data for model training. I've also led iOS development at RypeTech and shipped apps used by tens of thousands of people.

I've completed graduate-level machine learning coursework at **Stanford University**, including CS229 (Machine Learning), CS224n (NLP), and CS329S (ML Systems Design), with CS349M in progress.

You can find my code on [GitHub](https://github.com/mike-depew) and my work history on [LinkedIn](https://www.linkedin.com/in/mike-depew1/).

---
---

# Work

## AI Agent Evaluation at Surge AI

At Surge, I work on the other side of AI: directing and evaluating autonomous coding agents, and building the benchmarks used to make them more reliable. Highlights include:

- Designed and authored **complex software engineering benchmarks** used to evaluate frontier AI coding agents on real-world production systems (Ruby on Rails, PostgreSQL, Redis, background jobs, APIs, and modern web apps)
- Built **adversarial engineering tasks** targeting concurrency, reliability, data integrity, security, performance, and failure recovery
- Developed **deterministic test suites, grading criteria, and evaluation environments** that measure agent correctness beyond surface-level test passing
- Evaluated and regraded **Claude** and other coding agent trajectories, catching subtle implementation failures, unsupported claims, and production reliability risks
- Improved benchmark quality through failure analysis, rubric calibration, reference runs, and automated validation

The work has sharpened how I think about specifications, test coverage, and the gap between what a system claims and what it actually does.

### Writing & Research

1. Surge AI. [**sudo L7: Do Coding Agents Have the Taste and Judgment of Staff Engineers?**](https://surgehq.ai/blog/sudo-l7) Surge AI, 2026. I helped develop this benchmark of 60 expert-designed engineering tasks, where the strongest frontier models scored under 45%.

2. **Depew.** [**267 tests passed. The AI agent still made the wrong engineering decision.**](https://www.linkedin.com/feed/update/urn:li:activity:7516526961830023169/) LinkedIn, 2026. 💡 Why functional correctness and engineering judgment are different problems 💡

3. **Depew.** [**JavaScript Testing Made Brilliant: Embracing WebdriverIO's Benefits.**](https://www.linkedin.com/pulse/4-reasons-webdriverio-great-testing-web-applications-michael-depew-1e) LinkedIn, 2021.

---

## AI Agent Evaluation at Snorkel AI

At Snorkel, I build agent evaluations and training tasks across software engineering, machine learning, and security, used to measure frontier models and help train them to be more capable and reliable.

- Designed and developed **AI agent evaluation tasks** that assess the coding, reasoning, and problem-solving abilities of large language models
- Built **machine learning tasks** and **security tasks** used to evaluate and help train models
- Built realistic software engineering benchmarks on complex production-style codebases, including legacy Ruby on Rails apps, React, PostgreSQL, Redis, and third-party API integrations
- Evaluated coding agents, including **OpenAI Codex** and **Anthropic Claude**, on senior- and principal-level challenges involving concurrency, distributed systems, financial transactions, and application reliability
- Designed adversarial scenarios targeting race conditions, idempotency failures, asynchronous job processing, and inconsistent application state
- Analyzed results to refine benchmark difficulty, scoring methodology, and task specifications

---

## Founding Engineer at Sitch

I was a founding engineer at **Sitch**, an AI-powered dating startup that went on to raise a **Series A and Series B**. Sitch's first check came from the same investor who wrote the first check into **Snapchat**. I worked alongside former Microsoft engineers and the former head of Robinhood's derivatives department.

- Built a **headless Swift library** for OCR that converted SMS and chat screenshots into clean, structured, LLM-ready JSON for model training
- Used Vision, VisionKit, CoreGraphics, and CoreImage, with **fully on-device processing** to keep user data private
- Implemented platform-specific parsing for iMessage, WhatsApp, Instagram, and Snapchat
- Improved downstream LLM data quality with structured speaker attribution and timestamp inference
- Built an XCTest suite to keep the pipeline reliable as the ML and data pipeline evolved

---

## iOS Engineering at RypeTech

At RypeTech, I led iOS development across a restaurant operations platform and a social networking app, working alongside engineers from Google.

- Implemented Apple Pay, OAuth 2.0, biometric authentication, and secure credential storage
- Built real-time features and messaging with Firebase (Firestore, Cloud Functions)
- Designed offline-first data flows with Core Data caching
- Led code reviews, architecture decisions, and junior developer onboarding

---

## Earlier work

- **NAI**: Senior AI Software Engineer (iOS), building an enterprise workforce management app (scheduling, time tracking, payroll) and bridging software and hardware systems in the field
- **Precision Finance Advertising Advisors**: built a high-scale iOS app supporting 30K+ concurrent users, with an MVVM-C architecture using Swift Concurrency and Combine
- **OnFloor (Allegion)**: extended a Flutter app with native Swift for smart building access and elevator systems, and built API and UI test automation
- **Speakerhead Agency**: built React/Node web apps for enterprise clients including BMW
- **Publicis Sapient**: built Appium test suites and Jenkins CI pipelines for an iOS/Android healthcare app

---

# Education

**Stanford University**: Graduate ML coursework (2024 to present)\
CS229 (Machine Learning), CS224n (NLP), CS329S (ML Systems Design), CS349M (in progress)

**University of Cincinnati**: Pre-Medicine (2006 to 2010)

---

# Skills

**Languages:** Swift, Python, TypeScript, JavaScript\
**AI / ML:** PyTorch, Hugging Face, CoreML, CreateML, OCR pipelines, embeddings (Pinecone), prompt engineering\
**LLMs / Agents:** MLX, llama.cpp, Ollama, LoRA fine-tuning, quantization, agent harnesses, tool calling, MCP\
**AI Evaluation:** coding agent evaluation, human feedback for model training, review of AI-generated code, test-driven verification\
**Mobile:** SwiftUI, UIKit, Combine, Core Data, Vision, VisionKit\
**Backend / Data:** Firebase, Node.js, REST, GraphQL, PostgreSQL, SQLite, MongoDB, Redis
