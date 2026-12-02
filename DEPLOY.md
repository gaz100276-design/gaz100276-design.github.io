# 배포 가이드 — 천이오겹살 합정본점

이 사이트는 **빌드 과정이 없는 순수 정적 사이트**입니다. HTML·CSS·SVG·PNG·TXT·XML 파일만으로 동작하며, 작은 `site.js`는 모바일 메뉴를 닫는 용도라 없어도 모든 내용과 링크가 정상 동작합니다.

---

## 1. 폴더 구조

```
cheoni-ogyeopsal-site/
├── index.html          한국어 메인
├── en/index.html       영어
├── ja/index.html       일본어
├── zh/index.html       중국어
├── styles.css          공통 스타일 (모바일 우선)
├── images/
│   ├── storefront.jpg    매장 입구 (1056×812)
│   ├── grill-table.jpg   불판 위 고기와 반찬 (960×1266)
│   ├── naengsam-sushi.jpg 냉삼초밥 (1000×1319)
│   └── tv-visit.jpg      방송 촬영 때 매장 사진 (768×685)
├── site.js             모바일 메뉴 닫기용 소소한 스크립트 (없어도 동작)
├── llms.txt            AI 검색용 요약 (ChatGPT·Perplexity·Claude 등)
├── robots.txt          AI 크롤러 허용 + sitemap 안내
├── sitemap.xml         4개 언어 URL + hreflang
├── favicon.svg         파비콘 (1002 마크)
├── apple-touch-icon.png 아이폰 홈 화면 아이콘
├── og-image.png        SNS 공유 이미지 (1200×630)
└── DEPLOY.md           이 문서
```

---

## 2. 로컬에서 미리보기

폴더에서 아래 명령을 실행한 뒤 <http://localhost:8000> 을 엽니다.

```bash
cd cheoni-ogyeopsal-site
python3 -m http.server 8000
```

`index.html`을 더블클릭해도 대부분 보이지만, 로컬 서버로 확인해야 상대 경로와 폰트가 실제 배포와 같게 나옵니다.

---

## 3. 사진 (images/ 폴더)

실제 매장 사진 네 장이 `images/`에 들어 있습니다. 인라인 SVG 일러스트로 남아 있던 사진 자리는 모두 실제 사진으로 교체되었습니다.

| 파일 | 내용 | 크기 | 들어가는 곳 |
| --- | --- | --- | --- |
| `images/storefront.jpg` | 매장 입구, 빨간 1002 간판 | 1056×812 | About (매장 소개) |
| `images/grill-table.jpg` | 불판 위 냉동 오겹살과 파채·김치, 어리굴젓·기름장 | 960×1266 | How to eat (먹는 법) |
| `images/naengsam-sushi.jpg` | 젓가락으로 든 냉삼초밥 한 점 | 1000×1319 | Gallery |
| `images/tv-visit.jpg` | 방송 ‘밥 블레스 유’ 촬영 때 매장에서 함께 찍은 사진 | 768×685 | Gallery |

사진을 바꾸거나 더 넣을 때:

1. 권장 사양은 긴 변 1200px 이내, JPG(품질 80~85), 파일당 300KB 이하입니다. 같은 비율의 사진이면 파일명만 덮어써도 됩니다.
2. `<img>`의 `width`·`height`를 실제 픽셀 크기로 맞춰 주세요. 레이아웃이 흔들리지 않습니다.
3. `alt`는 페이지 언어에 맞춰 사진 내용을 설명합니다. `loading="lazy"`와 `decoding="async"`는 그대로 두세요.
4. 사진 틀은 `styles.css`의 클래스로 정합니다.
   - `.shot-media--photo` — 4:3 비율로 꽉 채우기(`object-fit: cover`)
   - `.shot-media--portrait` — 3:4 세로 비율 (먹는 법 사진)
   - `.shot-media--natural` — 사진 원래 비율 그대로 (Gallery)
5. 사진은 네 언어 페이지(`index.html`, `en/index.html`, `ja/index.html`, `zh/index.html`)에 모두 들어 있으므로 함께 수정하세요. 하위 폴더 페이지에서는 경로가 `../images/...`가 됩니다.

`og-image.png`는 지금도 브랜드 타이포그래피 이미지입니다. 공유 이미지를 실제 사진으로 바꾸려면 1200×630px로 만들어 같은 파일명으로 덮어쓰면 됩니다.

---

## 4. 도메인 주소 바꾸기 (가장 중요)

지금 모든 파일은 임시 주소 **`https://example.com`** 을 사용합니다. 실제 도메인으로 반드시 바꿔야 합니다.

`https://example.com` 이 들어 있는 파일 (모두 7개):

- `index.html`, `en/index.html`, `ja/index.html`, `zh/index.html` — canonical, hreflang, Open Graph, JSON-LD
- `sitemap.xml`
- `robots.txt`
- `llms.txt`

한 번에 바꾸는 명령 (macOS/Linux):

```bash
cd cheoni-ogyeopsal-site
grep -rl "https://example.com" . | xargs sed -i '' 's|https://example.com|https://내도메인.com|g'
```

> Linux에서는 `sed -i ''` 대신 `sed -i`를 사용하세요.
> Cloudflare Pages 기본 주소를 쓴다면 예: `https://cheoni-ogyeopsal.pages.dev`

바꾼 뒤 확인:

```bash
grep -rn "example.com" . || echo "남은 임시 주소 없음"
```

---

## 5. 무료 배포 — Cloudflare Pages

### 방법 A. 폴더 업로드 (가장 빠름)

1. <https://dash.cloudflare.com> 로그인 → **Workers & Pages** → **Create** → **Pages** → **Upload assets**
2. 프로젝트 이름 입력 (예: `cheoni-ogyeopsal`)
3. `cheoni-ogyeopsal-site` 폴더 **안의 내용물**을 끌어다 놓기
   - `index.html`이 업로드 루트에 있어야 합니다. 폴더째 넣으면 `cheoni-ogyeopsal-site/index.html`이 되어 주소가 어긋납니다.
4. **Deploy site** → `https://프로젝트명.pages.dev` 주소가 나옵니다.

### 방법 B. Git 연동 (수정할 때 자동 배포)

1. 이 폴더를 GitHub 저장소에 올립니다.
2. Cloudflare Pages → **Connect to Git** → 저장소 선택
3. 설정:
   - Framework preset: **None**
   - Build command: **(비워 둠)**
   - Build output directory: **`/`** (저장소 루트에 사이트를 올린 경우)
4. Save and Deploy.

---

## 6. 무료 배포 — Vercel

1. <https://vercel.com> 로그인 → **Add New → Project**
2. Git 저장소를 연결하거나, CLI 사용:

```bash
cd cheoni-ogyeopsal-site
npx vercel
```

3. 설정:
   - Framework Preset: **Other**
   - Build Command: **(비워 둠)**
   - Output Directory: **`.`**
4. Deploy → `https://프로젝트명.vercel.app`

---

## 7. 커스텀 도메인 연결

- **Cloudflare Pages**: 프로젝트 → **Custom domains** → 도메인 추가 → 안내되는 CNAME 레코드를 DNS에 등록. SSL은 자동.
- **Vercel**: 프로젝트 → **Settings → Domains** → 도메인 추가 → CNAME(`cname.vercel-dns.com`) 또는 A 레코드 등록.

연결 후 4번의 도메인 교체를 **실제 도메인 기준으로 다시** 실행하고 재배포하세요.

---

## 8. 배포 후 체크리스트

| 확인 항목 | 주소 / 도구 |
| --- | --- |
| 한국어 페이지 | `https://내도메인.com/` |
| 영어 페이지 | `https://내도메인.com/en/` |
| 일본어 페이지 | `https://내도메인.com/ja/` |
| 중국어 페이지 | `https://내도메인.com/zh/` |
| robots.txt | `https://내도메인.com/robots.txt` |
| sitemap.xml | `https://내도메인.com/sitemap.xml` |
| llms.txt | `https://내도메인.com/llms.txt` |
| 구조화 데이터 | [Google Rich Results Test](https://search.google.com/test/rich-results) |
| 스키마 검증 | [Schema.org Validator](https://validator.schema.org/) |
| 모바일 속도 | [PageSpeed Insights](https://pagespeed.web.dev/) |

### 검색엔진 등록

1. **Google Search Console** — 속성 추가 → 소유 확인 → `sitemap.xml` 제출
2. **네이버 서치어드바이저** — 사이트 등록 → 소유 확인(HTML 파일 또는 meta 태그) → `sitemap.xml` 제출 (robots.txt에 `Yeti` 허용 완료)
3. **Bing Webmaster Tools** — 선택 사항

### AI 검색 확인

- `llms.txt`가 주소에서 바로 열리는지 확인
- ChatGPT·Perplexity에 "천이오겹살 합정본점 영업시간"처럼 물어 실제로 인용되는지 확인 (색인까지 수일~수주 걸릴 수 있음)
- JSON-LD는 네 페이지 모두 `Restaurant`, `Menu`, `FAQPage`, `OpeningHoursSpecification`, `PostalAddress`, `GeoCoordinates`를 포함합니다.

---

## 9. 내용 수정 시 주의

- **가격·영업시간**은 네 언어 페이지와 `llms.txt`에 모두 들어 있습니다. 바꿀 때 다섯 곳을 함께 수정하세요.
  - `index.html` (화면 + JSON-LD)
  - `en/index.html` (화면 + JSON-LD)
  - `ja/index.html` (화면 + JSON-LD)
  - `zh/index.html` (화면 + JSON-LD)
  - `llms.txt`
- **전화번호**는 `tel:+8223252920` 형식으로 들어 있습니다. 표시용 `02-325-2920`과 함께 바꿔 주세요.
- **인스타그램**: `https://www.instagram.com/1002_suk2` — 푸터, Instagram 섹션, JSON-LD `sameAs`에 들어 있습니다.
- **사진**: 네 장 모두 `images/`에 있고, `사진 자리` 배지는 남아 있지 않습니다. 사진을 바꾸면 네 언어 페이지의 `alt`와 설명 문구를 함께 확인하세요.
- 새 메뉴를 추가하면 JSON-LD의 `Menu` 항목에도 같은 이름·가격으로 추가하는 것이 좋습니다.
- `sitemap.xml`의 `lastmod`를 수정일로 바꿔 주세요.

---

## 10. 참고

- 폰트는 Google Fonts(Noto Sans KR/JP/SC, 영어는 Noto Sans)에서 불러옵니다. 중국 내 방문자가 많다면 폰트를 직접 호스팅하는 것도 방법입니다.
- 이미지는 모두 사이트 안의 `images/`에 있어 외부 링크 때문에 깨질 일이 없습니다. 새 사진도 `images/`에 넣고 상대 경로로 연결하세요.
- `og-image.png`는 매장 사진이 아닌 브랜드 타이포그래피 이미지입니다. 실제 매장 사진으로 바꾸려면 1200×630px로 제작해 같은 파일명으로 덮어쓰면 됩니다.
