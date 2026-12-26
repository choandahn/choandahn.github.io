---
layout: post
title: "내가 Datasette 플러그인을 만들고 배포하는 방법 (Datasette 어드벤트 25일차) (번역)"
date: 2026-12-26 09:00:00 +0900
author: Sam
lang: ko
categories: [curation]
description: "datasette-plugin cookiecutter 템플릿과 GitHub Actions, Claude Code로 새 Datasette 플러그인을 만들고 배포하는 전 과정."
source_url: "https://simonwillison.net/2026/Dec/25/building-datasette-plugins/"
source_author: "Simon Willison"
source_name: "Simon Willison's Weblog"
image: "/assets/images/curation/2026-12-26-hero.jpg"
image_alt: "데이터베이스 격자에 플러그인 모듈이 끼워지고 작은 파란색 차트가 이어지는 모습."
---

> 원문: <https://simonwillison.net/2026/Dec/25/building-datasette-plugins/>

---

[내가 Datasette 플러그인을 만들고 배포하는 방법 (Datasette 어드벤트 25일차)](https://datasette.io/videos/day-25-building-datasette-plugins). [datasette-plugin cookiecutter 템플릿](https://github.com/simonw/datasette-plugin)과 GitHub Actions를 사용하고 Claude Code의 도움도 조금 받아, 새 Datasette 플러그인을 만들고 배포하는 나의 전 과정을 담았다.

영상에서 만든 플러그인은 [datasette-sparklines](https://github.com/datasette/datasette-sparklines)다. 숫자로 이루어진 JSON 배열을 작은 인라인 차트로 바꿔 준다. [PyPI에 올라와 있으며](https://pypi.org/project/datasette-sparklines/), [Datasette Lite에서 직접 써 볼 수 있다](https://simonwillison.net/u/13n).
