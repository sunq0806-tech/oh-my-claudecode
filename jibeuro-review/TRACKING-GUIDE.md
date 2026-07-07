# '집으로' 트래킹 코드 설치 가이드 (스텝 바이 스텝)

> 순서대로 따라 하시면 됩니다. **0번 → 1번 → 2번 → 3번**까지가 필수,
> 4번·5번은 선택입니다. 전부 무료입니다.

---

## 0. 시작 전 필수 확인: 사이트가 "외부에서" 열리는지

검수 중 외부(서버)에서 `https://jibeuro.vercel.app` 접속 시 **403 Forbidden**이
반환되는 것을 확인했습니다. 본인 기기에서는 열려도, 외부 크롤러가 403을 받으면
**구글·네이버에 절대 색인되지 않고 모든 SEO 작업이 무효**가 됩니다.
(실제로 현재 구글에서 `jibeuro.vercel.app` 검색 시 결과가 없습니다.)

1. 아이패드 Safari에서 **시크릿(비공개) 탭**을 열고, Vercel에 로그인돼 있지 않은
   상태로 `https://jibeuro.vercel.app` 접속
2. 로그인 요구나 403 화면이 나오면 → Vercel 대시보드에서 해제해야 합니다:
   - vercel.com 로그인 → `jibeuro` 프로젝트 클릭
   - **Settings → Deployment Protection**
   - **Vercel Authentication**을 **Disabled**로 변경 → Save
3. 다시 시크릿 탭에서 접속해 앱 첫 화면이 바로 보이면 통과 ✅

---

## 1. Vercel Analytics (가장 쉬움, 5분, 강력 추천)

쿠키를 쓰지 않아 동의 배너가 필요 없고, Vercel에 이미 배포돼 있으므로 설치가 가장 간단합니다.
방문자 수·페이지뷰·유입 국가를 볼 수 있습니다.

1. vercel.com → `jibeuro` 프로젝트 → 상단 **Analytics** 탭 클릭
2. **Enable** 버튼 클릭
3. 코드에 스크립트 한 줄 추가:
   - **순수 HTML 프로젝트라면** `index.html`의 `</body>` 바로 위에:
     ```html
     <script defer src="/_vercel/insights/script.js"></script>
     ```
   - **React(Vite/Next) 프로젝트라면** 터미널에서 `npm i @vercel/analytics` 후
     최상위 컴포넌트에:
     ```jsx
     import { Analytics } from '@vercel/analytics/react';
     // ...
     <Analytics />
     ```
4. 다시 배포 → Analytics 탭에서 30분 내 데이터 확인

---

## 2. Google Search Console (구글 검색 등록, 10분)

구글에 "이 사이트를 색인해 주세요"라고 알리는 절차입니다. 트래킹이라기보다
**색인 등록 + 검색 유입 키워드 확인** 도구이며, SEO의 필수 관문입니다.

1. https://search.google.com/search-console 접속 → 구글 계정 로그인
2. **속성 추가 → URL 접두어** 선택 → `https://jibeuro.vercel.app` 입력
3. 소유권 확인 방법 중 **HTML 태그** 선택 → 아래 같은 태그가 발급됩니다:
   ```html
   <meta name="google-site-verification" content="발급받은코드" />
   ```
4. 이 태그를 `index.html`의 `<head>` 안(이번에 드린 head-snippet 아래)에 붙여넣고 재배포
5. Search Console로 돌아가 **확인** 클릭 → "소유권 확인됨" ✅
6. 좌측 메뉴 **Sitemaps** → `sitemap.xml` 입력 → 제출
7. 좌측 **URL 검사** → `https://jibeuro.vercel.app/` 입력 → **색인 생성 요청** 클릭
   (색인까지 보통 며칠~2주 걸립니다)

---

## 3. 네이버 서치어드바이저 (한국 서비스 필수, 10분)

한국 사용자는 네이버 검색 비중이 크므로 꼭 등록하세요. 절차는 구글과 거의 같습니다.

1. https://searchadvisor.naver.com 접속 → 네이버 로그인
2. **웹마스터 도구 → 사이트 등록** → `https://jibeuro.vercel.app` 입력
3. 소유권 확인: **HTML 태그** 선택 → 발급된 태그를 `<head>`에 붙여넣고 재배포:
   ```html
   <meta name="naver-site-verification" content="발급받은코드" />
   ```
4. **소유확인** 클릭 ✅
5. 좌측 **요청 → 사이트맵 제출** → `https://jibeuro.vercel.app/sitemap.xml` 제출
6. **요청 → 웹 페이지 수집** → 메인 URL 수집 요청

---

## 4. Google Analytics 4 (선택 — 상세 행동 분석이 필요할 때)

Vercel Analytics보다 자세한 분석(재방문율, 사용자 흐름, 이벤트)이 필요할 때만 설치하세요.

1. https://analytics.google.com → **관리(⚙) → 계정 만들기** → 계정 이름 예: `jibeuro`
2. 속성 이름 `집으로`, 시간대 `대한민국`, 통화 `KRW` 설정
3. 플랫폼 **웹** 선택 → URL `jibeuro.vercel.app` 입력 → **스트림 만들기**
4. 발급된 **측정 ID**(`G-XXXXXXXXXX` 형태) 복사
5. `index.html`의 `<head>` 맨 아래에 붙여넣기 (`G-XXXXXXXXXX` 2곳 교체):
   ```html
   <!-- Google tag (gtag.js) -->
   <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'G-XXXXXXXXXX');
   </script>
   ```
6. 재배포 → GA4의 **보고서 → 실시간**에서 본인 접속이 잡히면 성공 ✅

---

## 5. Microsoft Clarity (선택 — 사용자가 어디서 헤매는지 보고 싶을 때)

무료 히트맵·세션 녹화 도구입니다. UX 개선 아이디어를 얻기 좋습니다.

1. https://clarity.microsoft.com → 가입 → **New project** → URL 입력
2. **Settings → Setup → Install tracking code manually** 의 스크립트를 `<head>`에 붙여넣고 재배포

---

## ⚠️ 개인정보 주의사항 (이 앱에서는 특히 중요)

'집으로'는 **아기의 건강 상태·부모의 감정이라는 민감한 기록**을 다룹니다.

- 일기 내용, 아기 이름, 체중, 감정 값 등을 **절대 분석 이벤트로 전송하지 마세요.**
  (페이지뷰·버튼 클릭 수준까지만 수집)
- GA4·Clarity를 설치했다면 랜딩 페이지 하단에 간단한
  **개인정보처리방침** 페이지 링크를 추가하는 것을 권합니다.
  (수집 항목: 접속 통계 / 목적: 서비스 개선 / 보관: Supabase, 본인만 열람 가능)
- 쿠키 없는 Vercel Analytics만 쓰면 동의 배너 없이도 부담이 없습니다 — 그래서 1번을 추천합니다.
