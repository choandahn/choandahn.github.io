---
layout: post
title: "영상 제작과 3D 모델링에 엄청난 실력을 보이는 GPT-6.3 Astra (번역)"
date: 2026-12-14 09:00:00 +0900
author: Sam
lang: ko
categories: [curation]
description: "공개된 지 약 48시간 만에 GPT-6.3 Astra의 2D·3D 애니메이션과 모델링 능력이 눈에 띄기 시작했다."
source_url: "https://simonwillison.net/2026/Dec/13/astra-is-a-beast/"
source_author: "Simon Willison"
source_name: "Simon Willison’s Weblog"
image: "/assets/images/curation/2026-12-14-hero.jpg"
image_alt: "평면 이미지 패널이 입체적인 새로 접히며 소프트웨어로 만드는 애니메이션을 표현한다."
---

> 원문: <https://simonwillison.net/2026/Dec/13/astra-is-a-beast/>

---

일반에 공개된 지 약 48시간밖에 지나지 않았지만, OpenAI의 [새 GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)에서 가장 인상적인 능력 중 하나가 2D·3D 애니메이션과 모델링이라는 점이 빠르게 드러나고 있다.

내가 직접 해본 실험 몇 가지를 소개하고, 어떻게 이런 결과를 만들었는지 들여다보겠다.

## 2D 애니메이션으로 만든 초대형 AI 슬롭

매슈 버먼이 “가능한 한 가장 AI 슬롭다운 영상을 만들어줘”라는 프롬프트로 얻은 [결과를 공유했다](https://twitter.com/matthewberman/status/2131483662709592168). 나도 똑같은 프롬프트를 써보지 않고는 못 배겼다.

ChatGPT iOS 앱에서 새 “Work” 세션을 열고 GPT-6.3 Astra Ultra로 실행했다. 이렇게 끔찍한 것이 나왔다.

<video controls playsinline preload="none" poster="https://static.simonwillison.net/static/2026/slop-video.jpg" style="width:100%;max-width:720px;height:auto;">
<source src="https://static.simonwillison.net/static/2026/slop-video.mp4" type="video/mp4">
</video>

Astra는 슬롭 특유의 미감을 완벽히 이해하는 모양이다. 추론 기록에는 이런 내용이 나온다.

> 아기 고양이는 생일에 좋아요를 하나도 받지 못했고, 너무 많이 울어서 두바이가 물에 잠겼다. 도입부 장면은 준비됐고, 구조하러 자전거를 탄 펠리컨을 등장시키려 한다.

OpenAI는 [올해 초](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation) 영상 생성 모델 Sora의 서비스를 종료했다. 그렇다면 Astra는 이 애니메이션 영상을 어떻게 만들었을까?

예상대로 정지 이미지 생성 모델에 코드를 결합했다.

Astra는 먼저 `image_gen` 도구로 참조 이미지 여러 장을 만들었다. 답답하게도 이 도구는 내부 이미지 모델의 정확한 버전을 공개하지 않는다. 다만 11월 4일 출시된 [ChatGPT Images 2.6](https://openai.com/index/introducing-images-2-6/)일 것으로 생각한다.

참조 이미지 중 하나다.

![펠리컨이 물속에서 자전거 페달을 밟다가 뗏목 위에서 우는 아기 고양이에게 휴대전화를 보여준다. 세 번째 패널에서 고양이는 눈물을 흘리며 환하게 웃고, 하트와 숫자 1이 그려진 빨간 배지를 들고 있다.](https://static.simonwillison.net/static/2026/triptych.jpg)

이미지 생성기에 보낸 프롬프트를 추출해 [이 마크다운 파일](https://github.com/simonw/zero-likes/blob/main/Zero-Likes-prompts.md)에 모았다. 눈에 띄는 대목 몇 가지다.

> 불쾌할 정도로 감상적인 극사실적 CGI. 세밀한 묘사, 과하게 채도가 높은 주황색과 청록색, 날아갈 듯 밝은 금빛 윤곽 조명, 여러 반사광이 맺힌 크고 동그랗고 촉촉한 유리 같은 순진한 눈. 순도 높은 키치, 언리얼 엔진식 맥시멀리즘, 수상작 같은 바이럴 소셜미디어 슬롭. [...]
>
> 구조자는 긴 주황색 목주머니와 부리를 가진 의인화된 흰 펠리컨이다. 흰 깃털로 덮인 몸은 전문 보디빌더처럼 엄청나게 근육질이고, 선명한 빨간 민소매 셔츠와 금목걸이를 착용했다. 우스꽝스러울 만큼 근육이 많고, 지극히 영웅적이다.

왜 하필 자전거를 탄 펠리컨일까? 잠깐은 모델 가중치를 통해 [내 벤치마크](https://simonwillison.net/tags/pelican-riding-a-bicycle/)를 배운 건가 싶었다. 하지만 알고 보니 ChatGPT의 메모리 기능이 내가 요청하지도 않았는데 자전거를 탄 펠리컨에 관한 메모를 대화에 보이지 않게 끼워 넣고 있었다. 섬뜩할 만큼 긴 다른 개인적 맥락도 함께였다. 나는 여전히 [이 기능이 싫다](https://simonwillison.net/2025/May/21/chatgpt-new-memory/).

왜 펠리컨을 골랐느냐고 물으니 이렇게 답했다.

> 당신을 위해 의도적으로 넣은 이스터 에그였다. 이전 대화에서 자전거를 탄 펠리컨이 당신의 대표적인 AI 이미지 생성 벤치마크라는 것을 알고 있다.
>
> 그 펠리컨을 터무니없이 근육질인 47남매의 싱글 대디로 만들고, 물에 잠긴 두바이를 자전거로 가로지르게 하는 것이 그 벤치마크의 자연스러운 진화처럼 느껴졌다.

Astra의 무심한 듯한 유머가 꽤 마음에 든다.

## 코드 이야기를 해보자

Astra가 [직접 설명한 내용](https://gist.github.com/simonw/52dba1b614081fcad5763a1a738cd7c6)이다.

> 이미지 여섯 장을 생성한 뒤, 이 30초짜리 영상만을 위한 맞춤형 애니메이션 엔진을 C++로 작성했다.

내가 써본 모델 중 C++를 적극적으로 쓰고 싶어 하는 모델은 Astra가 처음이다!

빌드 스크립트를 모두 담은 zip 파일을 달라고 해서 [이 GitHub 저장소에 올렸다](https://github.com/simonw/zero-likes). C++ 1,635줄, Python 660줄, JavaScript 158줄을 사용했다.

제법 영리한 기법들이 들어 있다.

영상의 재료는 생성 이미지 여섯 장이다([0](https://github.com/simonw/zero-likes/blob/main/render/0.png), [1](https://github.com/simonw/zero-likes/blob/main/render/1.png), [2](https://github.com/simonw/zero-likes/blob/main/render/2.png), [3](https://github.com/simonw/zero-likes/blob/main/render/3.png), [4](https://github.com/simonw/zero-likes/blob/main/render/4.png), [5](https://github.com/simonw/zero-likes/blob/main/render/5.png)). 각 이미지는 위에서 본 것처럼 세 패널로 이루어진 삼면화(triptych, 모델이 직접 쓴 표현)다.

C++ 코드가 여기에 움직임을 준다. [tears.h](https://github.com/simonw/zero-likes/blob/e73f43fb6e965c35ea1dc71b767d479785b93286/tears.h)는 눈물용 유체 시뮬레이션 엔진이다. 이 영상에는 눈물이 정말 많이 나온다. [money.h](https://github.com/simonw/zero-likes/blob/e73f43fb6e965c35ea1dc71b767d479785b93286/money.h)는 회전하는 동전과 펄럭이는 지폐를 전부 코드로 생성한다. [cycling.h](https://github.com/simonw/zero-likes/blob/e73f43fb6e965c35ea1dc71b767d479785b93286/cycling.h)는 펠리컨 이미지에서 다리 부분을 추출한 다음 변형해 자전거 페달을 밟는 것처럼 보이게 한다.

어떻게 작동하는지 물었더니, Astra가 각 애니메이션 장면을 어떻게 구성했는지 보여주는 설명 영상을 만들어줬다.

<video controls playsinline preload="none" poster="https://static.simonwillison.net/static/2026/Zero-Likes-breakdown.jpg" style="width:100%;height:auto;">
<source src="https://static.simonwillison.net/static/2026/Zero-Likes-breakdown.mp4" type="video/mp4">
</video>

음성 내레이션은 [CMU의 Flite](https://github.com/festvox/flite) 음성 합성 엔진으로 만들었다. [speech.py에서 Python ctypes로 호출한다](https://github.com/simonw/zero-likes/blob/e73f43fb6e965c35ea1dc71b767d479785b93286/speech.py).

배경음악은 Python으로 작곡했고, [FluidSynth](https://github.com/fluidsynth/fluidsynth)(여기서도 `ctypes`를 사용한다)와 [TimGM6mb.sf2](https://timbrechbill.com/saxguru/Timidity.php) 사운드폰트가 악기 소리를 제공한다.

자막은 [이 type.js Node 스크립트](https://github.com/simonw/zero-likes/blob/main/type.js)가 `OpenSans-ExtraBold.ttf`와 `NotoColorEmoji.ttf`를 사용해 렌더링한다. 자막 목록은 다음과 같다.

```javascript
const captions=[
 [0,0,925,'THIS KITTEN','🥺'],[0,2,1010,'GOT 0 LIKES','💔','red'],[0,5,1005,'ON HIS BIRTHDAY','😭'],
 [1,0,915,'HE CRIED','😭','blue'],[1,2,919,'SO HARD...','😭'],
 [2,0,928,'HIS TEARS','💦','blue'],[2,2,929,'FLOODED',null],[2,3,932,'DUBAI','😱','red'],
 [3,0,982,'THE RICH','💸','green'],[3,2,982,'ESCAPED',null],[3,3,982,'ON PRIVATE',null],[3,5,982,'BANANAS','🍌'],
 [4,0,853,'BUT THIS',null],[4,2,855,'PELICAN','😳'],[4,3,941,'A SINGLE DAD',null],[4,6,932,'OF 47','🤯'],
 [5,0,939,'PEDALED',null],[5,1,956,'6,000 MILES','🔥','green',[1,3]],[5,4,937,'THROUGH THE TEARS','💦','blue'],
 [6,0,973,'JUST TO',null],[6,2,974,'GIVE HIM...',null],[7,0,99,'ONE LIKE','❤️'],
 [8,0,922,'20 YEARS LATER',null],[9,0,886,'THAT KITTEN',null],[9,2,900,'BECAME...','👑'],
 [10,0,1081,'THE CEO','💰','green'],[10,4,1081,'OF WATER','💧','blue'],
 [11,0,913,'EVERY TIME',null],[11,2,913,'YOU SCROLL','📱'],[12,0,945,'HE FIRES','🔥','red'],[12,2,949,'A DOLPHIN','💔'],
 [13,0,840,'TYPE “AMEN”','🙏','green'],[13,2,880,'TO SAVE GARY','😭']
];
```

정말 많은 부품이 들어간 작업이다!

이 영상은 “Ultra” 모드로 만들었다. 지금까지 GPT-6.3 Astra로 한 실험 대부분도 ChatGPT Work와 Codex 양쪽에서 Ultra 모드를 썼다. 나는 월 200달러짜리 OpenAI 요금제를 이용한다. 6.3의 사용 허용량이 6.2의 세 배라서, Ultra를 기본으로 써도 크레딧 예산 안에 여유 있게 들어온다.

## 게임 프로젝트에는 뚜렷한 미감이 있다

주로 Claude Opus 5.5로 조립했던 [Battle Drones RTS 프로젝트](https://simonwillison.net/2026/Oct/20/battledrones/)를 Astra에게 자유롭게 맡겨보기로 했다. Codex를 실행하고 이렇게 말했다.

> `In ~/dev/battledrones start your own worktree branch and be ambitious and wildly creative in improving this game - make it much more fun and give the graphics a significant upgrade too`

아직 그 브랜치를 main에 머지하지는 않았다. 결과는 [PR](https://github.com/simonw/battledrones/pull/51)이나 [Cloudflare Pages 미리보기](https://d98c2ba2-battledrones.simonw.workers.dev/)에서 볼 수 있다.

확실히 더 “재미있어졌다”. 개별 Goliath를 조종하는 묘한 Afterglow “아케이드 모드”를 추가했고, 그래픽도 여러 군데 개선했다. 가장 마음에 드는 것은 전차가 지나간 자리에 새로 남는 타이어 자국이다.

시작 화면도 이렇게 바꿨다.

![불타는 듯한 주황색 하늘을 배경으로 거대한 파란 로봇과 굵고 기울어진 Battle Drones 로고가 왼쪽을 채운다. 오른쪽의 어두운 메뉴에서는 노란 Play Skirmish 버튼이 눈에 띈다.](https://static.simonwillison.net/static/2026/battle-drones-astra.jpg)

그 뒤 데이비드 크레이머가 역시 Astra로 만든 자기 게임 프로젝트의 [이미지를 공유하며](https://x.com/zeeg/status/2131913871875281297) “오늘만 이런 모습인 걸 여섯 개쯤 봤다”고 말했다.

![왼쪽에는 굵고 기울어진 Riftfront 로고와 노란 Quick Play 버튼이 있는 어두운 메뉴가 보인다. 오른쪽에서는 붉은 스카프를 휘날리는 갑옷 차림의 인물이 해 질 무렵 협곡을 바라본다.](https://static.simonwillison.net/static/2026/riftfront.jpeg)

알고 보니 Astra는 게임 프로젝트에서 아주 뚜렷하게 선호하는 미감이 있다. 몇 가지 예를 보고 나면 확연히 눈에 들어온다.

## Blender로는 어떨까?

나는 [이런 모델을 Blender와 함께 시험해보는 것](https://til.simonwillison.net/llms/blender-coding-agents-macos)을 좋아한다. 새 Codex 세션을 열고 이렇게 요청했다.

> `You have Blender on this machine. Use it to create a short extremely realistic 3D video of a kakapo parrot - research online for reference images first`

<video controls playsinline preload="none" poster="https://static.simonwillison.net/static/2026/Kakapo-largest.jpg" style="width:100%;height:auto;">
<source src="https://static.simonwillison.net/static/2026/Kakapo-largest.mp4" type="video/mp4">
</video>

첫 프레임은 인상적이었다. 깃털이 정말 훌륭했다! 그런데 재생 버튼을 누르자 얼굴이 몸과 연결되지 않은 것처럼 움직이기 시작했다.

생성된 Blender 파일을 열어봤다. 130MB나 됐다! 아마 깃털이 워낙 많아서일 것이다. 확인해보니 화면에 잡히는 새의 부위만 신경 써서 만들어놓았다.

![Blender 속 카카포의 빽빽한 올리브색·갈색 깃털이 아래쪽에서 갑자기 끊긴다. 매끈하고 어두운 아랫부분에는 다리나 발이 없다. 주변에는 회색 양치식물과 나무줄기가 있다.](https://static.simonwillison.net/static/2026/kakapo-blender.jpg)

Astra에게 카카포 영상을 찾아보고 영상 분석 능력으로 참고할 거리를 더 얻으라고 권하면 더 나은 결과가 나올 것 같다.

## 다른 사람들이 만든 것들

지금 트위터에는 인상적인 GPT-6.3 Astra 3D 프로젝트가 넘쳐난다. 눈길을 끈 몇 가지를 트위터 북마크에서 가져왔다. Codex에서 Astra가 브라우저를 조작해 가져온 것이다.

[![정원 속 돔형 유리 온실을 거꾸로 바라본 모습](https://static.simonwillison.net/static/2026/astra-3d/victornunez-2132140748183109859.jpg)](https://twitter.com/victornunez/status/2132140748183109859)

Three.js로 만든 나무 38,219그루가 있는 184에이커 정원.

Victor E. Nunez([@victornunez](https://twitter.com/victornunez)), [2026년 12월 13일 트위터](https://twitter.com/victornunez/status/2132140748183109859).

[![샌프란시스코 수트로 배스의 유리 지붕 아래 수영장에서 수영하는 사람들](https://static.simonwillison.net/static/2026/astra-3d/sharifshameem-2131470229683548483.jpg)](https://twitter.com/sharifshameem/status/2131470229683548483)

Blender로 재현한 샌프란시스코의 수트로 배스.

Sharif Shameem([@sharifshameem](https://twitter.com/sharifshameem)), [2026년 12월 11일 트위터](https://twitter.com/sharifshameem/status/2131470229683548483).

[![벗겨진 타일과 버려진 장비가 있는 폐허가 된 실내 수영장으로 빛줄기가 들어온다.](https://static.simonwillison.net/static/2026/astra-3d/Dimillian-2131676822584844724-1.jpg)](https://twitter.com/Dimillian/status/2131676822584844724)

[브라우저에서 탐험할 수 있는](https://afterlight-piscine-des-ormes.openai.chatgpt.site/) 버려진 수영장.

Thomas Ricouard([@Dimillian](https://twitter.com/Dimillian)), [2026년 12월 12일 트위터](https://twitter.com/Dimillian/status/2131676819099361417).

[![고딕 양식의 탑들과 빛나는 장미창 사이로 파도가 부딪친다.](https://static.simonwillison.net/static/2026/astra-3d/emollick-2131606595498893821.jpg)](https://twitter.com/emollick/status/2131606595498893821)

폭풍 치는 바다에 펼쳐진 네오고딕 양식 탑들의 끝없는 도시.

Ethan Mollick([@emollick](https://twitter.com/emollick)), [2026년 12월 11일 트위터](https://twitter.com/emollick/status/2131606595498893821).

[![해 질 무렵 바르셀로나 위로 조명이 켜진 사그라다 파밀리아의 탑들이 솟아 있다.](https://static.simonwillison.net/static/2026/astra-3d/krishnerkar-2131877531280347304.jpg)](https://twitter.com/krishnerkar/status/2131877531280347304)

사그라다 파밀리아의 144년 건설 과정을 담은 타임랩스.

krish([@krishnerkar](https://twitter.com/krishnerkar)), [2026년 12월 12일 트위터](https://twitter.com/krishnerkar/status/2131877531280347304).

[![빛나는 다각형 고리의 나선 사이로 여러 색의 공이 튀어 다닌다.](https://static.simonwillison.net/static/2026/astra-3d/goodside-2131894788362486042.jpg)](https://twitter.com/goodside/status/2131894788362486042)

통통 튀는 공 다섯 개에서 3D 네온 미로까지.

Riley Goodside([@goodside](https://twitter.com/goodside)), [2026년 12월 12일 트위터](https://twitter.com/goodside/status/2131894788362486042).

[![브라우저에서 Around the World 뮤직비디오를 보여주는 맷 웹](https://static.simonwillison.net/static/2026/astra-3d/genmon-2132089244768464967.jpg)](https://twitter.com/genmon/status/2132089244768464967)

Daft Punk의 “Around the World”를 [음성으로 제어하는 버전](https://t.co/9Ulxot1pLK).

Matt Webb([@genmon](https://twitter.com/genmon)), [2026년 12월 13일 트위터](https://twitter.com/genmon/status/2132089244768464967).

[![부엌 바닥을 걸어가는 회색 줄무늬 고양이](https://static.simonwillison.net/static/2026/astra-3d/gabrielchua-2131479019971555620.jpg)](https://twitter.com/gabrielchua/status/2131479019971555620)

탁자 위 물잔을 떨어뜨리는 고양이.

Gabriel Chua([@gabrielchua](https://twitter.com/gabrielchua)), [2026년 12월 11일 트위터](https://twitter.com/gabrielchua/status/2131479019971555620).
