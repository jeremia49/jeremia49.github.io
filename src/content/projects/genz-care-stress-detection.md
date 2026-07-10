---
title: "Gen-Z Care — Stress Detection App"
description: "An Android app (\"Gen-Z Care\") that estimates stress from facial analysis and a questionnaire, using an on-device TensorFlow model and sensor data."
date: 2024-02-22
tags: ["Mobile", "AI/ML", "Computer Vision", "Health"]
tech: ["Kotlin", "Android", "TensorFlow Lite", "CameraX", "Room"]
featured: false
draft: false
links:
  - label: "Source Code"
    url: "https://github.com/jeremia49/StressDetectionApp"
---

## Overview

**Gen-Z Care** is an Android app that estimates a user's stress level. It combines **on-device facial analysis** (via CameraX and a TensorFlow Lite model) with a **questionnaire flow**, storing sensor readings and results locally.

## Under the hood

- **CameraX + face analyzer** for real-time facial capture and inference.
- **TensorFlow module** wired through dependency injection for the ML model.
- **Room database** persisting sensor entities and results.
- A guided flow: setup camera → questionnaire → result screen with the computed assessment.
