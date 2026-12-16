---
layout: post
title: "Manifest에 투자하며 (번역)"
date: 2026-12-16 09:00:00 +0900
author: Sam
lang: ko
categories: [curation]
description: "AI 모델이 유용한 일을 하게 하려면, 그 일을 잘했는지 믿을 만하게 판단할 방법이 필요하다."
source_url: "https://www.a16z.news/p/investing-in-manifest"
source_author: "Martin Casado, Yoko Li, Peter Levine, Sean Cai"
source_name: "a16z"
image: "/assets/images/curation/2026-12-16-hero.jpg"
image_alt: "서로 다른 모양의 블록들이 공통 평가 틀을 통과해 하나의 플랫폼 위에 정렬되는 모습."
---

> 원문: <https://www.a16z.news/p/investing-in-manifest>

---

## a16z가 Manifest의 시드 라운드를 공동 주도한다

AI 모델이 유용한 일을 하게 하려면, 그 일을 잘했는지 믿을 만하게 판단할 방법이 필요하다.

흔히 이 판단은 평가(evaluation)의 형태로 이루어진다. 강화학습(RL)에서는 모델이 과제를 얼마나 잘 수행했는지 평가하고, 그 결과를 보상(reward)으로 표현한다. 모델이 학습하는 동안 이런 평가는 이후의 결정을 이끄는 피드백이 된다.

평가는 에이전트형 소프트웨어 개발의 핵심 요소이기도 하다. 에이전트가 더 많은 코드를 생성할수록, 에이전트 하네스(agent harness)의 변경이 성능을 높였는지 아니면 성능 저하를 일으켰는지 밝혀 주는 평가가 팀의 반복 개선과 빠른 출시를 돕는다.

하지만 AI 평가를 표현하는 공통 형식은 없었다. 연구소, 데이터 공급업체, 엔지니어링 팀마다 같은 과제를 정의하고 실행하는 방식을 따로 만들었다. 게다가 이런 과제를 대규모로 실행하려면 엔지니어들로 구성된 팀이 관리하는 복잡한 인프라가 필요하다. AI의 평가 문제는 전형적인 M × N 문제다. 과제마다 이를 실행하는 모든 하네스에 맞춰 다시 구현해야 했다. 이 복잡성을 줄이는 일이 절실했다.

Harbor가 시장을 장악하기 전까지는 그랬다.

Harbor는 코딩 모델 평가의 사실상 표준인 Terminal-Bench를 만든 팀이 개발했다. 벤치마크를 만들려면 이를 실행할 인프라도 만들어야 했고, 팀은 그 인프라를 누구나 쓸 수 있는 프레임워크로 바꿨다. 현재 Harbor가 매주 처리하는 토큰은 600조 개가 넘고, 그 토큰 사용액은 4억 달러에 이른다. 팀은 이를 기반으로 [Manifest](https://manifest.sh/)라는 회사를 세웠다.

Manifest의 공동 창업자 Alex Shaw, Ryan Marten, Andy Konwinski는 연구 주제를 보는 안목과 엔지니어링 역량, 신속한 실행력을 함께 갖춘 좋은 사례다. Alex는 Laude Institute에서 연구하며 Terminal-Bench와 Harbor를 공동 개발했다. Ryan은 Terminal-Bench 3와 4를 이끌었고 OpenThoughts를 공동으로 이끌었다. 우리가 오랫동안 알고 지낸 Databricks 공동 창업자 Andy Konwinski는 Harbor와 Terminal-Bench 양쪽에 귀중한 조언을 해 왔다. 이들은 오픈소스 기여자 커뮤니티와 함께 이제 이 분야를 규정하는 표준을 내놓았다. 모델과 소프트웨어를 어떻게 평가해야 하는지에 대한 기준도 계속 높이고 있다.

공통 프레임워크가 있으면 과제를 재사용할 수 있다. 그래도 팀에는 과제를 대규모로 실행하는 작업을 함께 수행하고 관리할 방법이 필요하다. 오늘 이들은 Harbor 형식을 바탕으로 환경, 실행 과정(rollout), 결과를 한곳에서 관리하는 Harbor Hub를 출시한다. 이미 많은 기업과 최첨단 AI 연구소가 이 플랫폼을 적극적으로 쓰고 있다. 우리는 Harbor Hub가 대규모 모델 평가를 누구나 활용할 수 있게 해 줄 것이라고 생각한다. [여기](https://manifest.sh/)에서 사용해 볼 수 있다.

우리는 Manifest의 시드 라운드를 공동 주도하고 이사회에 합류하게 되어 기쁘다. 평가 주도 개발(eval-driven development)을 AI를 만드는 방식으로 정착시키려는 Alex, Ryan, Andy와 함께하게 되었다. 차세대 모델에서 무엇이 “잘하는 것”인지 정의하는 데 힘을 보태고 싶다면, Manifest는 채용 중이다.

---

이 뉴스레터는 정보 제공만을 목적으로 하며, 법률·사업·투자·세무 자문으로 삼아서는 안 된다. 또한 이 콘텐츠는 투자 조언이 아니며, a16z 펀드의 투자자나 잠재 투자자가 이용하도록 제공하는 자료도 아니다. 이 뉴스레터에는 다른 웹사이트로 연결되는 링크나 제3자 출처에서 얻은 정보가 포함될 수 있다. a16z는 이런 정보를 독립적으로 검증하지 않았으며, 현재 또는 앞으로도 정확할 것이라고 진술하지 않는다. 제3자 광고가 포함된 경우에도 a16z는 해당 광고를 검토하지 않았고, 광고 내용이나 관련 기업을 지지하지 않는다. 언급되거나 설명된 투자 및 포트폴리오 기업은 a16z가 운용하는 투자 기구의 모든 투자를 대표하지 않는다. 전체 투자 목록은 [https://a16z.com/investment-list/](https://a16z.com/investment-list/)에서 확인할 수 있다. 그 밖의 중요한 정보는 [a16z.com/disclosures](http://a16z.com/disclosures)에 있다. 이전에 수신에 동의했기 때문에 이 뉴스레터를 받고 있으며, 앞으로 받고 싶지 않다면 즉시 구독을 해지할 수 있다.
