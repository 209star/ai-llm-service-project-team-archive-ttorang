
# 또랑 (TORING) · 유치원·어린이집 교사용 AI 기록 대시보드

또랑은 교사가 한 번 남긴 반 활동 기록을 원아별 활동 기록과 관찰일지에 다시 활용할 수 있도록 만든 B2B 웹 데모입니다. AI Camp 6기 팀 프로젝트의 구현과 협업 이력을 담은 저장소입니다.

## 해결하려는 문제

교사는 같은 활동을 반 전체 활동 기록과 원아별 관찰일지에 반복해서 작성합니다. 또랑은 반 공통 활동을 한 번 기록하고, 원아별 사진과 교사 메모를 더해 개별 기록을 작성할 수 있도록 이 과정을 연결했습니다.

## 핵심 사용 흐름

**반 공통 활동 기록 → 원아별 활동 기록 → 관찰일지 초안**

### 1. 사진으로 반 공통 활동 기록 작성

![업로드한 활동 사진, AI 분석 결과, 저장 완료 상태가 보이는 화면](docs/images/01-class-activity.png.jpg)

교사가 활동 사진을 올리면 AI가 활동 제목·내용·키워드 초안을 만듭니다. 교사는 초안을 확인하고 사진과 함께 저장한 뒤 원아별 기록 작성으로 넘어갑니다.

### 2. 원아별 활동 기록 작성 및 저장

![원아별 활동 사진과 교사 메모, AI 초안 및 저장 상태가 보이는 화면](docs/images/02-child-activity.png.jpg)

반 공통 활동 기록에 원아별 사진과 교사 메모를 더해 개별 활동 초안을 만듭니다. 교사는 초안을 검토하고 필요한 내용을 편집한 뒤 저장합니다.

### 3. 저장된 기록을 관찰일지에 재사용

![누리과정 영역별 관찰일지 초안과 참고 활동 메모가 보이는 화면](docs/images/03-observation-draft.png.jpg)

저장된 활동 메모를 바탕으로 누리과정 영역별 관찰일지 초안을 만듭니다. 교사는 기존 기록을 참고하며 초안을 검수하고 수정할 수 있습니다.

## MYEONGJIN(MJ)의 작업 기록

교사용 대시보드에서 반 공통 활동의 **AI 분석 결과를 저장하고, 중단한 작업을 이어 쓰고, 저장된 기록을 다시 열람하는 흐름**을 설계하고 구현했습니다.

- **AI 분석 저장 기준 정의 및 구현** — 사진만 저장되고 분석 결과가 누락되던 문제를 해결했습니다. 1단계 저장 시 활동 사진과 AI 분석 결과가 함께 Supabase에 남도록 저장 기준을 정의하고 구현했습니다. [저장 스펙](docs/활동기록-저장-스펙.md) · [구현 커밋](https://github.com/209star/ai-llm-service-project-team-archive-ttorang/commit/7192496)
- **미완료 활동 기록 이어쓰기** — 당일 1단계 기록을 저장하고 2단계를 작성하지 않은 상태에서 작성 화면에 다시 들어오면 이어쓰기 선택지를 제공하도록 구현했습니다. [이어쓰기 커밋](https://github.com/209star/ai-llm-service-project-team-archive-ttorang/commit/9ee3b42)
- **활동 기록 목록·상세 화면 구현** — 전체·원아별 탭과 기간·반·키워드 필터를 추가하고, 목록에서 저장된 기록의 상세 내용을 열람할 수 있도록 연결했습니다. [목록 커밋](https://github.com/209star/ai-llm-service-project-team-archive-ttorang/commit/adffd92) · [상세 커밋](https://github.com/209star/ai-llm-service-project-team-archive-ttorang/commit/fb89b5b)
- **관찰일지 생성에 쓰이는 원아 데이터 연동** — AI 관찰일지에 반영하는 원아 기질 정보를 코드에 정의된 초기 데이터에서 DB 조회 방식으로 전환했습니다. [DB 전환 커밋](https://github.com/209star/ai-llm-service-project-team-archive-ttorang/commit/780b9d9)

![저장된 반 공통 AI 분석과 원아별 사진·기록을 함께 보여주는 활동 기록 상세 화면](docs/images/04-activity-detail.png.jpg)

*활동 기록 상세에서는 저장된 반 공통 AI 분석과 원아별 사진·기록을 한 화면에서 다시 확인할 수 있습니다.*

2단계 원아별 활동 기록의 DB 연동과 저장은 팀원이 담당했습니다. [2단계 구현 커밋](https://github.com/209star/ai-llm-service-project-team-archive-ttorang/commit/5d3b6c9)

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| 웹 애플리케이션 | Next.js 14 (App Router), TypeScript |
| UI | Tailwind CSS, shadcn/ui |
| 데이터베이스·파일 저장 | Supabase Postgres, Supabase Storage |
| AI 기반 초안 생성 | Anthropic Claude (`@anthropic-ai/sdk`) |

## 로컬 실행

Node.js 20 이상, Git, Supabase 프로젝트, Anthropic API 키가 필요합니다. 새 Supabase 프로젝트를 사용한다면 `supabase/migrations/`의 마이그레이션을 번호 순서대로 적용해 데모용 데이터베이스를 준비합니다.

```bash
git clone https://github.com/209star/ai-llm-service-project-team-archive-ttorang.git
cd ai-llm-service-project-team-archive-ttorang
npm ci
cp .env.example .env.local
```

`.env.local`에 다음 설정값을 입력합니다.

| 환경변수 | 용도 |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase 프로젝트 URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase 익명 키 |
| `SUPABASE_SERVICE_ROLE_KEY` | 서버에서만 사용하는 Supabase 키 |
| `ANTHROPIC_API_KEY` | 서버에서만 사용하는 Anthropic API 키 |

`.env.local`은 커밋 대상에서 제외합니다. 이 데모는 사용자 인증 도입 전의 구조이므로 실행 시 데모용 데이터와 환경을 사용합니다.

```bash
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 열고 **대시보드 보기**를 누르면 `/dashboard`로 이동합니다.

| 명령어 | 용도 |
| --- | --- |
| `npm run dev` | 로컬 개발 서버 실행 |
| `npm run build` | 프로덕션 빌드 |
| `npm run start` | 빌드 결과 실행 |
| `npm run lint` | ESLint 검사 |

Vercel을 연결하는 경우 프로젝트 설정에 위 환경변수를 등록합니다.

## 주요 디렉터리

| 경로 | 내용 |
| --- | --- |
| [`app/dashboard/`](app/dashboard/) | 활동 기록, 관찰일지, 알림장 등 대시보드 화면 |
| [`app/api/`](app/api/) | 활동·원아별 기록 생성 등 API 라우트 |
| [`lib/`](lib/) | Supabase 연결과 데이터 조회 로직 |
| [`supabase/migrations/`](supabase/migrations/) | 데이터베이스 스키마와 데모 데이터 마이그레이션 |
| [`docs/`](docs/) | 기능 정의, 저장 스펙, 팀 작업 문서 |

---

## 🚀 처음 셋업하기

### 1. 저장소 클론

```bash
git clone https://github.com/KernelAcademy-AICamp/ai-camp-6nd-llm-service-project-6-b2b-5.git
cd ai-camp-6nd-llm-service-project-6-b2b-5
```

### 2. 의존성 설치

```bash
npm install
```

### 3. 환경변수 설정

`.env.example`을 복사해 `.env.local`을 만듭니다.

```bash
cp .env.example .env.local
```

`.env.local` 파일을 열어 실제 키 값을 채워 넣습니다.

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGc...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...

# Anthropic
ANTHROPIC_API_KEY=sk-ant-xxxxx
```

> ⚠️ **`.env.local`은 절대 커밋하지 마세요.** `.gitignore`로 제외되어 있지만 항상 확인하세요.
> 키 값은 팀 리더에게 비공개 채널(슬랙 DM, 1Password 등)로 요청하세요.

### 4. 개발 서버 실행

```bash
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000) 접속 → **"안녕하세요, 5팀입니다"** 가 보이면 셋업 완료 ✅

---

## 📜 사용 가능한 스크립트

| 명령어 | 설명 |
|---|---|
| `npm run dev` | 개발 서버 실행 (localhost:3000) |
| `npm run build` | 프로덕션 빌드 |
| `npm run start` | 프로덕션 서버 실행 (빌드 후) |
| `npm run lint` | ESLint 검사 |

---

## 📁 프로젝트 구조

```
.
├── app/                          # Next.js App Router
│   ├── globals.css               # Tailwind + shadcn 테마 변수
│   ├── layout.tsx                # 루트 레이아웃
│   └── page.tsx                  # 홈 페이지
├── components/
│   └── ui/                       # shadcn/ui 컴포넌트
│       └── button.tsx
├── lib/
│   ├── supabase/
│   │   ├── client.ts             # 브라우저용 Supabase 클라이언트
│   │   ├── server.ts             # Server Component용
│   │   └── middleware.ts         # 세션 갱신
│   └── utils.ts                  # cn() 등 유틸
├── middleware.ts                 # Next.js 미들웨어 (Supabase Auth 세션 유지)
├── components.json               # shadcn/ui 설정
├── tailwind.config.ts
├── next.config.mjs
├── tsconfig.json                 # @/* 절대경로 alias
└── package.json
```

---

## 🎨 shadcn/ui 컴포넌트 추가하기

새 컴포넌트가 필요하면 아래 명령어로 추가합니다.

```bash
npx shadcn@latest add input
npx shadcn@latest add card
npx shadcn@latest add dialog
# 등등
```

추가된 컴포넌트는 `components/ui/`에 생성되며, `@/components/ui/...`로 import 합니다.

```tsx
import { Button } from "@/components/ui/button";
```

전체 컴포넌트 목록: [https://ui.shadcn.com/docs/components](https://ui.shadcn.com/docs/components)

---

## 🔐 Supabase 사용 가이드

### 클라이언트 컴포넌트 (브라우저)

```tsx
"use client";
import { createClient } from "@/lib/supabase/client";

const supabase = createClient();
const { data } = await supabase.from("table").select();
```

### 서버 컴포넌트 / Route Handler

```tsx
import { createClient } from "@/lib/supabase/server";

const supabase = createClient();
const { data: { user } } = await supabase.auth.getUser();
```

### ⚠️ 보안 주의사항

- `NEXT_PUBLIC_*` 접두사가 붙은 변수만 브라우저에 노출됩니다.
- `SUPABASE_SERVICE_ROLE_KEY`, `ANTHROPIC_API_KEY`는 **서버 전용**입니다. 절대 클라이언트 코드 / `NEXT_PUBLIC_`에 넣지 마세요.
- Anthropic API 호출은 반드시 **API Route (`app/api/.../route.ts`)** 또는 **Server Action**에서만 수행하세요.
- 모든 Supabase 테이블에는 **RLS(Row Level Security) 정책**을 활성화하세요.

---

## 🌳 Git 협업 규칙 (제안)

### 브랜치 전략

- `main` — 배포 브랜치 (직접 push 금지, PR로만 머지)
- `{이름영문}` — 각자의 브랜치에서 작업후 PR, 작업 전 항상 main에서 pull하고 시작


### 커밋 메시지 (Conventional Commits) 예시

```
feat: 채팅 UI 컴포넌트 추가
fix: 로그인 후 리다이렉트 오류 수정
docs: README 셋업 가이드 보완
chore: 의존성 업데이트
refactor: Supabase 클라이언트 분리
```

### PR 머지 전 체크리스트

- [ ] `npm run build`가 통과하는가
- [ ] `npm run lint` 경고가 없는가
- [ ] 환경변수 추가 시 `.env.example` 업데이트했는가
- [ ] 최소 1명 이상 리뷰 받았는가

---

## 🚢 Vercel 배포

Vercel 프로젝트 환경변수에 아래 4개를 등록해야 합니다.

| 변수명 | 환경 |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Production, Preview, Development |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Production, Preview, Development |
| `SUPABASE_SERVICE_ROLE_KEY` | Production, Preview, Development |
| `ANTHROPIC_API_KEY` | Production, Preview, Development |

`main` 브랜치 push → 자동 프로덕션 배포  
PR 생성 → Preview 배포 자동 생성

---

## 🆘 트러블슈팅

**`npm install` 실패**
- Node.js 버전이 18.17 이상인지 확인 (`node --version`)
- `node_modules/`와 `package-lock.json` 삭제 후 재시도

**`localhost:3000` 접속 시 환경변수 오류**
- `.env.local` 파일이 프로젝트 루트에 있는지 확인
- 변수명 오타 확인 (특히 `NEXT_PUBLIC_` 접두사)
- 개발 서버 재시작 (`Ctrl+C` → `npm run dev`)

**Supabase 401 오류**
- `.env.local`의 키가 Supabase 대시보드의 키와 일치하는지 확인
- 해당 테이블의 RLS 정책 확인

**그 외 막히면** → 팀 슬랙 채널에 에러 메시지 전체 복사해서 공유 🙏
