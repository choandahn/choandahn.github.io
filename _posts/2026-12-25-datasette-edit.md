---
layout: post
title: "Datasette Edit (Datasette 대림절 23일 차) (번역)"
date: 2026-12-25 09:00:00 +0900
author: Sam
lang: ko
categories: [curation]
description: "Datasette Edit는 SQLite 데이터베이스 파일을 만들고 수정하고 정리할 수 있는 새로운 Datasette 사용 방식이다."
source_url: "https://simonwillison.net/2026/Dec/23/datasette-edit/"
source_author: "Simon Willison"
source_name: "Simon Willison’s Weblog"
image: "/assets/images/curation/2026-12-25-hero.jpg"
image_alt: "브라우저 창 안의 데이터베이스와 연필로 로컬 데이터 편집을 표현한 삽화"
---

> 원문: <https://simonwillison.net/2026/Dec/23/datasette-edit/>

---

[Datasette Edit (Datasette 대림절 23일 차)](https://www.youtube.com/watch?v=gC27QLuCSAA). [edit.datasette.io](https://edit.datasette.io/)에서 사용할 수 있는 Datasette Edit는 SQLite 데이터베이스 파일을 만들고 수정하고 정리할 수 있는 새로운 Datasette 사용 방식이다.

Datasette Edit는 WebAssembly와 Pyodide를 이용해 브라우저에서 Datasette를 실행하는 [Datasette Lite](https://lite.datasette.io/)에서 발전했다. 편집 도구를 전부 브라우저 안에서 실행해 파일을 비공개로 다룰 수 있게 하는 것이 새로운 목표다.

원한다면 AI를 활용한 데이터 탐색과 정리 기능도 사용할 수 있다. 이 기능은 기존 [OpenRouter](https://openrouter.ai/) 계정에 연결되는 [Datasette Agent](https://agent.datasette.io/) 백엔드를 사용한다.
