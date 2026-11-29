---
layout: page
title: Fruit Box bot
description: A side project — reading a puzzle game off the screen and playing it
importance: 1
category: fun
github: https://github.com/cgw0331/Fruit_Box_
---

**Personal project · 2025**

- **Background** — Fruit Box is a browser puzzle where you drag rectangles over numbers summing to ten. I wanted it played for me.
- **My responsibilities** — Everything; it is a solo side project.
- **Action** — The program captures the chosen screen region, reads the 170 digits, computes a move sequence and drives the mouse. I tried a DQN agent first and it scored 50–70, so I dropped it and used a published search algorithm instead. I also tried a pretrained ResNet for digit recognition; because the digits are a fixed, small set of glyphs, plain OpenCV template matching recognized them better than a pretrained model without fine-tuning, and I was not going to build a dataset for this.
- **Result** — A working, distributable Windows program. Writeup and download: [사과 게임 매크로 프로그램]({{ '/blog/2025/fruit-box-macro/' | relative_url }}).
