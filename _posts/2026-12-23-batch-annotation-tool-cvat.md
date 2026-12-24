---
layout: post
permalink: /posts/batch-annotation-tool-cvat/
title: "Batch annotation tool for semi-auto annotation for CVAT"
date: 2026-12-23
author: "AI4DeepSea Team"
category: "Research"
image: "/assets/images/batch-annotation-tool.webp"
excerpt: "Automated frame extraction from ROV imagery and video using YOLO and SAM for CVAT-compatible label export."
---

Automated annotation can reduce repetitive work when preparing large collections of underwater images. This workflow focuses on extracting frames from ROV imagery and video, using object-detection and segmentation assistance, and preparing annotations for review in CVAT.

## Workflow overview

1. Select useful frames from underwater video.
2. Run the available detection and segmentation models to propose annotations.
3. Review and correct the proposed labels.
4. Export the reviewed annotations in a CVAT-compatible format.

## Why annotation review matters

Model-assisted labels are proposals, not ground truth. Every annotation should be checked for object coverage, class assignment, and consistency before it is used for model training or evaluation.

## Project context

The tool supports AI4DeepSea's broader workflow for preparing annotated underwater imagery for computer-vision research.
