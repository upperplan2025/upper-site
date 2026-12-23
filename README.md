# 어퍼 & 어퍼링크 (Upper & Upperlink) 공동 공식 홈페이지 — 배포 안내 (서버비 0원)

`(주)어퍼링크`와 `(주)어퍼`가 **함께 쓰는 공동 공식 홈페이지**입니다. 정적 HTML 페이지 하나로 만든 사이트로, 빌드 도구도, 서버도, 매달 나가는 비용도 없습니다.
GitHub Pages 또는 Cloudflare Pages에 이 폴더를 그대로 올리면 끝나며, 5분이면 인터넷에 공개됩니다.

- **어퍼 & 어퍼링크 (Upper & Upperlink)** — 다음 챕터를 함께 만들어 갑니다
- `(주)어퍼링크` (Upperlink) — 서울 · 취업·창업·전직 교육 · 서울특별시 금천구 범안로17길 22, 7층 (금천50플러스센터) · 사업자등록번호 308-87-03765
- `(주)어퍼` (Upper) — 경기 · 민간자격과정 및 경기권 사업 · 경기도 김포시 · 사업자등록번호 130-88-03489

## 1. 파일 구성

| 파일 | 용도 |
|---|---|
| `index.html` | 홈페이지 전체 (공동 운영 법인 소개·주요 사업·수행 사례 7개 지자체·진행 절차·FAQ·연락처). SEO/GEO용 구조화 데이터(JSON-LD: Organization — subOrganization으로 두 법인 표기, FAQPage) 포함 |
| `llms.txt` | ChatGPT·Claude·Perplexity 등 AI 검색 크롤러용 회사 요약 (공동 운영 법인·수치·사례 7곳·FAQ·연락처) |
| `robots.txt` | 검색 봇 전체 허용 + AI 크롤러 허용 + sitemap 안내 |
| `sitemap.xml` | 검색엔진에 제출할 사이트맵 (단일 페이지) |
| `assets/upper-logo.png` | Upper(`(주)어퍼`) 로고 PNG (2026-12-16 상표 견본용 원본) |
| `assets/upperlink-logo.png` | Upperlink(`(주)어퍼링크`) 로고 PNG (2026-12-16 상표 견본용 원본) |
| `assets/favicon.svg` | 브라우저 탭 아이콘 |
| `assets/og-image.png` | 카카오톡·SNS 공유 미리보기 이미지 (1200×630, 어퍼 & 어퍼링크) |
| `README.md` | 이 안내서 |

> 배포할 때는 **이 폴더의 내용물 전체**(index.html, llms.txt, robots.txt, sitemap.xml, assets/)를 올리면 됩니다. README.md는 올려도 되고 빼도 됩니다.

---

## 2. 5분 배포 — 방법 A: Cloudflare Pages (추천, 가입만 하면 바로)

1. https://dash.cloudflare.com 에서 무료 계정을 만듭니다.
2. 왼쪽 메뉴 **Workers & Pages → Create → Pages → Upload assets** (Direct Upload) 를 선택합니다.
3. 프로젝트 이름을 `upperlink-site` 로 정하고, 이 폴더(`upperlink-site`)를 통째로 끌어다 놓습니다.
4. **Deploy site** 를 누릅니다. 1분 안에 `https://upperlink-site.pages.dev` 같은 주소가 생깁니다.
5. 이후 수정할 때는 같은 프로젝트에서 **Create new deployment** 로 폴더를 다시 올리면 됩니다.

- 무료 플랜: 정적 자산 트래픽 무제한, HTTPS 자동, 커스텀 도메인 연결 무료.

## 3. 5분 배포 — 방법 B: GitHub Pages

1. GitHub에 새 저장소 `upperlink-site` 를 만듭니다 (Public).
2. **Add file → Upload files** 로 이 폴더의 모든 파일을 업로드하고 Commit 합니다.
3. 저장소 **Settings → Pages → Build and deployment → Source: Deploy from a branch**, Branch: `main`, 폴더: `/ (root)` 를 선택하고 Save.
4. 1~2분 뒤 `https://<깃허브아이디>.github.io/upperlink-site/` 에서 열립니다.

> ⚠️ GitHub Pages 주소는 `https://아이디.github.io/upperlink-site/` 처럼 하위 경로가 붙습니다. 그대로 쓰려면 `index.html`의 canonical·og:url·og:image, JSON-LD의 `url`·`@id`·`logo`, `robots.txt`의 Sitemap, `sitemap.xml`의 `<loc>`, `llms.txt`의 링크를 모두 그 주소로 바꿔야 합니다. **커스텀 도메인(예: upperlink.co.kr)을 붙이는 편이 훨씬 깔끔합니다.**

---

## 4. 도메인 연결 (선택 — 연 1~2만 원대)

`.co.kr` 도메인은 국내 등록대행사(가비아·후이즈·카페24 등)에서 **연 1~2만 원대**에 살 수 있습니다.
원하면 지금 쓰는 `upperlife.my.canva.site` 대신 `upperlink.co.kr` 같은 주소로 공식 홈페이지를 운영할 수 있습니다.

- **Cloudflare Pages**: 프로젝트 → Custom domains → Add a domain → 도메인 입력 → 안내되는 DNS 레코드(CNAME)를 도메인 대행사 DNS에 추가하면 HTTPS 인증서가 자동 발급됩니다.
- **GitHub Pages**: 저장소 → Settings → Pages → Custom domain 에 도메인 입력 → 도메인 대행사 DNS에 CNAME(`<아이디>.github.io`)을 추가합니다. (apex 도메인이면 A 레코드 4개 안내가 나옵니다.)

### 도메인을 정했으면 바꿔야 하는 곳 (교체 체크리스트)

`https://upperplan2025.github.io/upper-site` 를 실제 주소로 일괄 바꾸기(메모장/VS Code의 바꾸기 기능 사용):

- [ ] `index.html` — `<link rel="canonical">`, `og:url`, `og:image`, `twitter:image`, JSON-LD 2개(`Organization`의 `url`·`@id`·`logo`와 `subOrganization` 2곳의 `url`·`@id`·`logo`, `FAQPage`의 `@id`)
- [ ] `robots.txt` — `Sitemap:` 주소
- [ ] `sitemap.xml` — `<loc>` 주소와 `<!-- -->` 안내 주석
- [ ] `llms.txt` — `## 주요 페이지` 링크 3개
- [ ] `index.html` 상단 주석의 도메인 안내 문구(정리용)

---

## 5. 검색엔진 등록 (배포 후 10분)

사이트를 공개한 다음 주소를 검색엔진에 알려야 노출이 시작됩니다.

### 네이버 서치어드바이저 (한국에서 가장 중요)
1. https://searchadvisor.naver.com/ 로그인 → **웹마스터 도구 → 사이트 등록**
2. 사이트 주소(예: `https://upperplan2025.github.io/upper-site/`) 입력
3. 소유확인: **HTML 태그** 방식이면 안내된 `<meta name="naver-site-verification" content="...">` 를 `index.html`의 `<head>` 안에 붙여 다시 배포하고 [확인] 클릭
4. 등록 후 **요청 → 사이트맵 제출** 에서 `sitemap.xml` 제출, **웹페이지 수집**에서 첫 페이지 수집 요청

### 구글 서치 콘솔
1. https://search.google.com/search-console 로그인 → **URL 접두어** 방식으로 사이트 주소 입력
2. 소유확인: **HTML 태그** 방식이면 `<meta name="google-site-verification" content="...">` 를 `<head>`에 붙여 다시 배포
3. **Sitemaps → 새 사이트맵 추가** 에서 `sitemap.xml` 제출

### 그 밖에 (선택)
- 다음 검색 등록: https://search.daum.net/register
- Bing 웹마스터 도구: https://www.bing.com/webmasters (Bing은 ChatGPT 검색과도 연동됩니다)
- 구글 서치 콘솔의 소유확인만 해 두면 Bing 쪽은 구글에서 가져올 수 있습니다.

---

## 6. 내용을 고칠 때

- **문의처·수치·사례·사업 소개**: `index.html` 안에서 해당 문단을 직접 고칩니다.
- **FAQ를 고칠 때는 꼭 세 곳을 같이!** `#faq` 화면의 질문·답변(`<details class="faq-item">`), `<head>`의 `application/ld+json`(FAQPage), `llms.txt`의 FAQ가 **글자 하나까지 같아야** 구글 FAQ 리치 결과와 AI 검색이 일치합니다.
- **수치를 바꿀 때**: 화면(`.stat-num`), JSON-LD `Organization`의 `description`, `llms.txt`의 `누적 지표` 세 곳을 함께 바꿉니다.
- **로고를 바꿀 때**: `assets/upper-logo.png`·`assets/upperlink-logo.png` 파일을 같은 이름으로 교체합니다. (원본은 `attachments/2026-12-16/Upper_Logo_Color Type-*.png`, `Upperlink_Logo_Color Type-*.png`)
- **사례를 고칠 때**: `#cases` 카드는 12열 그리드입니다. 2건 지자체 카드에는 `case-card wide`(데스크톱 3장 한 줄), 1건 지자체 카드에는 `case-card`(4장 한 줄), 수행 법인 배지는 `org-badge upperlink` / `org-badge upper` 클래스를 씁니다. 금액은 나라장터 공개 계약분만 적고, 비공개·소규모 내부 사업은 금액 없이 기간·인원만 적습니다.
- **공유 미리보기 이미지**: `assets/og-image.png` (1200×630) 를 교체합니다. 캡처를 다시 만들려면 파일을 참고하세요.

## 7. 이 페이지가 AI 검색에 잘 잡히는 이유

- 구조화 데이터: `Organization`(어퍼 & 어퍼링크 — 회사명·슬로건·연락처·서비스 목록, `subOrganization`으로 `(주)어퍼링크`·`(주)어퍼` 두 법인의 사업자등록번호·주소 표기) + `FAQPage`(화면 FAQ 6문항과 1:1 대응)
- 사례 섹션: 7개 지자체(은평·오산·남양주·송파·영등포·광명·강북) 카드, 카드마다 수행 법인 배지(`(주)어퍼링크` / `(주)어퍼`) 표시
- 시맨틱 HTML: `header / main / section / article / ol / dl / details / footer`, 각 섹션 `aria-labelledby`
- `FAQ` 질문을 실제 담당자가 검색하는 자연어 문장으로 작성 ("중장년 교육 위탁 기획사는 어디가 있나요?" 등)
- `/llms.txt` 로 회사·사례·FAQ를 AI 크롤러가 읽기 쉽게 요약
- `robots.txt` 에서 GPTBot·OAI-SearchBot·ClaudeBot·PerplexityBot·Google-Extended·네이버 Yeti 등 AI 봇까지 허용
- 외부 의존 최소화: Pretendard CDN 1개(실패해도 시스템 폰트로 자동 표시), 이미지 로컬 로드, JS 0개 → 빠르고 깨짐 없음

## 8. 참고 — 확인된 사실 출처

- 누적 지표·사업 분야·협력 기관(신한라이프·도로교통공단): 기존 홈페이지 https://upperlife.my.canva.site/upperlink
- 대표 수행 사례 계약 시기·금액: 나라장터 공개 계약 및 지자체 자료 확인분 (은평·송파·영등포·오산 상하반기·남양주 2건). 광명시(강사 파견)·강북구는 비공개·소규모 사업으로 금액 없이 기간·인원만 표기
- 사업자등록번호: `(주)어퍼링크` 308-87-03765(공개 계약 DB), `(주)어퍼` 130-88-03489(공개 계약 DB 기준, 경기도 김포시)
- 로고: 2026-12-16 상표 출원용 `Upper`·`Upperlink` 로고 PNG
