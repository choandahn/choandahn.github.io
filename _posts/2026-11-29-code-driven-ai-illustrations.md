---
layout: post
title: "코드로 만드는 AI 일러스트가 전용 이미지 모델보다 더 쓸모 있다 (번역)"
date: 2026-11-29 09:00:00 +0900
author: Sam
lang: ko
categories: [curation]
description: "2026년 하반기 프론티어 LLM은 코드로 이미지를 만들어 전용 이미지 모델보다 유용하다. Gemini 4 Neon 포스터 사례와 이미지 모델과의 비교."
source_url: "https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/"
source_author: "Simon Willison"
source_name: "Simon Willison's Weblog"
image: "/assets/images/curation/2026-11-29-hero.jpg"
image_alt: "기하학적 구조 선 위에 겹쳐진 편집 가능한 레이어 형태의 추상 일러스트"
---

> 원문: <https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/>

---

2026년 하반기에 나온 프론티어 LLM에서 흥미로운 흐름 하나는 전작들보다 시각 추론과 창의적인 "디자인" 능력이 훨씬 좋아졌다는 점이다. 텍스트 출력 모델에게 2D 이미지를 만들라고 하면([이전에 다룬 3D 모델링의 경우](https://simonwillison.net/2026/Nov/24/llm-inflection-points/#3d-modeling-and-game-development-in-september-october)도 마찬가지다) 쓸만한 결과를 받을 가능성이 높고, 미적으로 인상적인 결과가 나오기도 한다. 가장 중요한 것은, 이런 이미지는 _코드로 정의되기 때문에_ 텍스트 입력·이미지 출력 모델로 반복 편집할 때 생기는 이상한 현상 없이 나(또는 모델)가 추가 편집을 할 수 있다는 점이다.

### Gemini 4 Neon으로 포스터 디자인하기

Gemini 4 Neon의 2D 디자인 실력이 화제라서 AI Studio에서 직접 써보기로 했다. 프롬프트는 이렇게 시작했다:

> `Create an SVG poster promoting the Kakapo recovery project, research details first, make the poster look really cool and give it a 1970s graphic design`

몇 차례 반복이 필요했다. AI Studio는 SVG를 렌더링하지 않아서 모델이 도움 없이는 시각적 실수를 발견할 수 없기 때문이다.

> `Make the kakapo a bit more realistic, especially the face (image search for references)`

이어서:

> \[IMAGE\] `The text here doesn't fit the pill, fix it`

그리고:

> \[IMAGE 2\], \[IMAGE 3\] `Also these`

[전체 트랜스크립트는 여기 있다](https://tools.simonwillison.net/markdown-svg-renderer?url=https%3A%2F%2Fgist.github.com%2Fsimonw%2F0ee45eec7763782019cd20f571e4a7be). 로그인 없이 볼 수 있는 방법으로 세션을 공유하는 방법을 찾지 못해서 AI Studio에서 Markdown으로 내보냈다.

완성된 결과물은 꽤 탄탄하다:

![크림색, 진한 청록, 주황, 노란색으로 된 복고풍 보전 포스터. 상단 텍스트 "★ AOTEAROA NEW ZEALAND • TAONGA CONSERVATION ★", 큰 제목 "KĀKĀPŌ", 배너 "RECOVERY PROGRAMME • PROTECT THE NIGHT PARROT". 중앙에는 회색 부리와 수염 난 얼굴을 가진 통통한 초록 카카포가 빨간 리무 열매가 열린 나뭇가지에 앉아 있고, 뒤로는 별이 빛나는 밤하늘 아치 위에 집중되는 주황과 노란 원. 곡선 텍스트 "★ STRIGOPS HABROPTILUS • WORLD'S ONLY FLIGHTLESS NOCTURNAL PARROT ★". 주황 별모양 배지: "2026 RECORD 325 BIRDS ALIVE UP FROM 51". 아래 세 개 통계: "1995 → 2026 51 TO 325 75-YEAR POPULATION HIGH", "2026 RIMU MAST 90 CHICKS SINGLE-SEASON RECORD", "PREDATOR-FREE 3 ISLANDS WHENUA HOU • PUKENUI • TE KĀKAHU". 하단 배너: "ADOPT A KĀKĀPŌ • KEEP SANCTUARIES WILD", "DOC TE PAPA ATAWHAI & NGĀI TAHU • DOC.GOVT.NZ/KAKAPO".](https://static.simonwillison.net/static/2026/kakapo-poster-neon.webp)

AI Studio는 Google 검색을 돌려서 저 숫자들을 찾았다. 내가 확인해보니 전부 맞다. 가지에 빨간 리무 열매를 넣은 점도 마음에 든다. 리무 열매는 [번식기에 꼭 필요한 먹이](https://www.theguardian.com/world/2026/jan/13/nz-kakapo-mating-season)이기 때문이다.

포스터가 취향에 맞는지와 별개로, 핵심은 모든 요소가 편집 가능하다는 것이다. SVG 안의 텍스트를 직접 고칠 수 있고, Inkscape나 Adobe Illustrator나 [Boxy SVG](https://boxy-svg.com/app)에서 열어 시각적으로 편집할 수도 있다.

### SVG만 있는 게 아니다

SVG 생성에 대한 [잘 기록해 둔 애정](https://simonwillison.net/tags/pelican-riding-a-bicycle/)이 있지만, 그것만 있는 건 아니다. 코딩 에이전트 환경에 연결된 모델은 코드를 실행해서 이미지를 만들 수 있다. 가능성의 범위가 크게 넓어진다. 생성된 이미지 파일, HTML과 CSS, 2D HTML Canvas 요소, Blender 스크립트, WebGPU 셰이더, PDF. 디스크 위의 파일이나 스크립트 출력으로 표현할 수 있는 이미지 메커니즘이라면 코딩 에이전트를 가진 모델이 전부 다룰 수 있다.

최근 [바이브 게임 개발이 폭발적으로 늘어난](https://simonwillison.net/2026/Oct/28/vibe-game-development/) 이유 중 하나도 Claude Opus 5.5, GPT-6 Astra, Gemini 4 Neon 같은 모델이 게임 에셋(3D 모델, 텍스처, 스프라이트 등)을 전부 코드 작성만으로 만들 수 있을 만큼 품질이 좋아졌기 때문이다.

코드로 만든 에셋은, 고치고 재활용하고 리믹스하는 일도 모델이 코드를 더 쓰는 문제로 귀결된다.

### 이미지 모델과 비교하면

대부분의 AI 이미지 생성 도구는 비트맵 그래픽을 직접 출력하는 모델을 쓴다. Stable Diffusion, DALL-E, Midjourney가 그 분야의 초기 선두였다. 지난 15개월 정도 사이에는 Google의 Nano Banana와 OpenAI의 ChatGPT Images 같은 LLM 기반 변종이 나왔다. 이들은 기존 이미지를 편집하고 디테일을 유지하는 데 능숙해졌고, 덕분에 여러 대화 턴에 걸쳐 디자인을 반복해도 엉망이 되지 않는다.

그래도 한계는 있다. 확대해서 보면 드러나는 이상한 글리치가 생긴다. 텍스트 모양을 모델이 직접 출력하기 때문에 실제 폰트 기반 타이포그래피 시스템에서 얻을 수 있는 일관성은 보장되지 않는다.

또한 본질적으로 평면적이다. 바꾸고 싶은 내용을 텍스트로 설명하거나 이미지에 주석을 그려서 전달할 수는 있지만, 개별 요소나 레이어를 직접 조작해서 원하는 대로 정확히 만들 수는 없다.

**업데이트**: 이 글을 쓴 뒤에 내가 몰랐던 혁신이 있었다. 예컨대 [Ideogram 4.0](https://ideogram.ai/models/4.0/)은 구조화된 JSON 프롬프팅을 통한 "bounding-box layout control"을 제공한다고 주장한다.

코드로 생성한 이미지는 이 문제들을 전부 해결한다.

사진처럼 사실적인 이미지를 만든다면 전용 이미지 모델도 여전히 제 몫을 한다. 하지만 내가 주로 신경 쓰는 것들, 즉 설명용 다이어그램, 편집 가능한 포스터 디자인, UI 컴포넌트, 시각화, 게임 에셋에는 코드 기반 이미지가 더 나은 선택이라고 느낀다.

### Anthropic이 불리하다고 생각했었다

Nano Banana와 ChatGPT Images가 나왔을 때 나는 Anthropic에게 심각한 제품 공백이 생겼다고 생각했다.

OpenAI와 Google은 둘 다 제품군에 훌륭한 이미지 생성 모델을 갖고 있었다. 생성형 비디오 모델도 있었다. Google은 아직 Veo와 [Omni](https://deepmind.google/models/gemini-omni/)를 갖고 있고, OpenAI는 [Sora를 종료했다](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation).

비즈니스 세계는 여전히 PowerPoint로 돌아가기 때문에, 기업 계약을 팔 때 훌륭한 이미지 생성 모델이 많은 고객에게 기대되는 기능일 거라고 봤다.

요즘 Claude는 시각적으로 매력적인 프레젠테이션과 웹사이트 디자인을 문제없이 만들어내고, [Claude Design](https://claude.com/product/design)은 완전한 디자인 시스템 플랫폼을 제공한다. 전부 코드 기반 이미지로 만들어진 것이다!

이건 [bitter lesson](https://en.wikipedia.org/wiki/Bitter_lesson)의 또 다른 변형처럼 느껴진다. 나는 디자인 문제를 가진 고객을 위해 전문 이미지 모델이 필요하다고 확신했다. 알고 보니 텍스트 출력 LLM들이 코드를 작성해 시각 디자인을 처리할 수 있을 때까지 계속 좋아지고 있었다.
