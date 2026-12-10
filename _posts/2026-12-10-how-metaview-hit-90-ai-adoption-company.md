---
layout: post
title: "메타뷰는 어떻게 전사 AI 활용률 90%를 달성했나: CTO 닉 메이휴 (번역)"
date: 2026-12-10 09:00:00 +0900
author: Sam
lang: ko
categories: [curation]
description: "메타뷰 CTO 닉 메이휴가 1년도 안 돼 전사 AI 활용률을 20% 미만에서 90% 가까이 끌어올린 도구와 운영 방식을 소개한다."
source_url: "https://www.lennysnewsletter.com/p/how-metaview-hit-90-ai-adoption-company"
source_author: "Claire Vo"
source_name: "Lenny's Newsletter"
image: "/assets/images/curation/2026-12-10-hero.jpg"
image_alt: "하나의 데이터베이스에 연결된 여러 팀을 파란색과 회색 원으로 표현한 삽화"
---

> 원문: <https://www.lennysnewsletter.com/p/how-metaview-hit-90-ai-adoption-company>

---

메타뷰 CTO 닉 메이휴가 1년도 안 돼 회사의 AI 활용률을 20% 미만에서 90% 가까이 끌어올린 Claude Code 구성, MCP 커넥터, Slack 에이전트를 소개한다.

닉 메이휴(Nick Mayhew)는 채용 담당자를 위한 AI 에이전트를 만드는 메타뷰(Metaview)의 CTO다. 약 2년 전 그가 합류했을 때 메타뷰는 단 하나의 통합 스프레드시트로 내부 현황을 관리했고, 그 내용을 제대로 이해하는 사람도 한 명뿐이었다. 이후 운영팀과 재무 책임자는 Claude Code로 데이터를 분석용 데이터베이스에 옮기고 MCP를 연결했다. 이제 누구나 일상적인 영어로 질문하고 회사의 실시간 데이터에서 답을 얻을 수 있다. 이번 에피소드에서 닉은 주간 AI 활용률이 88%로 나오는 쿼리를 직접 실행하고, 팀별·도구별 주간 대시보드를 시연한다. 이어서 누적 세션 3,500건 이상, 머지된 PR 1,600건을 기록한 메타뷰의 사내 Slack 코딩 에이전트 Rook을 보여준다.

[YouTube](https://youtu.be/keqwPfcIDgU), [Spotify](https://open.spotify.com/episode/7FD5ww73fgX9lBfYjX6ZNq), [Apple Podcasts](https://podcasts.apple.com/us/podcast/how-metaview-hit-90-ai-adoption-company-wide-nick-mayhew/id1809663079?i=1000806556618)에서 듣거나 볼 수 있다.

## 이번 에피소드에서 배울 내용

1. 라이선스 수를 세는 것보다 도구별 AI 사용량을 추적해야 더 많은 것을 알 수 있는 이유
2. 운영팀과 재무팀이 Claude Code로 분석용 데이터 웨어하우스를 구축한 방법
3. 누구나 일상적인 영어로 회사 데이터를 조회할 수 있게 해주는 MCP
4. 메타뷰의 재무 책임자가 PR을 올리기 시작한 과정
5. 직접 만들 것인가, 구매할 것인가: 메타뷰가 Rook을 개발하며 배운 점
6. 10월과 11월의 활용률 급증, 그리고 Opus 5.5가 가져온 변화
7. 2027년에는 에이전트 비용 최적화가 중요해지는 이유
8. 리더가 직접 에이전트를 만들어봐야 하는 이유

## 스폰서

[WorkOS](https://workos.com/?utm_source=lennys_howiai&utm_medium=podcast&utm_campaign=q22025): SSO, SCIM, RBAC 등의 기능으로 앱이 기업 고객의 요구에 대응할 수 있도록 한다.

[Auros](https://aurosglobal.com/howiai): AI를 뒷받침하는 사람들의 네트워크.

## 에피소드 순서

- [00:00](https://www.youtube.com/watch?v=keqwPfcIDgU) 도입
- [01:53](https://www.youtube.com/watch?v=keqwPfcIDgU&t=113s) 20% 미만에서 90%까지: 활용률 변화
- [03:48](https://www.youtube.com/watch?v=keqwPfcIDgU&t=228s) 스프레드시트에서 누구나 조회할 수 있는 데이터베이스로
- [12:23](https://www.youtube.com/watch?v=keqwPfcIDgU&t=743s) 실시간 쿼리 시연: 부서별 AI 활용률
- [16:38](https://www.youtube.com/watch?v=keqwPfcIDgU&t=998s) Claude Chat, Claude Code, Cowork의 사용 현황 비교
- [18:08](https://www.youtube.com/watch?v=keqwPfcIDgU&t=1088s) SDR(영업 개발 담당자)의 사용 현황
- [18:42](https://www.youtube.com/watch?v=keqwPfcIDgU&t=1122s&pp=0gcJCWMAwfN6Pr3D) 주간 대시보드 만들기
- [20:43](https://www.youtube.com/watch?v=keqwPfcIDgU&t=1243s) 10월과 11월에 활용률이 급증한 이유
- [22:28](https://www.youtube.com/watch?v=keqwPfcIDgU&t=1348s) Rook: 메타뷰의 사내 Slack 코딩 에이전트
- [24:48](https://www.youtube.com/watch?v=keqwPfcIDgU&t=1488s) 직접 만들 것인가, 구매할 것인가: Rook을 만들며 실제로 배운 점
- [29:04](https://www.youtube.com/watch?v=keqwPfcIDgU&t=1744s) 에이전트를 이해하려면 직접 써봐야 하는 이유
- [30:12](https://www.youtube.com/watch?v=keqwPfcIDgU&t=1812s) 비용과 최적화: 2027년에 달라지는 것
- [33:48](https://www.youtube.com/watch?v=keqwPfcIDgU&t=2028s) 닉이 지금 만들고 실험하는 것들
- [36:25](https://www.youtube.com/watch?v=keqwPfcIDgU&t=2185s) Claude가 뜻대로 움직이지 않을 때의 프롬프팅

## 언급한 도구

- [Claude Code](https://claude.com/product/claude-code)
- [ChatGPT/Codex](https://chatgpt.com/)
- [Rook(메타뷰의 사내 Slack 에이전트)](https://www.metaview.ai/resources/blog/how-we-built-one-harness-for-every-metaview-agent)
- [Salesforce](https://www.salesforce.com/)
- [Slack](https://slack.com/)
- [MCP(Model Context Protocol)](https://modelcontextprotocol.io/)

## 그 밖의 참고 자료

- [Bending Spoons 2026년 3분기 실적(PR당 AI 추론 비용)](https://bendingspoons.com/documents/financials/2026/bsp-20260930x6k-20261119-210314.pdf)
- [Coinbase의 AI 지출과 토큰 사용량 비교 차트(Brian Armstrong의 X 게시물)](https://x.com/brian_armstrong/status/2070670644577280109)

## 닉 메이휴의 링크

- [LinkedIn](https://www.linkedin.com/in/nicholas-mayhew/)
- [Metaview](https://metaview.ai/)

## 클레어 보의 링크

- [ChatPRD](https://www.chatprd.ai/)
- [웹사이트](https://clairevo.com/)
- [LinkedIn](https://www.linkedin.com/in/clairevo/)
- [X](https://x.com/clairevo)

제작과 마케팅은 [Pen Name](https://penname.co/)이 맡았다. 팟캐스트 스폰서 문의: jordan@penname.co.
