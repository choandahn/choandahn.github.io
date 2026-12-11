---
layout: post
title: "Datasette 안에서 Qwen 같은 로컬 LLM으로 데이터 분석과 맞춤형 앱 만들기 (Advent 9일 차) (번역)"
date: 2026-12-11 09:00:00 +0900
author: Sam
lang: ko
categories: [curation]
description: "datasette-llama-server는 Datasette에서 로컬 모델을 실행하고 Datasette Agent로 프롬프트를 보낼 수 있게 해주는 새 플러그인이다."
source_url: "https://simonwillison.net/2026/Dec/9/running-local-llms/"
source_author: "Simon Willison"
source_name: "Simon Willison’s Weblog"
image: "/assets/images/curation/2026-12-11-hero.jpg"
image_alt: "노트북 안의 데이터베이스와 차트로 로컬 AI의 데이터 분석을 표현한 일러스트"
---

> 원문: <https://simonwillison.net/2026/Dec/9/running-local-llms/>

---

[Datasette 안에서 Qwen 같은 로컬 LLM으로 데이터 분석과 맞춤형 앱 만들기 (Advent 9일 차)](https://www.youtube.com/watch?v=_cUd4W6HMXI). [datasette-llama-server](https://github.com/datasette/datasette-llama-server)는 Datasette용으로 새로 나온 플러그인이다. [llama.cpp](https://github.com/ggml-org/llama.cpp)의 `llama-server`를 하위 프로세스로 실행해 로컬 모델을 제공하고, [Datasette Agent](https://agent.datasette.io/)를 통해 이 모델에 프롬프트를 보낼 수 있게 해준다.

이 영상에서는 새 플러그인으로 [Qwen 3.5 4B](https://huggingface.co/Qwen/Qwen3.5-4B)(2.7 GB)와 [Qwen 4 35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)(58.8 GB)를 각각 실행한다. 두 모델로 Datasette 안의 데이터를 탐색하고 질문에 답하며, [Datasette Apps](https://github.com/datasette/datasette-apps)를 이용해 맞춤형 대시보드까지 만드는 과정을 시연한다.

로컬 모델이므로 모델 자체를 설치하고 나면 이 모든 작업을 완전히 오프라인으로 실행할 수 있다.

필요한 플러그인과 함께 Datasette를 시작하기 위해 내 Mac에서 실행한 명령은 다음과 같다. `llama-server`도 함께 포함되어 있다.

```
uvx --with datasette-apps \
  --with datasette-llama-server-mac \
  --with datasette-agent \
  datasette content.db --root --internal internal.db
```

내가 사용한 `content.db` 데이터베이스는 다음 명령으로 내려받을 수 있다.

```
wget https://datasette.io/content.db
```

[영상 재생: Datasette 안에서 Qwen 같은 로컬 LLM으로 데이터 분석과 맞춤형 앱 만들기 (Advent 9일 차)](https://www.youtube.com/watch?v=_cUd4W6HMXI)
