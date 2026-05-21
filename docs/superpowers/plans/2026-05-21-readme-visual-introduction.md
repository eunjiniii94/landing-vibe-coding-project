# README Visual Introduction Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a visual-first project README that introduces the workshop landing service with minimal prose.

**Architecture:** Create one root `README.md` that acts as a project entry point. Use Mermaid diagrams and compact tables instead of separate generated assets, and link to existing `docs/` files for deep details.

**Tech Stack:** Markdown, Mermaid, Next.js 15, React 19, Supabase.

---

### Task 1: Root README

**Files:**
- Create: `README.md`
- Reference: `package.json`
- Reference: `src/components/LandingPage.jsx`
- Reference: `src/components/AdminPage.jsx`
- Reference: `docs/product/mvp-scope.md`
- Reference: `docs/engineering/architecture.md`

- [ ] **Step 1: Confirm README does not exist**

Run: `Test-Path README.md`

Expected: `False`

- [ ] **Step 2: Create a visual-first README**

Create `README.md` with visual sections:

```markdown
# Landing Vibe Coding Project

> 소규모 오프라인 워크숍 문의/예약 랜딩 서비스

## 한눈에 보기

```mermaid
flowchart LR
  A["방문자"] --> B["랜딩 페이지"]
  B --> C["문의 폼"]
  C --> D["/api/inquiries"]
  D --> E["Supabase"]
  E --> F["관리자 문의 목록"]
```
```

- [ ] **Step 3: Add command and verification tables**

Include script commands from `package.json`:

```markdown
| 목적 | 명령 |
| --- | --- |
| 개발 서버 | `npm run dev` |
| 프로덕션 빌드 | `npm run build` |
| 테스트 | `npm test` |
| 실행 | `npm start` |
```

- [ ] **Step 4: Add continuation checklist**

Include a compact checklist:

```markdown
## 다음 작업 체크리스트

- [ ] `.env` 값이 로컬/배포 환경에 모두 설정되어 있는지 확인
- [ ] Supabase RLS 정책이 공개 INSERT만 허용하는지 확인
- [ ] `npm test` 통과 확인
- [ ] `npm run build` 통과 확인
- [ ] 배포 URL에서 랜딩/관리자 흐름 확인
```

- [ ] **Step 5: Verify Markdown source**

Run: `Get-Content -Raw -Encoding UTF8 README.md`

Expected: README contains Mermaid diagrams, command table, environment variable summary, and checklist.

- [ ] **Step 6: Verify project tests**

Run: `npm.cmd test`

Expected: all Node test files pass.

## Self-Review

- Spec coverage: The plan creates only `README.md` and references existing docs for detailed scope.
- Placeholder scan: No placeholder text is required in the README.
- Type consistency: No runtime types are changed.
