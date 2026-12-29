---
layout: post
permalink: /posts/transfer-learning-underwater/
title: "Transfer learning for underwater images"
date: 2026-12-22
author: "AI4DeepSea Team"
category: "Research"
image: "/assets/images/transfer-learning-underwater.webp"
excerpt: "Adapting pre-trained vision backbones to low-light, turbid deep-sea ROV imagery for benthic organism detection."
---

Underwater imagery presents a challenging visual domain for computer-vision systems. Low illumination, turbidity, colour attenuation, suspended particles, and differences between cameras and survey conditions can make it difficult to transfer models trained on conventional images.

## Research motivation

Transfer learning provides a practical starting point by adapting a model with pre-trained visual representations to the target underwater dataset. The goal is to make better use of available labelled imagery while accounting for the appearance of deep-sea ROV observations.

## Application to marine imagery

For benthic organism detection, model development should consider the diversity of species, object scale, visibility, background complexity, and class imbalance. Evaluation should use a clearly separated test set that reflects the intended deployment conditions.

## Project context

This research direction contributes to AI4DeepSea's work on computer vision for underwater observation and marine biodiversity monitoring.
