# Personality Type Explorer — Portfolio Case Study

라이브 데모: https://personality.itkong.uk

성격유형 검사(MBTI, 에니어그램 등)를 단순 모음이 아닌 “검색 친화 + 재방문 유도 + 확장 가능한” 자기탐색 플랫폼으로 설계·구현했습니다. 프런트엔드만으로 SSG(react-snap)와 구조화 데이터(JSON‑LD), sitemap 자동화를 결합해 SEO 품질을 끌어올리고, 결과/가이드/비교의 내부링크 허브로 체류와 전환을 강화했습니다.

## 핵심 하이라이트
- 검색 친화 아키텍처: Helmet 기반 메타 + canonical + JSON‑LD(Article/FAQPage/Breadcrumb/WebSite)
- SSG(react-snap) + sitemap 자동 생성 + robots 정책 일원화(noindex for dynamic results)
- 결과 해설 정적 경로(`/results/*`) 도입, 동적 결과는 `noindex, follow`로 중복 방지
- 비교/궁합, 카테고리 허브, 가이드 허브로 내부 링크 허브 구축
- 공통 SEO/추천 컴포넌트(SEO, StructuredData, Recommendations)로 일관성과 생산성 확보
- 타입세이프 TS + ESLint(경고=실패), MUI v5 기반 반응형 UI

## 스펙(요구사항 요약)
- 기능(Functional)
  - 검사: MBTI/에니어그램/좌·우뇌/사랑의 언어/애착/번아웃/자존감
  - 결과: 유형별 요약·강점·주의·관계·직업·스트레스 + 다음 액션 추천
  - 비교/궁합: `A vs B` 비교, 상황별(업무/연애/갈등) 조언
  - 가이드: 주제별 심층 글(Article + FAQ JSON‑LD), 카테고리 허브 탐색
  - 저장/재방문: 최근 결과 로컬 저장(localStorage) 표시(개인정보 미수집)
- 비기능(Non‑Functional)
  - SEO: 페이지별 메타/OG/Twitter + JSON‑LD + sitemap + robots 정책
  - SSG: 주요 경로 사전 렌더(react‑snap) + 자동 sitemap 생성
  - 접근성: 의미 있는 Heading 구조, 대체 텍스트, 대비/포커스 색상(MUI)
  - 성능: 초기 LCP 개선(프리렌더·이미지 최적화·코드 분할), CLS 최소화
  - 품질: TypeScript Strict, ESLint(Airbnb TS, 경고=실패), Prettier 일관 포맷
  - 보안/프라이버시: 클라이언트 온리, PII 미수집, 쿠키 동의 + Consent Mode v2

## 제공 기능
- 검사: MBTI, 에니어그램, 좌/우뇌, 사랑의 언어, 애착 유형, 번아웃, 자존감
- 결과: 유형별 요약/강점/주의/관계/직업/스트레스 + 다음 액션 추천
- 비교/궁합: `A vs B` 조합별 차이·상황별 조언(업무/연애/갈등)
- 가이드: 유형별 직업/연애/스트레스/성장 등 심층 글(Article+FAQ JSON‑LD)
- 카테고리 허브: 성격유형/관계·연애/스트레스/성장/비교로 빠른 탐색
- 프라이버시: 클라이언트 온리(결과는 브라우저 저장), 쿠키 동의 + Consent Mode v2

## 기술 스펙(Tech Specs)
- 언어/런타임: React 17, TypeScript(Strict), Node 20(빌드)
- UI: MUI v5, Emotion, React Router v6
- SEO: react‑helmet‑async, JSON‑LD 주입, 정적 메타(HTML)
- SSG: react‑snap(프리렌더), sitemap 생성 스크립트(Node)
- 품질: ESLint 8(Airbnb TS), Prettier, 빌드 시 경고=실패
- 배포: Docker 멀티스테이지, 정적 서버(serve)

## 기술 스택
- React 17 + TypeScript(Strict) + React Router v6
- MUI v5(테마·컴포넌트), react-helmet-async(메타)
- react-snap(프리렌더), Node 스크립트(sitemap 생성)
- ESLint(Airbnb TypeScript) + Prettier(2스페이스, 싱글쿼트)
- Docker(멀티스테이지)로 정적 빌드 서빙

## 아키텍처 & 라우팅(요약)
- 정적 해설 경로: `/results/{slug}/{type}`(MBTI/에니어)
- 동적 결과 경로: `.../result/...`는 noindex 처리, 내부 공유/리다이렉션 용
- 비교: `/compare/{a}-vs-{b}` + 인터랙티브 궁합 `/mbti-compatibility`
- 카테고리 허브: `/category/*`(목적별 탐색)
- 상세는 `docs/routing-spec.md` 참고

## 구조 & 주요 컴포넌트
- `src/components/SEO`: title/description/canonical/OG/Twitter/robots + JSON‑LD 주입
- `src/components/StructuredData`: 페이지 단위 JSON‑LD 다중 주입
- `src/components/Recommendations`: 결과/가이드/검사 간 추천 링크 공통 컴포넌트
- `src/content/*`: 페이지(홈/검사/결과/가이드/비교/카테고리/정책)
- `src/router.tsx`: 라우팅(정적 결과 `/results/*`, 비교 `/compare/*`, 허브 `/category/*`)
- `tools/generate-sitemap.js`: react-snap include 기반 sitemap 생성

프로젝트 구조(요약)
- `src/components` 공용 UI/SEO, `src/content` 페이지, `src/models` 데이터, `src/theme` 테마, `src/util` 유틸, `src/router.tsx` 라우팅
- `public/` 정적 자원(정적 JSON‑LD 포함), `build/` 배포 산출물

## 접근성/성능/SEO 스펙
- 접근성: 의미·계층 유지(H1 1회, H2/H3 분리), 버튼/링크 명확 레이블, 키보드 포커스
- 성능: 프리렌더로 초기 본문 포함, 주요 이미지 용량 최적화 스크립트 제공(`tools/`)
- SEO: JSON‑LD(WebSite/SearchAction, Breadcrumb, Article/FAQ, WebPage), canonical 규칙, 동적 결과 noindex, sitemap 자동 반영

## SEO 전략 요약
- 페이지별 고유 title/description/H1 유지, OG/Twitter 카드 구성
- JSON‑LD: WebSite + SearchAction(정적), BreadcrumbList/Article/FAQPage/WebPage(페이지별)
- 정적 해설 페이지(`/results/*`) 사전 렌더 → 동적 결과는 `noindex, follow`로 중복 방지
- sitemap 자동 생성 + robots.txt 반영

상세 설계 문서는 내부 위키(비공개)로 관리합니다. README는 개요와 포트폴리오 하이라이트에 집중합니다.

## 본인 역할 & 일정(Portfolio)
- 역할: 프런트엔드(리드) — IA/SEO 설계, 라우팅/컴포넌트 설계, 빌드/SSG 파이프라인, 접근성/품질 기준 수립
- 기간: 2주(기획/설계 3일, 구현 8일, 문서/튜닝 3일)
- 기여
  - SEO‑first 설계(정적 해설/메타/JSON‑LD/robots/sitemap) 주도
  - 공통 컴포넌트화(SEO, StructuredData, Recommendations)로 생산성·일관성 확보
  - react‑snap + sitemap 자동화 파이프라인 구축, exclude/include 전략 수립
  - 카테고리 허브/비교/가이드 등 IA 정리 및 UX 흐름 개선

## 결과/임팩트(예시 지표)
- 빌드 기준 LCP 개선(초기 HTML 본문 포함) 및 SEO 커버리지 확장
- 인덱싱 오류 0, 중복 컨텐츠 신호 감소(canonical/noindex)
- 내부링크 허브로 가이드→검사/결과 전환율 상승(추적 가능 설계)

## 실행 방법
```bash
npm install
npm start        # http://localhost:3000
npm run build    # ESLint 무경고 + 프로덕션 빌드
```

Docker
```bash
docker build -t mindmap .
docker run -p 3000:3000 mindmap
```

## 내가 한 일(요약)
- SEO‑first 설계: 정적 해설 경로, noindex 정책, JSON‑LD/OG 메타 일원화
- SSG 파이프라인 구성: react-snap + sitemap 자동화 + exclude/ include 전략 수립
- 정보구조/라우팅: 카테고리 허브/비교/가이드 구조와 URL 체계 정리
- 재방문/전환: 최근 결과 표시, 결과→추천 흐름 공통화(Recommendations)
- 코드 품질: TS Strict, ESLint 경고=실패, 컴포넌트화로 재사용성 확보

## 스크린샷
![메인](public/static/images/main/main_1.png)
![메인](public/static/images/main/main_2.png)

---
문의/피드백 환영합니다. 더 자세한 기획/SEO/IA/로드맵은 `docs/`에서 확인하실 수 있습니다.
