# 방문자 분석(트래킹) 설치 가이드 — 스텝 바이 스텝

이 앱은 "입력 정보가 브라우저 밖으로 나가지 않는다"가 핵심 약속입니다.
그래서 **방문 수·유입 경로만 집계하고, 폼에 입력한 내용은 절대 수집하지 않는 방식**으로 설치합니다.
아래 도구 중 하나만 설치해도 충분합니다.

## 어떤 도구를 쓸까? (추천 순)

| 도구 | 비용 | 특징 | 추천 상황 |
|---|---|---|---|
| **Google Analytics 4 (GA4)** | 무료 | 표준. 유입 경로·검색어·지역 분석 | 대부분의 경우 이것 하나면 충분 |
| Microsoft Clarity | 무료 | 히트맵·세션 녹화 (마스킹 필수!) | 사용자가 어디서 헤매는지 보고 싶을 때 |
| Plausible / Umami | 유료/자가호스팅 | 쿠키 없는 경량 분석, 동의 배너 불필요 | 프라이버시를 최우선하고 싶을 때 |

---

## A. Google Analytics 4 설치 (10분)

**1단계.** [analytics.google.com](https://analytics.google.com) 접속 → 구글 계정으로 로그인 → "측정 시작"

**2단계.** 계정 이름(예: `preemie-navigator`) 입력 → 속성 이름 입력 → 시간대 "대한민국", 통화 "원" 선택

**3단계.** 플랫폼에서 **"웹"** 선택 → 배포된 주소 입력
(GitHub Pages라면 `https://sunq0806-tech.github.io`, 스트림 이름은 아무거나)

**4단계.** 생성된 **측정 ID**(`G-XXXXXXXXXX` 형태)를 복사

**5단계.** `index.html`을 열어 `▼ 분석(트래킹) 도구 설치 위치 ▼` 주석을 찾고, 바로 아래에 붙여넣기:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX', { anonymize_ip: true });
</script>
```
`G-XXXXXXXXXX` 두 곳을 내 측정 ID로 교체하세요.

**6단계 (중요).** 같은 파일 상단의 CSP(Content-Security-Policy) meta 태그를 수정합니다.
CSP는 외부 전송을 차단하는 보안 장치라, GA 도메인을 허용해줘야 동작합니다:

```html
<meta http-equiv="Content-Security-Policy" content="default-src 'none';
  style-src 'unsafe-inline';
  script-src 'unsafe-inline' https://www.googletagmanager.com;
  connect-src https://*.google-analytics.com https://*.analytics.google.com;
  img-src 'self' data: https://*.google-analytics.com;
  base-uri 'none'; form-action 'none'">
```

**7단계.** 커밋·푸시 → 배포 완료 후 사이트 접속 → GA4 "보고서 → 실시간"에서 내 방문이 잡히면 성공.

**8단계 (확인).** 폼에 아무 값이나 입력하고 GA4 실시간 이벤트를 지켜보세요.
`page_view` 외에 입력값이 전송되는 이벤트가 **없어야 정상**입니다. (이 앱은 입력값을 어디에도 보내지 않습니다.)

---

## B. 검색엔진 등록 (SEO 마무리, 각 5분)

트래킹과 별개로, 검색 노출을 위해 아래 두 곳에 등록하세요.

**구글 서치 콘솔** — [search.google.com/search-console](https://search.google.com/search-console)
1. "URL 접두어"에 배포 주소 입력
2. 소유권 확인: "HTML 태그" 방식 선택 → 받은 `<meta name="google-site-verification" ...>` 태그를 `index.html`의 `<head>`에 붙여넣고 배포 → "확인" 클릭
3. 좌측 "Sitemaps" 메뉴에 `sitemap.xml` 제출

**네이버 서치어드바이저** — [searchadvisor.naver.com](https://searchadvisor.naver.com)
1. "웹마스터 도구" → 사이트 등록 (배포 주소 입력)
2. 소유권 확인: "HTML 태그" 방식 → `<meta name="naver-site-verification" ...>` 태그를 head에 붙여넣고 배포 → 확인
3. "요청 → 사이트맵 제출"에 `sitemap.xml` 제출

카카오톡 공유 미리보기가 이상하면: [카카오 공유 디버거](https://developers.kakao.com/tool/debugger/sharing)에 주소를 넣고 "초기화"를 눌러 OG 캐시를 갱신하세요.

---

## C. Microsoft Clarity (선택)

1. [clarity.microsoft.com](https://clarity.microsoft.com) → 프로젝트 생성 → 스니펫 복사 → 같은 설치 위치에 붙여넣기
2. CSP `script-src`/`connect-src`에 `https://*.clarity.ms` 추가
3. **필수**: Clarity 설정 → "Masking"을 **Strict**로 — 세션 녹화에 폼 입력값(체중·소득 등)이 남지 않도록 전부 마스킹해야 이 앱의 프라이버시 약속이 지켜집니다.

---

## 주의사항

- 트래킹을 설치하면 첫 화면의 "입력 내용은 이 브라우저 밖으로 전송되지 않습니다" 문구 옆에
  "방문 통계는 익명으로 집계됩니다" 정도를 덧붙이는 것이 정직한 고지입니다.
- 다른 도메인(Vercel 등)으로 배포하면 `index.html`의 canonical·og:url·og:image 3곳과
  `robots.txt`·`sitemap.xml`의 주소도 함께 교체하세요.
