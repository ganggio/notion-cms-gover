# PRD: 개인 경험 기록 웹앱 (Notion CMS 기반)

> 듣고, 보고, 읽고, 느꼈던 개인 경험을 쉽게 기록하고 조회·분류하는 웹앱

| 항목 | 내용 |
| --- | --- |
| 문서 버전 | 1.0 |
| 작성일 | 2026-06-07 |
| 상태 | Draft |
| 작성자 | dawnowl |

---

## 1. 개요 (Overview)

### 1.1 프로젝트명
개인 경험(듣고, 보고, 읽고, 느꼈던)을 쉽게 기록하고 조회·분류할 수 있는 웹앱

### 1.2 목적
Notion을 CMS(Content Management System)로 활용하여, 일상에서 마주친 개인 경험을 메모로 남기고 이를 웹에서 조회·분류한다. **Notion에서 글을 작성하면 자동으로 개인 위키(웹앱)에 반영**되는 흐름을 만드는 것이 핵심이다.

### 1.3 CMS로 Notion을 선택한 이유
- **작성 경험 분리**: 글쓰기는 익숙한 Notion 에디터에서, 조회·분류는 전용 웹앱에서 한다. 별도 관리자(Admin) UI를 만들 필요가 없다.
- **자동 반영**: Notion 데이터베이스에 메모를 추가하면 웹앱이 Notion API로 데이터를 읽어 그대로 노출한다. 배포/입력 파이프라인을 따로 운영하지 않아도 된다.
- **구조화된 데이터**: Notion 데이터베이스의 속성(select, multi_select, date 등)을 그대로 카테고리·태그·발행일 등 메타데이터로 활용할 수 있다.

### 1.4 대상 사용자
- 1차 사용자: 작성자 본인(개인 위키/세컨드 브레인 용도)
- 잠재 사용자: 작성자가 공개한 메모를 읽는 방문자(읽기 전용)

---

## 2. 목표와 비목표 (Goals & Non-Goals)

### 2.1 목표
- Notion 데이터베이스에 쌓인 메모를 웹에서 빠르게 조회한다.
- 카테고리·태그·검색으로 원하는 메모를 쉽게 찾는다.
- 모바일/데스크톱 모두에서 쾌적하게 읽을 수 있는 반응형 UI를 제공한다.

### 2.2 비목표 (이번 범위 밖)
- 웹앱 내에서의 메모 작성·수정·삭제 (작성은 전적으로 Notion에서)
- 사용자 인증/회원가입/권한 관리
- 댓글, 좋아요 등 소셜 기능
- 다국어(i18n) 지원

---

## 3. 주요 기능 (Features)

| # | 기능 | 설명 | 우선순위 |
| --- | --- | --- | --- |
| F1 | 메모 목록 조회 | Notion DB에서 메모를 가져와 최신순으로 목록 표시 | MVP |
| F2 | 메모 상세 페이지 | 개별 메모의 본문·메타데이터·연관 정보 표시 | MVP |
| F3 | 카테고리별 필터링 | Category(select) 기준으로 메모 분류·조회 | MVP |
| F4 | 태그별 필터링 | Tags(multi_select) 기준으로 메모 분류·조회 | MVP |
| F5 | 검색 | 본문/소스 기준 키워드 검색 | Post-MVP |
| F6 | 반응형 디자인 | 모바일·태블릿·데스크톱 대응 | MVP |
| F7 | 연관 메모 표시 | RelatedUID 기반으로 연결된 메모 링크 노출 | Post-MVP |
| F8 | 메모의 메모(MemoOfMemo) | 메모에 대한 추가 코멘트 표시 | Post-MVP |

---

## 4. 기술 스택 (Tech Stack)

| 영역 | 기술 |
| --- | --- |
| Frontend | Next.js 15 (App Router), TypeScript |
| CMS | Notion API (`@notionhq/client`) |
| Styling | Tailwind CSS, shadcn/ui |
| Icons | Lucide React |
| Deployment | Vercel |

> 참고: 이 저장소(Next.js 16 + React 19 + Tailwind v4)의 실제 환경과 차이가 있을 수 있으므로, 구현 시 `node_modules/next/dist/docs/01-app/` 및 기존 코드 패턴을 우선 확인한다.

---

## 5. 데이터 모델 (Notion Database Schema)

Notion 데이터베이스 1개를 메모 저장소로 사용한다. 속성 구성은 다음과 같다.

| 속성명 | Notion 타입 | 설명 | 필수 |
| --- | --- | --- | --- |
| Category | select | 카테고리 (예: 책, 영화, 음악, 생각) | ✅ |
| Tags | multi_select | 태그 (자유 분류) | ⬜ |
| Published | date | 발행일 (목록 정렬 기준) | ✅ |
| Memo | text | 메모 본문 | ✅ |
| Source | text | 메모 소스 (출처, 인용 등) | ⬜ |
| UID | text | 메모 고유번호 (식별자) | ✅ |
| RelatedUID | text | 연관 메모 고유번호 (연결) | ⬜ |
| MemoOfMemo | text | 메모에 대한 메모 (추가 코멘트) | ⬜ |

### 5.1 도메인 타입 (TypeScript)

```ts
/** Notion 메모 한 건을 표현하는 도메인 타입 */
export interface Memo {
  uid: string;           // UID — 고유 식별자
  category: string;      // Category — select 값
  tags: string[];        // Tags — multi_select 값
  published: string;     // Published — ISO 날짜 문자열
  memo: string;          // Memo — 본문
  source?: string;       // Source — 출처
  relatedUid?: string;   // RelatedUID — 연관 메모 UID
  memoOfMemo?: string;   // MemoOfMemo — 메모에 대한 메모
}
```

---

## 6. 화면 구성 (Screens / Routes)

| 화면 | 경로(예시) | 설명 |
| --- | --- | --- |
| 홈 | `/` | 최근 메모 목록(최신순). 카테고리/태그 진입점 제공 |
| 글 상세 | `/memo/[uid]` | 개별 메모의 본문·메타데이터·연관 메모 표시 |
| 카테고리 | `/category/[category]` | 특정 카테고리에 속한 메모 목록 |
| 태그 | `/tag/[tag]` | 특정 태그가 달린 메모 목록 |

### 6.1 홈 화면 요구사항
- 최신 발행일순으로 메모 카드 목록 표시
- 각 카드: 카테고리 배지, 태그, 본문 일부(요약), 발행일
- 상단/사이드에 카테고리·태그 필터 진입 UI

### 6.2 글 상세 화면 요구사항
- 메모 본문 전체 표시
- 메타데이터: 카테고리, 태그, 발행일, 소스
- MemoOfMemo가 있으면 구분된 영역에 표시
- RelatedUID가 있으면 연관 메모로 이동하는 링크 제공

---

## 7. MVP 범위 (Scope)

### 7.1 포함
- Notion API 연동 (데이터 fetch)
- 글 목록 페이지 (홈)
- 글 상세 페이지
- 카테고리 / 태그별 목록
- 기본 스타일링 (Tailwind + shadcn/ui)
- 반응형 디자인

### 7.2 제외 (Post-MVP)
- 검색 기능 (F5)
- 연관 메모 자동 링크 그래프 (F7)
- 캐싱/ISR 고도화, 페이지네이션/무한 스크롤
- 다크 모드 외 테마 커스터마이징

---

## 8. 구현 단계 (Implementation Phases)

| 단계 | 작업 | 산출물 |
| --- | --- | --- |
| 1 | Notion API 패키지 설치 및 환경 설정 | `@notionhq/client` 설치, `.env` 구성 |
| 2 | Notion 데이터베이스 생성 및 API 키 설정 | DB 스키마 확정, Integration 연결 |
| 3 | 글 목록 페이지 구현 | 홈 + 카테고리/태그 목록 |
| 4 | 글 상세 페이지 구현 | `/memo/[uid]` 상세 뷰 |
| 5 | 스타일링 및 최적화 | 반응형, 성능(캐싱/ISR) 점검 |

### 8.1 환경 변수

```bash
# .env.local
NOTION_API_KEY=secret_xxx        # Notion Integration 토큰
NOTION_DATABASE_ID=xxxxxxxx      # 메모 데이터베이스 ID
```

> `.env.local`은 절대 커밋하지 않는다. Vercel 배포 시 Project Settings의 Environment Variables에 동일하게 등록한다.

### 8.2 Notion 연동 절차
1. [Notion Developers](https://developers.notion.com/)에서 Internal Integration 생성 → API 키 발급
2. 메모 데이터베이스를 해당 Integration에 **Connect**(공유) 처리
3. 데이터베이스 URL에서 Database ID 추출 후 환경 변수에 등록

---

## 9. 비기능 요구사항 (Non-Functional Requirements)

- **성능**: 목록/상세는 SSG 또는 ISR로 사전 렌더하여 Notion API 호출을 최소화한다. (예: `revalidate` 활용)
- **안정성**: Notion API 호출 실패 시 에러 바운더리/폴백 UI를 제공한다.
- **접근성**: 시맨틱 HTML, 적절한 대비, 키보드 내비게이션을 준수한다.
- **반응형**: 모바일 우선(Mobile-first) 설계.
- **타입 안전성**: `any` 금지, Notion 응답은 도메인 타입으로 변환(매핑 레이어)한다.

---

## 10. 리스크 및 고려사항 (Risks)

| 리스크 | 영향 | 대응 |
| --- | --- | --- |
| Notion API Rate Limit (초당 3회 평균) | 빌드/요청 실패 | ISR + 캐싱, 빌드 타임 fetch 최소화 |
| Notion 스키마 변경 | 매핑 깨짐 | 매핑 레이어 단일화, 속성 누락 시 안전한 기본값 |
| UID 수동 관리 부담 | 식별자 충돌/누락 | Notion formula/auto-id 활용 검토 |
| 비공개 메모 노출 | 프라이버시 | "공개 여부" 속성 추가 검토(Post-MVP) |

---

## 11. 성공 지표 (Success Metrics)

- Notion에 메모 추가 후 웹앱 반영까지 수동 개입 없이 동작(ISR 주기 내).
- 카테고리/태그 클릭 → 해당 목록 정상 필터링.
- 모바일·데스크톱에서 레이아웃 깨짐 없음.
- 주요 페이지 로딩 체감 1초 이내(캐시 적중 시).

---

## 12. 향후 확장 (Future Work)

- 전문 검색(full-text search) 및 태그 자동완성
- RelatedUID 기반 메모 연결 그래프 시각화
- 공개/비공개 토글, RSS 피드 제공
- 통계 대시보드(카테고리별 기록 빈도 등)
