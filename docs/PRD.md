# 📄 PRD: InvoiceHub

> **Product Requirements Document**
> 프로젝트: `invoice-web` | 작성일: 2026-02-16

---

## 1. 프로젝트 개요

### 1.1 프로젝트명

**InvoiceHub**

### 1.2 목적

Notion을 CMS(Content Management System)로 활용하여 프리랜서 및 소규모 사업자가 청구서(인보이스)를 손쉽게 관리할 수 있는 웹 애플리케이션입니다.

별도 백엔드 없이 Notion Database를 데이터 소스로 사용하여 빠르게 구축하고, 청구서의 발행·추적·상태 관리를 한 곳에서 처리합니다.

### 1.3 핵심 가치

- **간편함**: Notion에 데이터를 입력하면 웹에서 바로 확인
- **투명성**: 청구서 상태(Draft / Sent / Paid / Overdue)를 한눈에 파악
- **생산성**: PDF 출력·다운로드로 거래처 발송까지 원스톱 처리

---

## 2. 대상 사용자

| 사용자 유형 | 설명 |
|-------------|------|
| 프리랜서 | 프로젝트별 청구서를 직접 작성·관리하는 개인 |
| 소규모 사업자 | 소수 거래처를 상대로 정기적으로 청구서를 발행하는 1~5인 사업체 |
| 팀 관리자 | Notion 워크스페이스를 공유하며 팀의 청구 현황을 모니터링하는 담당자 |

---

## 3. 핵심 기능 요구사항

### 3.1 기능 1: 청구서 목록 조회

- Notion Database에 저장된 청구서 데이터를 불러와 **카드 뷰** 또는 **테이블 뷰**로 표시
- 상태별 필터링(Draft / Sent / Paid / Overdue)
- 고객명, 청구서 번호로 검색
- 발행일 / 금액 / 상태 기준 정렬

### 3.2 기능 2: 청구서 상세 보기

- Notion 페이지 블록을 렌더링하여 청구서 원문 내용 표시
- 청구서 메타 정보(번호, 고객명, 금액, 발행일, 마감일, 상태) 요약 카드
- 인쇄 최적화 레이아웃 제공
- PDF 파일 다운로드

### 3.3 기능 3: 청구서 상태 관리

| 상태 | 설명 | 배지 색상 |
|------|------|-----------|
| `Draft` | 작성 중 / 미발송 | 회색 |
| `Sent` | 거래처에 발송 완료 | 파란색 |
| `Paid` | 입금 확인 완료 | 초록색 |
| `Overdue` | 마감일 초과 미납 | 빨간색 |

- 상태 변경은 Notion에서 직접 수행 (웹앱은 읽기 전용)
- 마감일 자동 감지: 마감일이 지난 `Sent` 상태 청구서는 `Overdue` 배지 자동 표시

---

## 4. Notion Database 스키마

### 4.1 청구서 DB 필드 정의

| 필드명 | Notion 타입 | 설명 | 필수 |
|--------|-------------|------|------|
| `청구서번호` | Title | 청구서 고유 식별 번호 (예: `INV-2026-001`) | ✅ |
| `고객명` | Text | 거래처 또는 고객사 이름 | ✅ |
| `금액` | Number | 청구 총액 (단위: 원 KRW) | ✅ |
| `발행일` | Date | 청구서 발행 날짜 | ✅ |
| `마감일` | Date | 납부 기한 날짜 | ✅ |
| `상태` | Select | Draft / Sent / Paid / Overdue | ✅ |
| `항목` | Text (또는 Relation) | 청구 항목 목록 (세부 내역 요약 또는 하위 DB 연결) | ✅ |
| `메모` | Text | 내부 메모 (거래처 미노출) | ❌ |
| `담당자` | Person | 청구서 담당 팀원 | ❌ |

---

## 5. 화면 정의

### 5.1 화면 1: 대시보드 (`/`)

**목적**: 전체 청구 현황을 한눈에 파악

**구성 요소**:
- **통계 카드 (4개)**
  - 이번 달 총 청구액
  - 미수금 합계 (Sent + Overdue)
  - 청구서 총 건수
  - 연체 건수 (Overdue)
- **최근 청구서 목록** (최대 5건, 발행일 내림차순)
- **상태별 도넛 차트** (선택 사항)

### 5.2 화면 2: 청구서 목록 (`/invoices`)

**목적**: 전체 청구서 탐색 및 필터링

**구성 요소**:
- 검색창 (청구서번호 / 고객명)
- 상태 필터 탭 (전체 / Draft / Sent / Paid / Overdue)
- 정렬 드롭다운 (발행일 / 금액 / 마감일)
- 뷰 전환 버튼 (카드 뷰 ↔ 테이블 뷰)
- 청구서 카드 / 행 목록 (페이지네이션 포함)

### 5.3 화면 3: 청구서 상세 (`/invoices/[id]`)

**목적**: 청구서 내용 확인 및 출력

**구성 요소**:
- 메타 정보 요약 카드 (번호, 고객명, 금액, 발행일, 마감일, 상태 배지)
- Notion 블록 렌더링 영역 (청구서 본문)
- **액션 버튼**
  - 인쇄 (`window.print()` + print CSS)
  - PDF 다운로드 (`react-pdf` 또는 Puppeteer)
- 목록으로 돌아가기 링크

---

## 6. 기술 아키텍처

### 6.1 데이터 흐름

```
Notion Database
      ↓ Notion API (Official SDK)
Next.js Server Components (ISR)
      ↓
React UI (shadcn/ui + TailwindCSS)
      ↓ 사용자 요청
브라우저 (인쇄 / PDF 다운로드)
```

### 6.2 환경 변수

```env
NOTION_API_KEY=secret_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
NOTION_DATABASE_ID=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 6.3 캐싱 전략

| 페이지 | 전략 | 재검증 주기 |
|--------|------|-------------|
| 대시보드 | ISR | 60초 |
| 청구서 목록 | ISR | 60초 |
| 청구서 상세 | ISR | 300초 |

---

## 7. MVP 범위

### 포함 (In Scope)

- [x] Notion API 연동 (Database 쿼리)
- [x] 청구서 목록 조회 (카드/테이블 뷰)
- [x] 청구서 상세 보기 (Notion 블록 렌더링)
- [x] 상태 배지 표시 (색상 코딩)
- [x] 기본 필터 (상태별)
- [x] 반응형 레이아웃

### 제외 (Out of Scope for MVP)

- [ ] 청구서 생성/수정/삭제 (Notion에서 직접 처리)
- [ ] 사용자 인증/로그인
- [ ] PDF 다운로드 (Phase 3에서 구현)
- [ ] 이메일 발송 기능
- [ ] 결제 연동

---

## 8. 구현 단계 (Phases)

### Phase 1: Notion API 연동 및 환경 설정

**목표**: 데이터 연동 기반 구축

- [ ] `@notionhq/client` SDK 설치 및 설정
- [ ] Notion API Key / Database ID 환경 변수 구성
- [ ] `src/lib/notion.ts` — Notion 클라이언트 및 유틸 함수 작성
- [ ] TypeScript 타입 정의 (`Invoice`, `InvoiceStatus` 등)
- [ ] Notion Database에서 청구서 목록 fetch 테스트

**완료 기준**: Notion DB 데이터가 콘솔에 정상 출력됨

---

### Phase 2: 청구서 목록 / 상세 UI 구현

**목표**: 핵심 화면 완성

- [ ] 대시보드 페이지 (`/`) — 통계 카드 + 최근 청구서
- [ ] 청구서 목록 페이지 (`/invoices`) — 필터/검색/정렬
- [ ] 청구서 상세 페이지 (`/invoices/[id]`) — 메타 카드 + 블록 렌더링
- [ ] 상태 배지 컴포넌트 (`StatusBadge`)
- [ ] 청구서 카드 컴포넌트 (`InvoiceCard`)
- [ ] 반응형 레이아웃 및 다크 모드 지원

**완료 기준**: 목록 → 상세 페이지 네비게이션 정상 동작, 상태 배지 표시 확인

---

### Phase 3: ISR 캐싱, PDF 다운로드, 배포

**목표**: 성능 최적화 및 프로덕션 배포

- [ ] ISR 설정 (`revalidate` 적용)
- [ ] 인쇄 CSS (`@media print`) 최적화
- [ ] PDF 다운로드 기능 구현 (`react-pdf` 또는 API Route + Puppeteer)
- [ ] SEO 메타 태그 설정
- [ ] Vercel 배포 및 환경 변수 설정
- [ ] 성능 테스트 (Lighthouse)

**완료 기준**: Vercel 배포 성공, PDF 다운로드 정상 동작

---

## 9. 비기능 요구사항

| 항목 | 요구사항 |
|------|----------|
| 성능 | LCP 2.5초 이하 (ISR 캐싱 활용) |
| 반응형 | 모바일(375px) ~ 데스크탑(1440px) 지원 |
| 접근성 | WCAG 2.1 AA 수준 |
| 브라우저 지원 | Chrome, Firefox, Safari, Edge 최신 버전 |
| 코드 품질 | ESLint + Prettier 통과, TypeScript strict 모드 |

---

## 10. 성공 지표

- [ ] Notion DB 연동 후 청구서 목록 로딩 1초 이내
- [ ] 전체 화면 Lighthouse Performance 점수 90점 이상
- [ ] 빌드 오류 0건 (`npm run build` 성공)
- [ ] MVP 기능 체크리스트 100% 완료

---

> 📌 **관련 문서**
> - 개발 로드맵: `@/docs/ROADMAP.md`
> - 프로젝트 구조: `@/docs/guides/project-structure.md`
> - Next.js 가이드: `@/docs/guides/nextjs-15.md`
