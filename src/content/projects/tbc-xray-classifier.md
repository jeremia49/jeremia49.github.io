---
title: "Pulmonary TB X-Ray Classifier"
description: "A Streamlit web app that classifies chest X-rays as tuberculosis-positive or negative using an SVM model. Digital image processing group project."
date: 2025-11-28
tags: ["AI/ML", "Computer Vision", "Healthcare"]
tech: ["Python", "Streamlit", "scikit-learn", "SVM", "Pillow"]
featured: false
draft: false
links:
  - label: "Source Code"
    url: "https://github.com/jeremia49/pacd-tbc-deploy"
---

## Overview

A **Streamlit** web application that classifies chest X-ray images to indicate whether a lung shows signs of **tuberculosis (TBC)** or not. Users upload a JPG/PNG X-ray and the app runs a trained **SVM** model (`svm.joblib`) over the preprocessed image and returns the prediction.

## How it works

1. The image is loaded and converted to RGB with Pillow.
2. A preprocessing step normalises and prepares the image for the model.
3. An SVM classifier produces the TB / non-TB prediction, shown in the browser.

## Context

Built as a group project for the **Digital Image Processing (PACD)** course.
