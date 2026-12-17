---
layout: post
title: "Fly Sprites를 Datasette Agent의 샌드박스 코드 실행 환경으로 쓰기 (Advent 15일 차) (번역)"
date: 2026-12-17 09:00:00 +0900
author: Sam
lang: ko
categories: [curation]
description: "Fly.io가 샌드박스 제품을 업그레이드한 Sprites 2.0을 공개했다. Datasette Agent에서 이를 사용하는 플러그인을 시연한다."
source_url: "https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/"
source_author: "Simon Willison"
source_name: "Simon Willison’s Weblog"
image: "/assets/images/curation/2026-12-17-hero.jpg"
image_alt: "격리된 공간 안의 톱니바퀴가 흩어진 데이터를 가지런한 블록으로 정리하는 모습"
---

> 원문: <https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/>

---

[Fly Sprites를 Datasette Agent의 샌드박스 코드 실행 환경으로 쓰기 (Advent 15일 차)](https://datasette.io/videos/day-15-fly-sprites). [Fly.io](https://fly.io/)가 오늘 샌드박스 제품 Sprites를 업그레이드한 [Sprites 2.0](https://fly.io/blog/sprites-2/)을 공개했다. Sprites에 대해서는 [지난 1월에 처음 글을 썼다](https://simonwillison.net/2026/Jan/9/sprites-dev/).

나는 [Datasette Agent](https://agent.datasette.io/)에 샌드박스 코드 실행 기능을 추가할 방법을 찾고 있었다. 다양한 데이터를 가져오거나 SQL 쿼리만으로는 표현할 수 없는 데이터 정제 작업을 지원하기 위해서다.

오늘 영상에서는 새로 만든 [datasette-agent-sandbox-sprites](https://github.com/datasette/datasette-agent-sandbox-sprites) 플러그인을 시연한다. 이 플러그인은 내가 구상 중인 범용 추상화 계층 [datasette-agent-sandbox](https://github.com/datasette/datasette-agent-sandbox)의 첫 번째 백엔드다.

이해관계를 밝혀 둔다. Fly.io는 과거에 내 작업을 후원한 적이 있다. 하지만 나는 그와 별개로 Sprites에 기대를 걸고 있으며, 이 영상에 대한 대가는 받지 않았다. 나는 협찬 콘텐츠를 만들지 않는다.
