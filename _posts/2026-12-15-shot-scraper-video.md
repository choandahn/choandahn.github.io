---
layout: post
title: "에이전트가 작업 영상을 만들도록 돕는 shot-scraper video (Datasette 대림절 13일 차) (번역)"
date: 2026-12-15 09:00:00 +0900
author: Sam
lang: ko
categories: [curation]
description: "올해 초, 터미널에서 스크린샷을 찍고 웹페이지를 조작하는 CLI 도구 shot-scraper에 영상 녹화 명령을 추가했다."
source_url: "https://simonwillison.net/2026/Dec/13/shot-scraper-video/"
source_author: "Simon Willison"
source_name: "Simon Willison’s Weblog"
image: "/assets/images/curation/2026-12-15-hero.jpg"
image_alt: "커서가 브라우저 창을 따라 움직이며 웹 작업 과정을 필름으로 남기는 모습"
---

> 원문: <https://simonwillison.net/2026/Dec/13/shot-scraper-video/>

---

[에이전트가 작업 영상을 만들도록 돕는 shot-scraper video (Datasette 대림절 13일 차)](https://www.youtube.com/watch?v=jvSoHC_Phfg). 올해 초, 터미널에서 스크린샷을 찍고 웹페이지를 조작하는 내 CLI 도구 [shot-scraper](https://shot-scraper.datasette.io/)에 `shot-scraper video` 명령을 추가했다.

[shot-scraper video](https://shot-scraper.datasette.io/en/stable/video.html)는 YAML 형식으로 웹사이트에서 수행할 일련의 동작을 정의하고, 그 동작을 실행하는 동안 영상을 녹화한다. 이 형식은 에이전트가 먼저 `shot-scraper video --help` 출력을 읽어 문법을 익힌 뒤 쉽게 작성할 수 있도록 설계했다.
