# Landing Vibe Coding Project

> 소규모 오프라인 워크숍 문의/예약 랜딩 서비스

![Next.js](https://img.shields.io/badge/Next.js-15-black)
![React](https://img.shields.io/badge/React-19-61DAFB)
![Supabase](https://img.shields.io/badge/Supabase-DB-3FCF8E)
![Node Test](https://img.shields.io/badge/test-node%20--test-2E7D32)

## 한눈에 보기

```mermaid
flowchart LR
  Visitor["방문자"] --> Landing["랜딩 페이지"]
  Landing --> Form["문의 폼"]
  Form --> InquiryApi["/api/inquiries"]
  InquiryApi --> DB[("Supabase<br/>workshop_inquiries")]
  DB --> AdminApi["/api/admin/inquiries"]
  AdminApi --> Admin["관리자 문의 목록"]
```

## 화면 구성

```mermaid
mindmap
  root((워크숍 랜딩))
    공개 페이지
      소개
      일정
      장소
      문의 제출
      개인정보 안내
    관리자
      접근 값 확인
      문의 목록
      운영 체크리스트
    API
      문의 저장
      관리자 로그인
      문의 조회
```

## 시스템 구조

```mermaid
flowchart TB
  subgraph App["Next.js App Router"]
    Home["/"]
    AdminRoute["/admin"]
    Api["/api"]
  end

  subgraph UI["React Components"]
    LandingPage["LandingPage.jsx"]
    AdminPage["AdminPage.jsx"]
  end

  subgraph Server["Server Routes"]
    Submit["POST /api/inquiries"]
    Login["POST /api/admin/login"]
    List["GET /api/admin/inquiries"]
  end

  subgraph Data["Data Layer"]
    Validation["validation.js"]
    SupabaseClient["supabase.js"]
    Supabase[("Supabase")]
  end

  Home --> LandingPage
  AdminRoute --> AdminPage
  Api --> Submit
  Api --> Login
  Api --> List
  Submit --> Validation
  Submit --> SupabaseClient
  List --> SupabaseClient
  SupabaseClient --> Supabase
```

## 폴더 지도

```text
landing-vibe-coding-project/
├─ src/
│  ├─ app/
│  │  ├─ page.js
│  │  ├─ admin/page.js
│  │  └─ api/
│  ├─ components/
│  │  ├─ LandingPage.jsx
│  │  └─ AdminPage.jsx
│  └─ lib/
│     ├─ inquiry-submission.js
│     ├─ validation.js
│     ├─ supabase.js
│     └─ workshop-data.js
├─ supabase/
│  └─ schema.sql
└─ docs/
```

## 기능 범위

| 영역 | 있음 | 없음 |
| --- | --- | --- |
| 랜딩 | 소개, 일정, 장소, 문의 폼 | 결제, 회원가입 |
| 문의 | 서버 검증, Supabase 저장 | 자동 예약 확정 |
| 관리자 | 접근 값 보호, 최신 문의 50건 | 다중 권한, 통계 대시보드 |
| 운영 | 정적 체크리스트 | 체크 상태 저장 |

## 데이터 흐름

```mermaid
sequenceDiagram
  participant U as 방문자
  participant P as 랜딩 페이지
  participant A as API
  participant S as Supabase
  participant M as 관리자

  U->>P: 문의 정보 입력
  P->>A: POST /api/inquiries
  A->>A: 필수값/동의 검증
  A->>S: 문의 저장
  A-->>P: 접수 결과
  M->>A: GET /api/admin/inquiries
  A->>S: 최신 문의 조회
  A-->>M: 문의 목록
```

## 명령

| 목적 | 명령 |
| --- | --- |
| 개발 서버 | `npm run dev` |
| 프로덕션 빌드 | `npm run build` |
| 테스트 | `npm test` |
| 실행 | `npm start` |

## 환경변수

| 구분 | 이름 | 위치 |
| --- | --- | --- |
| 공개 Supabase URL | `NEXT_PUBLIC_SUPABASE_URL` | `.env` |
| 공개 Supabase 키 | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | `.env` |
| 서버 Supabase 키 | `SUPABASE_SERVICE_ROLE_KEY` | `.env` |
| 관리자 접근 값 | `ADMIN_ACCESS_KEY` | `.env` |

## 문서 입구

| 문서 | 역할 |
| --- | --- |
| [MVP 범위](docs/product/mvp-scope.md) | 제품 범위와 제외 항목 |
| [사용자 흐름](docs/product/user-flow.md) | 방문자/관리자 흐름 |
| [아키텍처](docs/engineering/architecture.md) | 구현 구조와 보안 경계 |
| [품질 기준](docs/engineering/quality-gates.md) | 테스트와 배포 전 확인 |
| [운영 가이드](docs/operations/operating-guide.md) | 운영자 확인 절차 |

## 다음 작업 체크리스트

- [ ] `.env` 값이 로컬/배포 환경에 모두 설정되어 있는지 확인
- [ ] Supabase RLS 정책이 공개 INSERT만 허용하는지 확인
- [ ] `npm test` 통과 확인
- [ ] `npm run build` 통과 확인
- [ ] 배포 URL에서 랜딩/관리자 흐름 확인
