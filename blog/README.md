# 정원누리스테이 블로그 · 소식 운영 메모

## 폴더 구성

```
blog/
├── index.html                        블로그 목록 페이지
├── dmc-two-room-short-term-stay.html 첫 번째 글 (2026-12-21)
├── family-move-date-gap-guide.html 두 번째 글 (2026-12-22)
├── bukgajwa-family-neighborhood-guide.html 세 번째 글 (2026-12-23)
├── two-room-family-living-flow.html 네 번째 글 (2026-12-24)
├── winter-move-renovation-family-checklist.html 다섯 번째 글 (2026-12-25)
├── temp-stay-packing-storage-guide.html 여섯 번째 글 (2026-12-26)
├── family-temp-stay-parking-guide.html 일곱 번째 글 (2026-12-27)
├── winter-temp-stay-laundry-kitchen-guide.html 여덟 번째 글 (2026-12-28)
├── family-temp-stay-hotel-room-comparison.html 아홉 번째 글 (2026-12-29)
├── bukgajwa-dmc-short-term-stay-faq.html 열 번째 글 (2026-12-30)
├── family-move-gap-situation-checkpoints.html 열한 번째 글 (2026-12-31)
├── family-temp-stay-cost-checklist.html 열두 번째 글 (2027-01-01)
├── family-temp-stay-viewing-checklist.html 열세 번째 글 (2027-01-02)
├── posts.json                        글 메타데이터 목록 (목록·메인 최신 글의 원본)
├── blog.css                          블로그 공통 스타일 (메인 홈페이지와 같은 디자인 토큰)
└── README.md                         이 파일
```

저장소 루트의 `rss.xml`은 이 블로그의 RSS 2.0 피드입니다(`https://jungwon9563.github.io/jungwon-stay/rss.xml`). `scripts/build_rss.py`가 `blog/posts.json`을 읽어 만들며, 새 글을 발행한 뒤 `python3 scripts/build_rss.py`로 갱신합니다.

메인 페이지(`../index.html`)의 `07 · 블로그 · 소식` 섹션은 `blog/posts.json`에서 날짜가 가장 최신인 글을 골라 카드로 보여주고, `blog/index.html`은 같은 파일의 모든 글을 최신순으로 보여줍니다.
자바스크립트가 실행되지 않거나 `posts.json`을 읽지 못하는 환경에서는 각 HTML에 들어 있는 정적 카드가 그대로 표시됩니다.

## 새 글을 추가하는 방법

1. 기존 글 `dmc-two-room-short-term-stay.html`을 복사해 새 파일 이름(영어 소문자·하이픈, 예: `dmc-stay-parking-guide.html`)으로 저장합니다.
2. `<head>`의 `title`·`description`·`canonical`·Open Graph 주소와 JSON-LD의 제목·날짜·URL을 새 글에 맞게 바꿉니다.
3. 본문(`<div class="post-body">`)과 글 하단 CTA는 그대로 두고 내용만 새로 씁니다. 하단 CTA(`.post-cta`)의 기본 전화 버튼 문구는 **`정원누리스테이 입주 문의`**, 전화번호(`070-7962-2515`, `tel:070-7962-2515`)와 메인 링크(`../index.html`)는 유지합니다.
4. `posts.json`의 `posts` 배열 맨 앞에 새 글 정보를 추가합니다. (`path`는 사이트 루트 기준 `blog/파일이름.html`, `date`는 `YYYY-MM-DD`)
5. `../sitemap.xml`에 새 글 URL을 추가하고, `../index.html`의 `blogLatest` 기본 카드(정적 폴백)도 새 글로 바꿔 둡니다. (스크립트가 동작하면 `posts.json` 기준으로 자동 표시됩니다.) 이때 카드의 `.blog-actions`에는 `글 읽기` 버튼과 함께 **`정원누리스테이 입주 문의`** 버튼(`href="tel:070-7962-2515"`)을 둡니다. `blog/index.html`의 정적 목록 카드에도 같은 버튼을 둡니다.
6. 저장소 루트에서 `python3 scripts/build_rss.py`를 실행해 `rss.xml`(RSS 2.0)을 새 글 기준으로 다시 만듭니다.

## 제목·문구 규칙

- 글 제목에는 `북가좌동`, `DMC역`, `상암`, `단기임대` 같은 지역·용도 키워드를 자연스럽게 넣습니다(예: `북가좌동 …`, `… — 북가좌동 단기임대 …`).
- 거리 표기는 항상 **`DMC역 1번 출구 도보 약 8분`**으로 씁니다. 거리 숫자(m·km)나 다른 출구 번호, 다른 도보 시간 표현은 병기하지 않습니다. `DMC 5분 거리`, `DMC역 5분` 같은 표현은 쓰지 않습니다.
- 입주 문의로 이어지는 버튼 문구는 **`입주 가능 여부 전화 문의`**(첫 화면·하단 고정 바)와 **`정원누리스테이 입주 문의`**(블로그 카드·글 하단)를 씁니다. 둘 다 `tel:070-7962-2515`로 연결합니다.

## 표현 규칙

- 주거용 단기임대 기준으로만 씁니다: `단기임대`, `주거용 투룸`, `입주 문의`.
- 시설 용도를 오해하게 하는 표현(숙박업을 연상시키는 단어)과 확인되지 않은 가격·기간·약속은 쓰지 않습니다.
- 확인된 사실만 적습니다: 서대문구 북가좌동 거북골로23길 25, 전용 약 14평(46m²) 방 2·거실 1·주방 1·욕실 1, 최근 올리모델링, 풀옵션 가전·가구, 호텔식 침구, 오로라 무드 조명, 무료주차 1대, 옥상 자유 이용, DMC역 1번 출구 도보 약 8분·불광천 산책로, 문의 070-7962-2515.
