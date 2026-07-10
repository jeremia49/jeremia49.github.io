---
title: "GreenCure — Herbal Health Consultation App"
description: "A Flutter mobile app for herbal medicine information, tutorials, recipes and a plant gallery, with an AI consultation feature backed by a Laravel API."
date: 2025-10-28
tags: ["Mobile", "Web", "AI/ML", "Healthcare"]
tech: ["Flutter", "Dart", "Laravel", "PHP", "REST API"]
featured: false
draft: false
links:
  - label: "Source Code"
    url: "https://github.com/jeremia49/GreenCure"
---

## Overview

**GreenCure** is a **Flutter** mobile app that provides information about herbal medicine — how to prepare remedies, recipes, and a plant gallery — plus an **AI-powered consultation** feature. It is backed by a **Laravel** REST API server.

## Features

- **Authentication** — login, registration, password reset, and profile management.
- **Tutorials** — step-by-step guides for herbal teas, tinctures, and natural compresses.
- **Herbal recipes** — ginger & turmeric brews, mint-lemon detox, lavender relaxation syrup, with ingredients and steps.
- **Consultation** — herbal-expert contact and interactive AI chat.
- **Plant gallery** — a browsable catalogue of herbal plants.

## Architecture

- `greencure` — the Flutter client (Android, iOS, web, desktop targets).
- `greencure-server` — the Laravel backend exposing the documented API, integrating a DeepSeek-based AI endpoint for consultation.
