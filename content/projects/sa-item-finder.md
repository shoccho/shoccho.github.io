---
title: "ItemFinder for GTA: San Andreas"
summary: "An ASI plugin in C++ that marks the spray tags still left to find on the radar and pause map, read from the game's live tag manager."
repo: "https://github.com/shoccho/SA-Item-Finder"
tags: ["C++", "game modding", "reverse engineering"]
details: "ItemFinder reads the running game's tag manager and creates radar blips only for tags that are not fully sprayed, so completed tags disappear as they are finished. It clears stale blips near tag positions before creating the current set, and needs neither CLEO nor ModLoader."
highlights:
  - "Reads live game state in process rather than a static coordinate list"
  - "Blips track save progress and clean up after older builds"
  - "F7 toggles markers on and off in game"
  - "No CLEO or ModLoader dependency; 32-bit MinGW build"
weight: 9
---
