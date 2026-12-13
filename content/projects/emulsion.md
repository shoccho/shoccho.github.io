---
title: "Emulsion"
summary: "Film-inspired picture styles for the Canon EOS R100, browsed in the web app and written straight to the camera over a USB cable."
repo: "https://github.com/shoccho/emulsion"
tags: ["TypeScript", "WebUSB", "photography"]
details: "Fujifilm shooters trade film simulation recipes; Canon bodies have three User Defined picture style slots that can hold a similar look, but no shared library for them and little awareness that the slots exist. Emulsion is that library. It ships 28 ready-made looks and a set of recipes, and talks to the camera with PTP over WebUSB using Canon vendor commands to read and write the User Defined slots and camera-wide settings."
highlights:
  - "Camera control from the browser over WebUSB and PTP"
  - "28 looks plus recipes, each translated to what the R100 can actually do"
  - "Style editor built on hue bands, tone, and split toning"
  - "Backs up each slot, reads the write back, and reports verified only on a byte-for-byte match"
  - "Ships no vendor key material, enforced by a build check"
linksTitle: "Links"
links:
  - label: "shoccho.github.io/emulsion"
    url: "https://shoccho.github.io/emulsion/"
    note: "live web app"
weight: 1
---
