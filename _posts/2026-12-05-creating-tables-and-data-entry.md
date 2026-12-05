---
layout: post
title: "Datasette에서 테이블 만들고 데이터 입력하기 (Datasette Advent 3일 차) (번역)"
date: 2026-12-05 09:00:00 +0900
author: Sam
lang: ko
categories: [curation]
description: "Datasette에서 테이블을 만들고 데이터를 입력·수정하며, 외래 키와 다대다 관계를 설정하는 방법을 다룬다."
source_url: "https://simonwillison.net/2026/Dec/3/creating-tables-and-data-entry/"
source_author: "Simon Willison"
source_name: "Simon Willison’s Weblog"
---

> 원문: <https://simonwillison.net/2026/Dec/3/creating-tables-and-data-entry/>

---

[Datasette에서 테이블 만들고 데이터 입력하기 (Datasette Advent 3일 차)](https://www.youtube.com/watch?v=i3dfR7xm3iI). 오늘 영상에서는 Datasette에서 테이블을 만들고, 데이터를 입력·수정하고, 테이블 구조를 변경하고, 외래 키(foreign key)와 다대다(many-to-many) 관계를 설정하는 방법을 다룬다. 테이블의 "레이블 열(label column)"을 지정하는 새 기능도 소개한다([Datasette 1.0a47에서 추가됐다](https://docs.datasette.io/en/latest/changelog.html#label-templates-and-setting-a-table-s-label-column)). 이 기능으로 테이블이 관계에 포함될 때 Datasette가 어떤 열을 사용해 해당 테이블의 레코드를 요약해서 보여줄지 정할 수 있다.

[영상 재생: Datasette에서 테이블 만들고 데이터 입력하기 (Datasette Advent 3일 차)](https://www.youtube.com/watch?v=i3dfR7xm3iI)

영상에서는 다음 `uvx` 명령으로 Datasette를 미리 설치하지 않고 실행했다.

```bash
uvx --pre datasette sightings.db --create --root
```

`--pre`는 최신 Datasette 알파 버전을 사용하게 한다. `--create`는 `sightings.db` 데이터베이스가 아직 없으면 새로 만든다. `--root` 옵션은 root로 로그인할 수 있는 URL을 터미널에 표시한다. 이 URL로 로그인하면 테이블 생성·변경과 데이터 입력에 필요한 권한을 갖게 된다.
