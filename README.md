# 오창준 (Changjun Oh)

**신입 백엔드 · 프론트엔드 개발자** · 동국대학교 컴퓨터공학전공 (2027.08 졸업 예정)

> 🐙 [GitHub](https://github.com/OCJune) · 📫 [cjbormk11@gmail.com](mailto:cjbormk11@gmail.com)

---

## 👋 Introduction

- **Spring Boot 백엔드**: 소셜 선물 펀딩 서비스 [투겟](https://github.com/UMC-toget/BE)의 백엔드 4인 중 한 명으로 PR 36개를 머지했고, v1.0.0 배포와 Prometheus · Loki · Tempo 관측 환경 구축([#164](https://github.com/UMC-toget/BE/pull/164))을 맡았습니다.
- **React 프론트엔드**: 12인 팀 [UMC Product Web](https://github.com/UMC-PRODUCT/umc-product-web-v2)에서 전체 PR 398개 중 72개를 머지했고, 리크루팅 관리자 기능을 운영 배포([#812](https://github.com/UMC-PRODUCT/umc-product-web-v2/pull/812))까지 진행했습니다.
- **혼자 끝까지 만든 경험**: [모바일 청첩장](https://github.com/OCJune/heather-owen-invitation)을 Figma 디자인 구현부터 노션 DB 연동, Vercel 배포까지 혼자 만들었습니다.
- **작업 기록 방식**: 이슈 → 브랜치 → PR 순서로 작업하고, PR에 원인 · 해결 · 확인한 범위와 확인하지 못한 범위를 남깁니다. ([예시 PR](https://github.com/OCJune/heather-owen-invitation/pull/8))

| 항목 | 내용 |
| --- | --- |
| 경력 | 신입 · 2027년 8월 졸업 예정 |
| 프로젝트 | 팀 프로젝트 3개 (UMC 9 · 10기) + 1인 프로젝트 1개 |
| 주 사용 기술 | Java · Spring Boot / TypeScript · React · Next.js |

---

## 🛠 Projects

### 🎁 [[ 투겟 (ToGet) ] 소셜 선물 펀딩 플랫폼 백엔드](https://github.com/UMC-toget/BE)

**일정** : 2026.06 ~ 2026.08   
**기술 스택** : Java 21, Spring Boot 4.1, Spring Security, Spring Data JPA, MySQL, AWS S3 (SDK v2), Docker, GitHub Actions, Nginx, Prometheus, Grafana, Loki, Tempo   
**참여 인원** : 8인 (백엔드 4인) · 내 PR 36개 / 전체 87개   
**서비스** : 받는 사람이 원하는 선물을 공유하면 친구들이 링크로 참여해 금액과 마음을 함께 모으는 선물 펀딩 서비스   

- **[관측성]** 로그 · 메트릭 · 트레이스가 따로 있어 장애 원인을 한 번에 따라갈 수 없던 문제를 Prometheus + Loki + Tempo 연동과 Logback MDC `traceId` 주입으로 해결, Grafana에서 로그와 트레이스를 오가며 보는 3-Pillar 관측 환경 구축 ([#159](https://github.com/UMC-toget/BE/pull/159), [#164](https://github.com/UMC-toget/BE/pull/164))
- **[계좌 은행 추론]** 11~14자리 계좌번호 입력 시 **7~9개 은행이 한꺼번에 추천되던 문제**를 22개 은행 규칙을 선언적 테이블로 바꾸고 신뢰도(HIGH/LOW) 필터링을 넣어 **단일 은행 추론**으로 개선, KFTC 계좌 템플릿 · 과목코드 검증을 Java로 이식하고 정밀도 테스트 추가 ([#115](https://github.com/UMC-toget/BE/pull/115), [#122](https://github.com/UMC-toget/BE/pull/122), [#136](https://github.com/UMC-toget/BE/pull/136))
- **[부하 테스트 데이터]** 부하 테스트에 쓸 대량 데이터가 없던 문제를 `JdbcTemplate` Batch Insert Runner로 해결, 19개 테이블에 FK 무결성을 지키며 **최대 100만 건을 중복 없이** 주입 ([#138](https://github.com/UMC-toget/BE/pull/138), [#142](https://github.com/UMC-toget/BE/pull/142))
- **[목록 조회]** 내 선물 목록에 후기 작성 여부를 붙일 때 펀딩마다 조회하면 생기는 N+1 문제를 IN 절 배치 조회 1회로 해결 ([#114](https://github.com/UMC-toget/BE/pull/114))
- **[에러 응답]** 전역 예외 처리기가 내부 예외 메시지를 그대로 내보내고 모든 무결성 오류를 409로 돌려주던 문제를, 메시지 차단과 유니크 제약 위반만 409로 분리하는 방식으로 수정하고 테스트 추가 ([#26](https://github.com/UMC-toget/BE/pull/26), [#98](https://github.com/UMC-toget/BE/pull/98))
- **[인증]** 회원가입 도중(토큰 없음) 프로필 사진 업로드용 Presigned URL 발급이 401로 막히던 문제를 `permitAll` 등록과 JWT 필터의 예외 경로 처리로 해결 ([#100](https://github.com/UMC-toget/BE/pull/100))
- S3 Presigned URL 직접 업로드(MIME · 확장자 검증), 위시리스트 · 상품 CRUD(Slice 페이징, 관리자 전용 API), 상품 카테고리 N:M 개편, 선물 준비 임시 저장 Upsert API(소유권 검증) 구현
- 프로젝트 초기 세팅(공통 응답 · 전역 예외 · 개발 컨벤션 문서), Docker + GitHub Actions 기반 main/develop 자동 배포, Nginx 프록시 헤더 설정, v1.0.0 정식 배포

---

### 🕸️ [[ UMC Product Web ] 대학 연합 IT 동아리 리크루팅 · 팀 매칭 플랫폼](https://github.com/UMC-PRODUCT/umc-product-web-v2)

**일정** : 2026.04 ~ 2026.08   
**기술 스택** : React 19, TypeScript, Vite, TanStack Query, TanStack Router, Zustand, React Hook Form, Zod, Tailwind CSS, dnd-kit, AWS Amplify   
**참여 인원** : 12인 (프론트엔드 4인) · 내 PR 72개 / 전체 398개   
**서비스** : 모집 공고 등록부터 지원 · 평가 · 팀 매칭 · 활동 관리까지 동아리 리크루팅 과정을 잇는 웹 플랫폼   

- **[팀 매칭]** PM이 1 · 2차 매칭 기간에도 지원서 합격/불합격을 바꿀 수 없던 버그의 원인이 현재 차수를 누적 통계의 최댓값으로 계산해 **항상 3차로 판단**하는 로직임을 찾고, 소속 지부의 매칭 차수 API로 실제 진행 차수를 계산하도록 수정 ([#488](https://github.com/UMC-PRODUCT/umc-product-web-v2/pull/488))
- **[API 호출]** 모든 쿼리가 `staleTime: 0` + 마운트마다 재요청하던 설정을 기본 30초, 통계 · N+1 병렬 쿼리 5분, 지부 · 학교 목록은 무기한으로 나눠 중복 호출을 막고, `keepPreviousData`로 필터 변경 시 화면 깜빡임 제거 ([#523](https://github.com/UMC-PRODUCT/umc-product-web-v2/pull/523))
- **[지부 데이터]** 코드에 하드코딩된 지부 목록 때문에 지부가 생길 때마다 프론트 수정이 필요하던 구조를 `GET /v1/chapters/with-schools` 기반 동적 조회로 바꿔, **새 지부가 클라이언트 수정 없이 반영**되도록 개선 ([#746](https://github.com/UMC-PRODUCT/umc-product-web-v2/pull/746))
- **[권한]** 평가 담당자 배정 화면이 첫 번째 학교로 고정돼 타 학교 운영진이 보이던 문제, 학교 회장 계정의 TO 저장 시 권한 없는 학교 요청까지 함께 보내 403이 나던 문제를 접속자 소속 기준으로 수정 ([#751](https://github.com/UMC-PRODUCT/umc-product-web-v2/pull/751), [#720](https://github.com/UMC-PRODUCT/umc-product-web-v2/pull/720))
- 관리자 페이지(학교 · 지부 · 커리큘럼) 구현: dnd-kit 드래그 앤 드롭 배치, 주차 순서 변경 시 서버 즉시 동기화, 삭제 후 되돌리기(Undo) ([#631](https://github.com/UMC-PRODUCT/umc-product-web-v2/pull/631), [#654](https://github.com/UMC-PRODUCT/umc-product-web-v2/pull/654))
- 모집 인원(TO) 설정 구현: PM : Design : PE = 1 : 1 : 5 비율 자동 배정, 수동 수정과 지부 정원 초과 검증 ([#638](https://github.com/UMC-PRODUCT/umc-product-web-v2/pull/638), [#677](https://github.com/UMC-PRODUCT/umc-product-web-v2/pull/677))
- 이메일 기반 회원가입 API 연동, 단계별로 흩어진 OAuth 회원가입을 `FormProvider` + Zod 스키마 하나로 통합, 공지사항 CRUD · 권한별 화면 분기 · 마크다운 렌더링 구현 ([#186](https://github.com/UMC-PRODUCT/umc-product-web-v2/pull/186), [#209](https://github.com/UMC-PRODUCT/umc-product-web-v2/pull/209), [#88](https://github.com/UMC-PRODUCT/umc-product-web-v2/pull/88))
- 프로젝트 필터 상태 URL 동기화, 7개 컴포넌트에 흩어진 외부 클릭 감지 로직을 `useClickOutside` 훅 하나로 통합

---

### 💌 [[ Heather & Owen ] 노션으로 관리하는 한/영 모바일 청첩장](https://github.com/OCJune/heather-owen-invitation)

**일정** : 2026.10 ~ 2026.11   
**기술 스택** : Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, TanStack Query, Notion API, Cloudinary, Vercel, Figma   
**참여 인원** : 1인 (개발 · 배포) · 이슈 8개, PR 8개   
**서비스** : 사진첩 · 오시는 길 · 참석 의사 · 방명록 · 계좌 안내 · 배경음악을 담은 한국어/영어 모바일 청첩장. 신랑 · 신부가 노션에서 사진과 계좌, 방명록을 바로 관리   

- **[사진 호스팅]** 노션 파일 주소가 1시간 뒤 만료돼 청첩장 사진이 깨지는 문제를, 사진을 읽을 때 Cloudinary로 복사하고 그 주소를 노션에 기록해 해결, 바뀌지 않은 사진은 다시 올리지 않도록 처리 ([#8](https://github.com/OCJune/heather-owen-invitation/pull/8))
- **[캐시]** 방문마다 노션 API를 부르지 않도록 `unstable_cache` + 태그로 캐시하고, 방명록 작성 · 삭제와 노션 웹훅(서명 검증) 수신 시 `revalidateTag`로 갱신
- **[글꼴 로딩]** `next/font`로 Noto Sans/Serif KR을 불러오면 조각 파일 수백 개를 내려받다 시간 초과로 개발 서버 페이지가 깨지던 문제를 `@fontsource` 패키지로 바꿔 해결 ([#3](https://github.com/OCJune/heather-owen-invitation/pull/3))
- **[브라우저 제약]** 소리 있는 자동 재생이 막히는 환경에서 첫 터치 때 재생하고 탭 전환 시 멈추도록 처리, 공유 창이 없는 환경에서는 링크 복사와 토스트로 안내, 티맵 미설치 시 스토어로 이동 ([#16](https://github.com/OCJune/heather-owen-invitation/pull/16), [#13](https://github.com/OCJune/heather-owen-invitation/pull/13), [#14](https://github.com/OCJune/heather-owen-invitation/pull/14))
- Figma 디자인 토큰(색 43개, 텍스트 스타일 34개)을 코드로 선언하고 Tailwind 기본 팔레트를 꺼서 토큰에 없는 색을 쓸 수 없게 함, 공용 UI 컴포넌트 구현
- KO/EN 다국어 경로(한국어 문구 사전 기준 타입 검사로 영어 문구 누락을 빌드에서 차단), 무한 스크롤 사진첩, 방명록 비밀번호 해시 저장
- 노션 연동 전에는 예시 데이터를 각 기능의 `api/` 파일에만 두어, 연동할 때 화면 코드를 고치지 않고 이 파일만 교체

---

### 🌳 [[ 살아보니 ] 자취생 루틴 기록 & 커뮤니티 웹 서비스](https://github.com/umc-9th-scorpio-project-lived/project-FE)

**일정** : 2025.12 ~ 2026.02   
**기술 스택** : React, TypeScript, Tailwind CSS, TanStack Query, Framer Motion, Axios, Vite, Vercel   
**참여 인원** : 8인 (프론트엔드 4인) · 내 PR 6개 / 전체 81개   
**서비스** : 일상을 루틴으로 기록하면 '루틴나무'에 열매가 맺히고, 통계와 친구 공유로 습관 형성을 돕는 모바일 웹 서비스   

- **[서버 상태]** 통계 · 트래커 화면이 API 응답 상태를 직접 들고 있던 구조를 TanStack Query로 옮겨 서버 상태를 분리하고, 루틴나무 모아보기에 `useInfiniteQuery` 무한 스크롤 적용 ([#23](https://github.com/umc-9th-scorpio-project-lived/project-FE/pull/23))
- **[통계]** 주간 · 월간 달성률 화면의 주차 계산과 달력 생성 로직을 직접 구현하고, 완료할 루틴이 0개일 때 진행률 계산이 깨지던 오류 수정
- **[친구]** 친구 초대 링크 생성 · 복사 · 수락 흐름과 카카오톡 초대 메시지 전송 구현, 로그인하지 않은 상태로 초대 링크에 들어오면 로그인 화면으로 보내도록 처리 ([#34](https://github.com/umc-9th-scorpio-project-lived/project-FE/pull/34))
- 친구 목록 바텀 시트에 반쯤 열린 상태를 추가하고 시트 어디를 잡아도 끌 수 있게 개선
- 루틴나무 · 마이페이지 퍼블리싱, Framer Motion 인터랙션, 공용 모달 4종(로그아웃 · 공개 범위 · 차단 해제 · 회원 탈퇴) 구현
- 모바일 브라우저 상하단 시스템 바 색을 페이지와 맞추고, 통계 화면 로딩 UI 추가

---

## 🎓 Education

**동국대학교 서울캠퍼스** (Dongguk University, Seoul, South Korea)

- **전공**: 컴퓨터공학전공
- **기간**: 2021.03 ~ 2027.08 (학사 졸업 예정)

---

## 📚 Activities

- **UMC (University MakeUs Challenge) 9th**: Web Challenger | _2025.09 ~ 2026.02_
- **UMC (University MakeUs Challenge) 10th**: Spring Boot Challenger | _2026.03 ~ 2026.08_
- **UMC (University MakeUs Challenge) 10th**: Product Team Web Part | _2026.03 ~ 2026.08_

---

## 💻 Skills

<h4> Languages </h4>
<div align="left">
  <img src="https://img.shields.io/badge/Java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />&nbsp
  <img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" />&nbsp
</div>

<h4> Backend </h4>
<div align="left">
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" />&nbsp
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />&nbsp
</div>

<h4> Frontend </h4>
<div align="left">
  <img src="https://img.shields.io/badge/React-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB" />&nbsp
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/React%20Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Zustand-2D3748?style=for-the-badge&logo=react&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />&nbsp
</div>

<h4> Database </h4>
<div align="left">
  <img src="https://img.shields.io/badge/MySQL-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white" />&nbsp
</div>

<h4> Infra & Observability </h4>
<div align="left">
  <img src="https://img.shields.io/badge/Docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/AWS%20Amplify-FF9900?style=for-the-badge&logo=awsamplify&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Amazon%20S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/NGINX-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white" />&nbsp
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />&nbsp
</div>

<h2 align="left">GitHub Stats</h2>
<div align="left">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=OCJune&theme=dracula" />
</div>

<h2 align="left">Contact</h2>
<div align="left">
  <a href="mailto:cjbormk11@gmail.com">
    <img src="https://img.shields.io/badge/cjbormk11@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>&nbsp
  </a>
</div>
