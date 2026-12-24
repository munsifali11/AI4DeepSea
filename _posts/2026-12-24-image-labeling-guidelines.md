---
layout: post
permalink: /posts/image-labeling-guidelines/
title: "Key Points to Consider for Labeling Images"
date: 2026-12-24
author: "AI4DeepSea Team"
category: "Research"
image: "/assets/images/fish-labeling-example.webp"
excerpt: "In each image label every fish. If an object appears in any image/frame, it must be labeled every time (do not leave any fish unlabeled)."
---

Consistent annotations are essential for reliable object-detection training and evaluation. The central rule for this dataset is simple: **if a fish is visible in an image or video frame, it must be labelled in that frame.**

## Annotation checklist

- Label every visible fish, including small or partially visible individuals when they can be identified as objects.
- Do not leave a visible fish unlabelled simply because the same individual appeared in another frame.
- Apply class names consistently across the dataset.
- Check bounding boxes so that they cover the target object appropriately.
- Review difficult cases and ambiguous labels before exporting the annotations.

## Why consistency matters

Missing objects create incomplete supervision and can teach a detector to ignore organisms that are present. Consistent labelling across frames helps make the training data more reliable and the evaluation more meaningful.
