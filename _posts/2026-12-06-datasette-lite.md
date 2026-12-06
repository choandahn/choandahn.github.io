---
layout: post
title: "Datasette Lite로 WebAssembly에서 Datasette 실행하기 (Datasette 어드벤트 4일 차) (번역)"
date: 2026-12-06 09:00:00 +0900
author: Sam
lang: ko
categories: [curation]
description: "Datasette Lite는 WebAssembly와 Pyodide를 통해 서버용 Python 웹 애플리케이션 Datasette를 브라우저 안에서 실행한다."
source_url: "https://simonwillison.net/2026/Dec/4/datasette-lite/"
source_author: "Simon Willison"
source_name: "Simon Willison’s Weblog"
---

> 원문: <https://simonwillison.net/2026/Dec/4/datasette-lite/>

---

[Datasette Lite로 WebAssembly에서 Datasette 실행하기 (Datasette 어드벤트 4일 차)](https://www.youtube.com/watch?v=NbAp4H3FQms). [lite.datasette.io](https://lite.datasette.io/)의 Datasette Lite는 WebAssembly와 [Pyodide](https://pyodide.org/) 덕분에 서버용 Python 웹 애플리케이션 Datasette를 전부 브라우저 안에서 실행한다. 이 도구로 무엇을 할 수 있고 왜 유용한지 소개하는 영상이다.

[2019년 다람쥐 개체수 조사](https://2019.thesquirrelcensus.com/) 데이터도 등장한다! [Datasette Lite의 지도에서 이 다람쥐들을 볼 수 있다](https://lite.datasette.io/?ref=main&csv=https%3A%2F%2Fraw.githubusercontent.com%2Frfordatascience%2Ftidytuesday%2Fmain%2Fdata%2F2019%2F2019-10-29%2Fnyc_squirrels.csv&install=datasette-maplibre#/data/nyc_squirrels?_facet=primary_fur_color&_facet=highlight_fur_color&_facet=eating#map=12.5/40.78343/-73.96661).

도구가 지원하는 여러 옵션의 자세한 설명은 [Datasette Lite 문서](https://github.com/simonw/datasette-lite/blob/main/README.md)를 참고하면 된다.

[영상 재생: Datasette Lite로 WebAssembly에서 Datasette 실행하기](https://www.youtube.com/watch?v=NbAp4H3FQms)
