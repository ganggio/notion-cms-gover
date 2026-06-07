# Notion CMS 개인 경험 기록 웹앱

듣고, 보고, 읽고, 느꼈던 **개인 경험을 쉽게 기록하고 조회·분류**하는 웹앱입니다.
[Notion](https://www.notion.so/)을 CMS(Content Management System)로 활용하여, **Notion에서 글을 작성하면 자동으로 개인 위키(이 웹앱)에 반영**됩니다.

- **작성**은 익숙한 Notion 에디터에서, **조회·분류**는 전용 웹앱에서 — 별도 관리자 UI가 필요 없습니다.
- 카테고리·태그·검색으로 쌓인 메모를 빠르게 찾고, 모바일/데스크톱 모두에서 쾌적하게 읽을 수 있습니다.

> 📄 제품 요구사항은 [docs/PRD.md](docs/PRD.md)를 참고하세요.

## 주요 기능 (제품)

| 기능 | 설명 |
| --- | --- |
| 메모 목록 | Notion DB에서 메모를 가져와 최신순으로 표시 |
| 메모 상세 | 개별 메모의 본문·메타데이터·연관 정보 표시 |
| 카테고리 필터 | `Category`(select) 기준 분류·조회 |
| 태그 필터 | `Tags`(multi_select) 기준 분류·조회 |
| 검색 | 본문/소스 키워드 검색 *(Post-MVP)* |
| 반응형 | 모바일·태블릿·데스크톱 대응 |

## 환경 변수 (Notion 연동)

Notion API 연동을 위해 프로젝트 루트에 `.env.local`을 만들고 다음 값을 설정합니다. (이 파일은 `.gitignore`에 의해 커밋되지 않습니다.)

```bash
# .env.local
NOTION_API_KEY=secret_xxx       # Notion Integration 토큰
NOTION_DATABASE_ID=xxxxxxxx     # 메모 데이터베이스 ID
```

1. [Notion Developers](https://developers.notion.com/)에서 Internal Integration 생성 → API 키 발급
2. 메모 데이터베이스를 해당 Integration에 **Connect**(공유)
3. 데이터베이스 URL에서 Database ID 추출 → 환경 변수에 등록

---

## 기반 스타터킷

이 프로젝트는 아래의 Next.js 대시보드 스타터킷 위에 구축됩니다. 컴포넌트·레이아웃·코딩 규약은 이 기반을 따릅니다.

## 기술 스택

> **한 줄 요약** — Next 16 + React 19 + Tailwind v4 + shadcn(radix-nova) 위에 RHF/Zod, TanStack Table, cmdk, sonner를 얹은 모던 대시보드 스타터킷.

### 핵심 프레임워크

| 영역       | 라이브러리                          |
| ---------- | ----------------------------------- |
| 프레임워크 | Next.js 16 (App Router, Turbopack)  |
| 라이브러리 | React 19                            |
| 언어       | TypeScript (strict)                 |

### 스타일 & UI

| 영역          | 라이브러리                                       |
| ------------- | ------------------------------------------------ |
| 스타일        | Tailwind CSS v4 (`@theme inline`)                |
| 애니메이션    | tw-animate-css                                   |
| 클래스 유틸   | class-variance-authority + clsx + tailwind-merge |
| UI 컴포넌트   | shadcn/ui (radix-nova) + radix-ui                |
| 아이콘        | lucide-react                                     |
| 테마          | next-themes                                      |

### 폼 & 검증

| 영역      | 라이브러리                                    |
| --------- | --------------------------------------------- |
| 폼 상태   | react-hook-form                               |
| 스키마    | zod v4                                        |
| 리졸버    | @hookform/resolvers                           |

### 데이터 & 상호작용

| 영역          | 라이브러리                |
| ------------- | ------------------------- |
| 데이터 테이블 | @tanstack/react-table v8  |
| 명령 팔레트   | cmdk                      |
| 토스트        | sonner                    |
| 날짜          | date-fns (ko 로케일)      |
| 공통 훅       | usehooks-ts               |

### 개발 도구

| 영역    | 라이브러리                                          |
| ------- | --------------------------------------------------- |
| 린터    | ESLint (eslint-config-next)                         |
| 브라우저 검증 | Playwright MCP (`.mcp.json`에 등록, Claude Code 전용) |

## 프로젝트 구조

```
src/
├── app/
│   ├── layout.tsx                    # 루트 레이아웃 + Providers
│   ├── globals.css                   # Tailwind v4 + 테마 변수
│   ├── page.tsx                      # /dashboard 리다이렉트
│   ├── (dashboard)/                  # 대시보드 라우트 그룹
│   │   ├── layout.tsx                # Sidebar + Header
│   │   ├── dashboard/                # 대시보드 홈
│   │   ├── users/[id]/               # Promise<{id}> 패턴
│   │   ├── forms/                    # RHF + Zod 데모
│   │   ├── modals/                   # Dialog/Confirm 데모
│   │   └── settings/                 # 탭 기반 설정
│   └── (auth)/                       # 인증 라우트 그룹
│       ├── login/
│       ├── register/
│       └── forgot-password/
│
├── components/
│   ├── providers.tsx                 # next-themes + Toaster + TooltipProvider
│   ├── ui/                           # shadcn primitives (28개)
│   ├── layout/                       # Sidebar, Header, ThemeToggle 등
│   ├── data-table/                   # TanStack Table 래퍼
│   ├── forms/                        # ProfileForm 등
│   ├── feedback/                     # PageHeader, EmptyState, LoadingState
│   ├── dialogs/                      # ConfirmDialog
│   ├── dashboard/                    # KPI, Modals 데모, AppearanceSettings
│   ├── users/                        # users-columns
│   └── auth/                         # LoginForm, RegisterForm 등
│
├── lib/
│   ├── utils.ts                      # cn (clsx + twMerge)
│   ├── constants.ts                  # 매직 넘버 중앙화
│   ├── nav-config.ts                 # 사이드바 메뉴 정의
│   ├── format.ts                     # date-fns 래핑 + Intl
│   ├── validations/                  # Zod 스키마 (auth, user)
│   └── mock-data.ts                  # 데모 데이터
│
└── types/
    ├── nav.ts                        # NavItem, NavGroup
    └── user.ts                       # User, UserRole, UserStatus
```

## 시작하기

```bash
npm install
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 열면 자동으로 `/dashboard`로 이동합니다.

## 주요 기능

### 다크모드
`next-themes`의 `ThemeProvider`가 라이트/다크/시스템 3가지 모드를 지원하며 FOUC를 방지합니다.
헤더의 테마 토글 또는 `/settings/appearance` 페이지에서 변경할 수 있습니다.

### 명령 팔레트 (Cmd+K)
헤더의 검색 버튼을 클릭하거나 `Cmd+K` (Mac) / `Ctrl+K` (Windows) 단축키로 활성화됩니다.
사이드바의 모든 메뉴를 빠르게 검색하여 이동할 수 있습니다.

### 데이터 테이블
`@tanstack/react-table` v8 기반으로 정렬, 검색, 페이지네이션, 컬럼 visibility 토글이 모두 지원됩니다.
`/users` 페이지에서 풀 데모를 확인할 수 있습니다.

### 폼
`react-hook-form` + `zod` v4 + `@hookform/resolvers/zod` 조합의 표준 패턴을 사용합니다.
`/forms`에서 프로필 폼, `/login` `/register` `/forgot-password`에서 인증 폼을 확인할 수 있습니다.

### 반응형 레이아웃
- `lg` (1024px) 이상: 좌측 고정 사이드바 + 상단 헤더
- `lg` 미만: 햄버거 버튼 클릭 시 Sheet 기반 모바일 사이드바

## 스크립트

```bash
npm run dev      # 개발 서버 실행
npm run build    # 프로덕션 빌드
npm run start    # 프로덕션 서버 실행
npm run lint     # ESLint 검사
```

## shadcn 컴포넌트 추가

`components.json`이 `radix-nova` 스타일로 설정되어 있어 일관된 결과를 보장합니다.

```bash
npx shadcn@latest add <컴포넌트명>
```

## 코딩 규약

- 들여쓰기 2칸, camelCase, PascalCase (컴포넌트)
- 매직 넘버는 `lib/constants.ts`에 정의
- `any` 금지, `console.log` 금지 (sonner toast 활용)
- 함수에 한국어 JSDoc 주석
- shadcn 패턴 준수: `data-slot`, CVA, `cn()`

## 라이선스

MIT
