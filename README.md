# AI 헌법 · AI Constitution — 공개 웹사이트 (GitHub Pages)

《인간과 인공지능의 공존을 위한 헌법》 **AI 헌법 제1판 — 공개 초안**을 인터넷에 공개하기 위한 정적 웹사이트 패키지입니다.
`index.html` 하나로 완전하게 동작하며, 외부 CDN이나 빌드 도구 없이 GitHub Pages에 그대로 올려 쓸 수 있습니다.

🌐 **공개 사이트:** <https://jy12345503-star.github.io/ai-constitution/>

[English version ↓](#english)

---

## 1. 이 폴더에 담긴 것

| 파일 | 설명 |
|---|---|
| [`index.html`](./index.html) | 공개 웹사이트 본체 — 한국어·English 전체 본문, 조문 검색, 목차, 라이트/다크 모드 |
| [AI-헌법-제1판.pdf](./AI-%ED%97%8C%EB%B2%95-%EC%A0%9C1%ED%8C%90.pdf) | 한국어 정본 PDF (35쪽) |
| [AI-헌법-제1판.md](./AI-%ED%97%8C%EB%B2%95-%EC%A0%9C1%ED%8C%90.md) | 한국어 원문 Markdown |
| [AI-헌법-제1판-요약해설.md](./AI-%ED%97%8C%EB%B2%95-%EC%A0%9C1%ED%8C%90-%EC%9A%94%EC%95%BD%ED%95%B4%EC%84%A4.md) | 한국어 요약해설 (길잡이) |
| [AI-Constitution-v1-en.pdf](./AI-Constitution-v1-en.pdf) | English PDF (38 pages) |
| [AI-Constitution-v1-en.md](./AI-Constitution-v1-en.md) | English Markdown |
| [`robots.txt`](./robots.txt) | 검색엔진 수집 허용 + 사이트맵 위치 |
| [`sitemap.xml`](./sitemap.xml) | 공개 페이지·문서 URL 목록 (검색엔진 제출용) |
| `.nojekyll` | GitHub Pages에서 Jekyll 변환 없이 파일을 그대로 배포하기 위한 빈 파일 |

## 2. 웹사이트 기능

- 상단 **`한국어` / `English` 즉시 전환** (본문·목차·검색·안내문까지 함께 전환)
- **전체 본문 수록**: 한국어 — 머리말·전문·제1장~제10장(제1조~제80조)·부칙(제1조~제5조)·부록 1~3 / English — Foreword·Preamble·Chapter 1~10·Supplementary Provisions·Appendices 1~3
- **장별 목차 사이드바(아코디언)** 와 **키워드 실시간 검색** (조문 번호·단어 검색, 결과 클릭 시 해당 조문으로 이동·형광 표시)
- **라이트 / 다크 모드** (기기 설정을 따르며, 오른쪽 위 버튼으로 수동 전환)
- **PDF·Markdown 내려받기** 버튼 4개 (한국어 PDF/MD, English PDF/MD)
- 모바일·태블릿·데스크톱 반응형, 외부 CDN 의존 없음

## 3. 12개국 선정 기준 요약

이 헌법은 세계 모든 국가가 아니라 **객관적 지표에서 상위권이면서 서로 다른 제도적 전통을 대표하는 12개국**의 헌법을 핵심 참조국으로 삼았습니다.

- **네 가지 지표**: ① 1인당 GDP(IMF, *World Economic Outlook* 2026년 10월) ② 인간개발지수 HDI(UNDP, *Human Development Report 2026*) ③ WJP 법치주의 지수 2026 ④ 세계행복보고서 2026
- **규칙**: 네 지표 가운데 **3개 이상에서 세계 20위권**에 드는 국가를 자동 후보로 선정(10개국)하고, **질적 기준**으로 2개국을 보충 — 디지털 거버넌스 선도국 **에스토니아**, 비교 가능한 동아시아 대륙법계 헌법 전통을 가진 **대한민국**
- **12개국**: 덴마크 · 노르웨이 · 핀란드 · 스웨덴 · 아이슬란드 · 스위스 · 독일 · 네덜란드 · 아일랜드 · 싱가포르 · 에스토니아 · 대한민국
- **참조 국제 규범**: EU 인공지능법(Regulation (EU) 2024/1689), 유네스코 AI 윤리 권고(2021), OECD AI 원칙(2019·2024 개정), 유럽평의회 AI 기본협약(CETS 225, 2024)
- 지표 표와 조항별 대조표는 본문 **부록 1·2**, 출처는 **부록 3**에 있습니다.

## 4. 공개 주소

이 사이트의 공개 주소는 **https://jy12345503-star.github.io/ai-constitution/** 입니다.

| 파일 | 반영된 주소 |
|---|---|
| `index.html` | `<link rel="canonical" href="https://jy12345503-star.github.io/ai-constitution/">` 와 JSON-LD의 `"url": "https://jy12345503-star.github.io/ai-constitution/"` |
| `robots.txt` | `Sitemap: https://jy12345503-star.github.io/ai-constitution/sitemap.xml` |
| `sitemap.xml` | 모든 `<loc>https://jy12345503-star.github.io/ai-constitution/...</loc>` 값 (6곳) |

> 다른 호스팅(Cloudflare Pages, Netlify 등)으로 옮기게 되면 위 세 파일의 주소만 새 주소로 바꾸면 됩니다.

## 5. 브라우저에서 열리게 하기 — GitHub Pages 공개

1. GitHub에 로그인 → 오른쪽 위 **`+` → New repository** → 저장소 이름(예: `ai-constitution`), 공개 범위 **Public** 선택 → **Create repository**
2. 저장소 화면에서 **Add file → Upload files** 로 이 폴더의 파일을 **모두** 올리고 **Commit changes** *(또는 git으로 push)*
   ```bash
   git remote add origin https://github.com/<사용자명>/<저장소이름>.git
   git push -u origin main
   ```
3. 저장소의 **Settings → Pages** 로 이동
4. **Build and deployment → Source** 에서 `Deploy from a branch` 선택 → **Branch**: `main`, 폴더: `/ (root)` → **Save**
5. 1~3분 뒤 `https://jy12345503-star.github.io/ai-constitution/` 을 브라우저에서 열어 확인 (이미 설정 완료되어 위 주소로 열립니다)

> GitHub Pages 무료 공개는 저장소가 **Public**이어야 합니다. `.nojekyll` 파일이 있어서 파일이 그대로 제공됩니다.

## 6. 구글 검색에 노출되게 하기 — Google Search Console

1. [Google Search Console](https://search.google.com/search-console) 접속 → **속성 추가** → **URL 접두어** → 사이트 주소 `https://jy12345503-star.github.io/ai-constitution/` 입력
2. 소유권 확인에서 **HTML 태그** 방식 선택 → `<meta name="google-site-verification" content="...">` 코드가 나옴
3. 그 코드를 `index.html`의 `<head>` 안에 있는 주석에서 찾아 바꿔 넣고, 주석 기호(`<!--` 와 `-->`)를 지운 뒤 저장(커밋):
   ```html
   <!-- ▼ Google Search Console 소유권 확인(HTML 태그 방식): 발급받은 content 값을 넣고 이 주석을 해제하세요.
   <meta name="google-site-verification" content="GOOGLE_SITE_VERIFICATION_CODE" /> -->
   ```
4. Search Console에서 **확인** 클릭
5. 왼쪽 메뉴 **Sitemaps** → `https://jy12345503-star.github.io/ai-constitution/sitemap.xml` 입력 → **제출**
6. 위쪽 검색창(**URL 검사**)에 사이트 주소 입력 → **색인 생성 요청**

## 7. 네이버 검색에 노출되게 하기 — 네이버 서치어드바이저

1. [네이버 서치어드바이저](https://searchadvisor.naver.com) 접속 → **웹마스터 도구** → **사이트 등록** → 사이트 주소 `https://jy12345503-star.github.io/ai-constitution/` 입력
2. 소유권 확인에서 **HTML 태그** 방식의 `<meta name="naver-site-verification" content="...">` 코드 확인
3. `index.html`의 `<head>` 안 주석을 찾아 `content` 값을 바꿔 넣고 주석 기호를 지운 뒤 저장(커밋):
   ```html
   <!-- ▼ 네이버 서치어드바이저 소유권 확인(HTML 태그 방식): 발급받은 content 값을 넣고 이 주석을 해제하세요.
   <meta name="naver-site-verification" content="NAVER_SITE_VERIFICATION_CODE" /> -->
   ```
4. 서치어드바이저에서 **확인** 클릭
5. **요청 → 사이트맵 제출** 에서 `sitemap.xml` 제출
6. **요청 → 웹페이지 수집** 에서 첫 페이지(`/`)를 수집 요청

## 8. 얼마나 걸리나요?

- 등록하자마자 바로 검색에 나오지는 않습니다. **Google 색인까지 보통 며칠~몇 주**, **네이버도 며칠** 걸릴 수 있습니다.
- 확인 방법: Google·네이버에서 `site:사이트주소` 검색, 또는 Search Console의 **색인 생성 → 페이지**, 서치어드바이저의 수집·색인 현황 메뉴
- 색인이 안 될 때 흔한 원인: ① canonical·sitemap 주소 불일치 ② 저장소가 Private ③ Pages 설정을 아직 안 함 ④ 제출 직후라 아직 대기 중
- `robots.txt`는 모든 검색엔진을 허용(`User-agent: *` / `Allow: /`)하고 있습니다. 웹사이트의 `<head>`에도 `robots`·`description`·`og:*` 메타 태그와 구조화 데이터(JSON-LD)를 넣어 두었습니다.

## 9. 개방형 공개 초안 안내

> **이 문서는 개방형 공개 초안입니다.** 인류가 인공지능(AI)과 함께 살아가기 위해 필요한 규범적 기초를 제안하는 시론적 헌법입니다. 법적 효력은 없으며, 어느 국가나 국제기구의 공식 입장을 대표하지 않습니다.
>
> **자유로운 이용을 환영합니다.** 누구나 이 문서를 읽고, 인용하고, 복제하고, 번역하고, 토론하며, 비판하고, 개선안을 제안할 수 있습니다. 상업적 이용을 포함한 재배포 시에는 출처(「인간과 인공지능의 공존을 위한 헌법 — AI 헌법 제1판」)를 밝혀 주시기 바랍니다.
>
> *이 헌법 초안은 공개된 논의와 개선을 위하여 자유롭게 이용할 수 있습니다. 인용 시 출처를 밝혀 주시기 바랍니다.*
> *제정 제안: AI 헌법 제정 프로젝트 · AI 공동 초안 — 제1판, 2026년 12월.*

## 10. 기술 메모

- `index.html`은 한국어·영어 Markdown 원문 전체를 Python 스크립트로 HTML로 변환해 내장한 **단일 파일**입니다 (CSS·JS 인라인, 외부 요청 없음).
- 검색엔진이 읽을 수 있도록 의미 있는 제목 구조(`h1`–`h3`), `<title>`, `<meta name="description">`, Open Graph 태그, `rel="canonical"`, JSON-LD를 포함합니다.
- `sitemap.xml`의 문서 URL은 한글 파일명을 URL 인코딩한 형태입니다.

---

<a id="english"></a>

# English

A static website package to publish **The Constitution for the Coexistence of Humans and Artificial Intelligence — AI Constitution, First Edition (Public Draft)**. Everything works from a single `index.html`, with no CDN or build step.

🌐 **Live site:** <https://jy12345503-star.github.io/ai-constitution/>

## What is in this folder

| File | Description |
|---|---|
| [`index.html`](./index.html) | The website: full Korean & English text, article search, contents sidebar, light/dark mode |
| [AI-헌법-제1판.pdf](./AI-%ED%97%8C%EB%B2%95-%EC%A0%9C1%ED%8C%90.pdf) | Korean PDF (35 pages) |
| [AI-헌법-제1판.md](./AI-%ED%97%8C%EB%B2%95-%EC%A0%9C1%ED%8C%90.md) | Korean Markdown |
| [AI-헌법-제1판-요약해설.md](./AI-%ED%97%8C%EB%B2%95-%EC%A0%9C1%ED%8C%90-%EC%9A%94%EC%95%BD%ED%95%B4%EC%84%A4.md) | Korean summary guide |
| [AI-Constitution-v1-en.pdf](./AI-Constitution-v1-en.pdf) | English PDF (38 pages) |
| [AI-Constitution-v1-en.md](./AI-Constitution-v1-en.md) | English Markdown |
| [`robots.txt`](./robots.txt) | Crawler allow-list and sitemap location |
| [`sitemap.xml`](./sitemap.xml) | List of public URLs for search engines |
| `.nojekyll` | Empty file so GitHub Pages serves the files as-is |

## 12 reference countries — selection criteria (summary)

The Constitution draws on the constitutions of 12 countries that rank high on objective indicators while representing different institutional traditions.

- **Four indicators**: GDP per capita (IMF, *World Economic Outlook*, Oct 2026); HDI (UNDP, *Human Development Report 2026*); WJP Rule of Law Index 2026; World Happiness Report 2026.
- **Rule**: countries in the **global top 20 on at least 3 of the 4 indicators** became automatic candidates (10 countries), plus two added on qualitative grounds — **Estonia** (digital-governance pioneer) and the **Republic of Korea** (comparable East Asian civil-law constitutional tradition).
- **The 12 countries**: Denmark, Norway, Finland, Sweden, Iceland, Switzerland, Germany, the Netherlands, Ireland, Singapore, Estonia, Republic of Korea.
- **International norms referenced**: EU AI Act (Regulation (EU) 2024/1689), UNESCO Recommendation on the Ethics of AI (2021), OECD AI Principles (2019, amended 2024), Council of Europe Framework Convention on AI (CETS 225, 2024).

## Public address

The public address of this site is **https://jy12345503-star.github.io/ai-constitution/**.

| File | Address used |
|---|---|
| `index.html` | `<link rel="canonical" href="https://jy12345503-star.github.io/ai-constitution/">` and the JSON-LD `"url": "https://jy12345503-star.github.io/ai-constitution/"` |
| `robots.txt` | `Sitemap: https://jy12345503-star.github.io/ai-constitution/sitemap.xml` |
| `sitemap.xml` | every `<loc>https://jy12345503-star.github.io/ai-constitution/...</loc>` value (6 places) |

> If you move the site to another host (Cloudflare Pages, Netlify, etc.), update the address in those three files.

## Publish with GitHub Pages

1. On GitHub: **+ → New repository** → name it (e.g. `ai-constitution`), choose **Public**, create it.
2. **Add file → Upload files** and upload every file in this folder → **Commit changes** (or push with git).
3. **Settings → Pages**.
4. **Build and deployment → Source**: `Deploy from a branch` → **Branch**: `main`, folder `/ (root)` → **Save**.
5. After 1–3 minutes, open `https://jy12345503-star.github.io/ai-constitution/` in a browser (already configured and live).

## Google Search Console

1. Open [Google Search Console](https://search.google.com/search-console) → **Add property** → **URL prefix** → enter `https://jy12345503-star.github.io/ai-constitution/`.
2. Choose the **HTML tag** verification method and copy the `<meta name="google-site-verification" content="...">` tag.
3. In the `<head>` of `index.html`, uncomment the placeholder comment and paste your value in place of `GOOGLE_SITE_VERIFICATION_CODE`, then commit.
4. Click **Verify**.
5. **Sitemaps** → submit `https://jy12345503-star.github.io/ai-constitution/sitemap.xml`.
6. Use **URL Inspection** → **Request indexing**.

## Naver Search Advisor

1. Open [Naver Search Advisor](https://searchadvisor.naver.com) → **Webmaster tools** → **Add site** → enter `https://jy12345503-star.github.io/ai-constitution/`.
2. Choose the **HTML tag** method and copy the `<meta name="naver-site-verification" content="...">` tag.
3. In `index.html`, replace `NAVER_SITE_VERIFICATION_CODE` in the commented placeholder with your value, uncomment it, and commit.
4. Click **Verify** → **Request → Submit sitemap** with `sitemap.xml` → **Request → Collect web pages** for `/`.

## How long does it take?

- Nothing appears in search immediately. **Google indexing usually takes days to weeks**; **Naver usually takes days**.
- Check with `site:<your address>` or the indexing status pages in Search Console / Search Advisor.
- Common reasons for not being indexed: canonical/sitemap address mismatch, repository still Private, Pages not enabled, or the submission is simply still pending.

## Open public draft notice

> **This document is an open public draft.** It is a speculative constitution proposing the normative foundation humanity needs in order to live alongside artificial intelligence (AI). It has no legal force and does not represent the official position of any State or international organization.
>
> **Free use is welcome.** Anyone may read, quote, reproduce, translate, discuss, criticize, and propose improvements to this document. When redistributing it, including for commercial purposes, please acknowledge the source (The Constitution for the Coexistence of Humans and Artificial Intelligence — AI Constitution, First Edition).
>
> *This constitutional draft may be freely used for public discussion and improvement. Please acknowledge the source when citing it.*
> *Draft Proposal: AI Constitution Initiative · Joint AI Draft — First Edition, December 2026.*
