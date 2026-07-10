---
title: "Fokus Teropong (Android App)"
description: "An Android app for songket/weaving motif inference — capture an image, run on-device detection, and browse history of saved motifs."
date: 2024-05-27
tags: ["Mobile", "AI/ML", "Computer Vision", "Culture"]
tech: ["Kotlin", "Android", "TensorFlow Lite"]
featured: false
draft: false
links:
  - label: "Source Code"
    url: "https://github.com/jeremia49/FokusTeropong"
---

## Overview

**Fokus Teropong** is an Android app built around **motif detection** (the code centres on a "pucuk rebung" songket weaving motif). Users capture an image, run on-device inference, pick a motif, and keep a history of saved results.

## Under the hood

- Activities for capture/inference, motif selection, and browsing history.
- A networking module (Retrofit-style) plus an image-loader module wired via DI.
- Local persistence of the last saved result.

## Related

Pairs with the [Fokus Teropong Server](https://github.com/jeremia49/FokusTeropongServer), which runs the anomaly/motif detection model. Part of a PKM (student creativity program) project.
