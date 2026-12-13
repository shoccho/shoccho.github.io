---
title: "NoMoreSoyFace"
summary: "A Chrome and Firefox extension that detects faces and people in YouTube thumbnails and blurs them locally, so the page can be read by title rather than by expression."
repo: "https://github.com/shoccho/NoMoreSoyFace"
tags: ["JavaScript", "browser extension", "on-device ML"]
details: "A content script watches YouTube for thumbnails and queues candidates to a single shared background context where the models run: an offscreen document under Manifest V3 on Chrome, a persistent background page on Firefox. Detection uses face-api.js for faces and age/gender, and TensorFlow.js COCO-SSD for people, with a CSS blur applied so page layout is untouched."
highlights:
  - "On-device inference with no uploaded images, analytics, or telemetry"
  - "One shared model instance instead of loading models per tab"
  - "Thumbnail cache to avoid reprocessing the same image"
  - "Adjustable detection thresholds and filtering modes"
  - "Same content and popup code across Manifest V3 and V2"
weight: 6
---
