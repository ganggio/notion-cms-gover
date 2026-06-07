# claude-nextjs-starters 기술 스택 점검 결과

| 항목 | 값 |
|---|---|
| 점검 일자 | 2026-06-07 |
| 점검 도구 | sequential-thinking + Context7 (Next.js 15.1.8 문서) |
| 점검자 | Claude Code (Opus 4.7) |
| 대상 브랜치 | `main` |
| 점검 방법 | 의존성 / 설정 파일 / 코드 패턴 정적 분석 + `npm run lint` |

---

## 1. 스택 요약

| 영역 | 채택 기술 | 상태 |
|---|---|---|
| 프레임워크 | Next.js **16.2.6** (App Router, Turbopack) | 최신 |
| 런타임 | React **19.2.4** / TypeScript 5 (`strict`) | 최신 |
| 스타일 | Tailwind **v4** (`@theme inline` + `@import`) | 최신 패턴 |
| UI | shadcn/ui `radix-nova` + `radix-ui` 메타 패키지 | 정상 |
| 폼·검증 | RHF 7 + Zod 4 + `@hookform/resolvers` 5 | 최신 |
| 상태/유틸 | `next-themes`, `sonner`, `usehooks-ts`, `cmdk`, `@tanstack/react-table` 8 | 정상 |
| 아이콘 | `lucide-react` **1.14** (2025 메이저) | 정상 |
| 린트 | ESLint 9 flat config + `eslint-config-next` 16.2.6 | 정상 마이그레이션 |

### `npm run lint` 결과

- **0 errors, 1 warning**
- 1 warning은 `src/components/data-table/data-table.tsx:59`의 `useReactTable`이 React Compiler와 호환되지 않아 발생.
- `CLAUDE.md`에 **알려진 외부 라이브러리(TanStack Table) 한계**로 명시되어 무시 가능.

---

## 2. 컨벤션 준수 점검 결과

| 항목 | 결과 | 근거 |
|---|:---:|---|
| `params: Promise<...>` + `await` (Next 16 패턴) | ✅ | `src/app/(dashboard)/users/[id]/page.tsx`의 페이지·`generateMetadata` 양쪽 |
| `useIsClient` SSR 미스매치 가드 | ✅ | `theme-toggle`, `appearance-settings`, `usehooks-demo`, `guide/libraries` 4곳 모두 적용 |
| `<html suppressHydrationWarning>` 유지 | ✅ | `src/app/layout.tsx:41` |
| Providers 단일 마운트 | ✅ | `src/components/providers.tsx` 한 곳 |
| `nav-config`가 사이드바 + cmdk 단일 소스 | ✅ | `src/lib/nav-config.ts` |
| `console.log` 금지 | ✅ | 코드베이스 전체 **0건** |
| `any` 금지 | ✅ | 코드베이스 전체 **0건** |
| `loading.tsx` / `error.tsx` / `not-found.tsx` | ✅ | `src/app/` 루트에 모두 존재 |

> 전반적으로 `CLAUDE.md` 규약 준수율이 매우 높음. 강한 베이스라인 보유.

---

## 3. 개선 권장 사항 (우선순위순)

### 🔴 High — 한 줄 수정으로 효과 큼

#### 1) `shadcn` 패키지를 `devDependencies`로 이동

- **현재 위치:** `package.json:11~30`의 `dependencies` 블록
- **이유:** `shadcn`은 CLI 도구이므로 런타임에 필요 없음
- **효과:** 프로덕션 컨테이너 이미지 크기 감소, 공급망 표면 축소

#### 2) `metadataBase` 추가

- **위치:** `src/app/layout.tsx:19`의 `export const metadata`
- **추가 예:**
  ```ts
  metadataBase: new URL(
    process.env.NEXT_PUBLIC_SITE_URL ?? "http://localhost:3000",
  ),
  ```
- **효과:** 빌드 시 OG/Twitter 카드 절대 URL 경고 제거, SNS 공유 이미지 정상화

---

### 🟡 Medium — 스타터킷 완성도

#### 3) `src/hooks/` 디렉토리 생성 또는 alias 제거

- `components.json:20`의 `aliases.hooks`가 `"@/hooks"`를 가리키는데, 실제 `src/hooks` 디렉토리가 **없음**
- `shadcn add`로 `use-mobile` 같은 훅 포함 컴포넌트를 받을 때 경로 어긋남

#### 4) `app/robots.ts`, `app/sitemap.ts` 추가

- Next 16 파일 컨벤션. 한 줄짜리 export로 충분
- 스타터킷 가치 상승

#### 5) `public/` 폴더 정리

- `vercel.svg`, `next.svg`, `file.svg`, `globe.svg`, `window.svg` 모두 Vercel 기본 스타터 잔재
- 프로젝트 정체성과 맞지 않음

#### 6) `tsconfig.json:3`의 `target: "ES2017"` → `"ES2022"` 권장

- Next/SWC가 알아서 다운레벨하므로 런타임 영향 없음
- IDE 타입 추론(`Array.findLast`, top-level await 등)이 더 정확해짐

---

### 🟢 Low — 선택 사항

#### 7) `next.config.ts`가 사실상 비어 있음

- 스타터킷이라면 `images.remotePatterns`, `experimental.typedRoutes` 같은 자주 쓰는 옵션을 주석으로 가이드해두면 신규 사용자 진입 비용 감소

#### 8) `src/app/error.tsx`의 빈 `useEffect`

- Sentry 등 에러 트래커 연결 지점인데 의도가 주석으로만 있음
- no-op placeholder 함수를 두면 가독성 향상

---

## 4. 점검했지만 문제 아님 (No-issue)

| 항목 | 판단 근거 |
|---|---|
| `radix-ui` 메타 패키지 (1.4.3) | Radix가 2024년부터 권장하는 **단일 패키지 배포 방식** |
| `lucide-react` 1.x | 2025년 1.0 메이저 점프 (ESM/트리쉐이킹 개선판) |
| `data-table.tsx`의 React Compiler 경고 | TanStack Table v8의 알려진 비호환, `CLAUDE.md`에서 무시 가능 명시 |
| ESLint 9 + `eslint-config-next` 16.2.6 | flat config로 잘 마이그레이션됨. 호환 정상 |

---

## 5. 권장 처리 순서

| 순위 | 작업 | 비고 |
|:---:|---|---|
| 1 | High 두 건 (shadcn 이동 + metadataBase 추가) | 변경 면적 최소, 효과 최대 |
| 2 | Medium 3·4번 (hooks alias 정리, robots/sitemap 추가) | 스타터킷 완성도 가장 크게 향상 |
| 3 | Medium 5·6번 (`public/` 정리, tsconfig `target` 상향) | — |
| 4 | Low 두 건 (`next.config` 가이드 주석, `error.tsx` placeholder) | 선택 |
