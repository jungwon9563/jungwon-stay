# 정원누리스테이 홈페이지 (Jeongwon Nuri Stay)

서대문구 북가좌동 풀옵션 투룸 단기임대 **정원누리스테이**의 1페이지 반응형 홈페이지입니다.
외부 프로그램 없이 `index.html` 하나와 `images/` 폴더만으로 동작하는 정적 사이트입니다.

## 폴더 구성

```
jeongwon-stay-site/
├── index.html          홈페이지 본문 (HTML + CSS + JS 포함, 이 파일 하나로 동작)
├── favicon.svg         브라우저 탭 아이콘
├── images/
│   ├── jeongwon-stay-1.jpg   밝은 침실 (호텔식 침구 · 오로라 무드 조명)
│   ├── jeongwon-stay-2.jpg   오로라 무드 조명이 퍼지는 저녁 침실
│   ├── jeongwon-stay-3.jpg   방 2 (침대 · 소파 · 벽걸이 에어컨)
│   ├── jeongwon-stay-4.jpg   침실 전경 (책상 · TV · 쇼파)
│   ├── jeongwon-stay-5.jpg   옥상 (파라솔 · 야외 테이블)
│   └── jeongwon-stay-6.jpg   현관 (신발장 · 전신 거울 · 주방)
└── README.md
```

## 무료 호스팅에 올리는 방법

**폴더째 업로드하면 그대로 동작합니다.** `jeongwon-stay-site` 폴더 안의 내용물(index.html, images, favicon.svg)을 올리세요.

### 1) Cloudflare Pages (추천 · 무료)
1. https://dash.cloudflare.com → 왼쪽 **Workers & Pages** → **Create** → **Pages** → **Upload assets**
2. 프로젝트 이름 입력(예: `jeongwon-nuri-stay`)
3. `jeongwon-stay-site` 폴더를 통째로 끌어다 놓고 **Deploy site**
4. `https://프로젝트이름.pages.dev` 주소가 바로 생깁니다. (나중에 원하는 도메인을 연결할 수 있습니다.)

### 2) Vercel (무료)
1. https://vercel.com → **Add New…** → **Project** → **Deploy** 화면에서 폴더 업로드 또는 GitHub 저장소 연결
2. Framework Preset: **Other**, Root Directory: 저장소에 올린 경우 `jeongwon-stay-site`
3. **Deploy** → `https://프로젝트이름.vercel.app` 주소 생성

### 3) GitHub Pages (무료)
1. GitHub에 새 저장소를 만들고 이 폴더의 파일을 업로드
2. 저장소 **Settings → Pages** → Branch를 `main`, 폴더를 `/ (root)`로 설정 → Save
3. 잠시 후 `https://아이디.github.io/저장소이름/` 주소로 열립니다.

## 호스팅 후 한 가지만 바꿔 주세요 (선택)

`index.html` 상단의 Open Graph / Twitter 이미지 주소가 `./images/jeongwon-stay-1.jpg` 같은 **상대 경로**로 되어 있습니다.
카카오톡·페이스북 등에 링크를 공유했을 때 미리보기 사진이 안정적으로 나오려면,
아래 4줄의 주소를 실제 도메인을 붙인 **절대 주소**로 바꿔 주세요.

```html
<meta property="og:image" content="https://내도메인/images/jeongwon-stay-1.jpg">
<meta property="og:image:secure_url" content="https://내도메인/images/jeongwon-stay-1.jpg">
<meta name="twitter:image" content="https://내도메인/images/jeongwon-stay-1.jpg">
```

또한 검색엔진에 정식 주소를 알리려면 `<head>` 안의 `<!-- canonical -->` 주석 자리에 아래 한 줄을 추가하면 됩니다.

```html
<link rel="canonical" href="https://내도메인/">
```

## 사이트 내용을 고칠 때

- 전화번호·주소·문구는 모두 `index.html` 안에 들어 있습니다. 메모장이나 VS Code에서 `070-7962-2515` 등을 찾아( Ctrl+F ) 바꾸면 됩니다.
- 전화번호를 바꾸면 `tel:070-7962-2515`, `data-copy="070-7962-2515"`, 화면에 보이는 번호, `index.html` 아래쪽 JSON-LD 구조화 데이터의 `telephone`까지 모두 함께 바꿔 주세요.
- 사진을 바꾸려면 같은 파일 이름으로 `images/` 폴더의 사진을 덮어쓰면 됩니다.
- **주의(표현)**: 영업신고증이 없는 주거용 단기임대이므로 홈페이지 글에는 `단기임대`, `주거용 투룸`, `입주 문의` 표현만 사용합니다. `숙박`, `게스트하우스`, `1박`, `체크인` 같은 표현은 넣지 마세요.
