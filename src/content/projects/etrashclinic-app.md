---
title: "E-Trash Clinic (Android App)"
description: "The Android client for E-Trash Clinic, a waste-management app where users submit waste, track prices and read recycling content."
date: 2024-08-06
tags: ["Mobile", "Sustainability"]
tech: ["Kotlin", "Android", "Retrofit", "DataStore"]
featured: false
draft: false
links:
  - label: "Source Code"
    url: "https://github.com/jeremia49/etrashclinic-apk"
---

## Overview

The **Android client** for **E-Trash Clinic**, a waste-management ("trash clinic") platform. Users can submit waste (sampah), see per-category unit prices, browse informational articles, and view product results — all backed by the [E-Trash Clinic server](https://github.com/jeremia49/etrashclinic-server).

## Under the hood

- **Retrofit** API layer talking to the Laravel backend.
- **DataStore** for FCM tokens, onboarding state, and user session.
- Data models for auth, articles, waste categories, pricing, and results.
