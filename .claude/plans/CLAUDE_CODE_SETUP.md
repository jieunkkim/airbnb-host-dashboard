# Claude Code 초기 셋팅 가이드

> 현재 단일 HTML 파일 프로젝트를 Claude Code로 이어받아
> React + Vite 기반으로 고도화하기 위한 셋팅 가이드입니다.

---

## 1. 프로젝트 폴더 준비

현재 `index.html`이 있는 폴더를 그대로 사용합니다.

```bash
cd airbnb-dashboard
```

---

## 2. Claude Code 시작

```bash
claude
```

---

## 3. CLAUDE.md 작성 (가장 중요)

Claude Code는 프로젝트 루트의 `CLAUDE.md` 파일을 매 대화마다 자동으로 읽습니다.
프로젝트 컨텍스트를 여기에 담아두면 매번 설명하지 않아도 돼요.

아래 내용으로 `CLAUDE.md` 파일을 프로젝트 루트에 생성하세요.

```markdown
# 에어비앤비 호스트 대시보드

## 프로젝트 개요
에어비앤비 호스트 팀(4명)이 사용하는 내부 관리 대시보드.
숙소 4개의 예약 현황, 청소/소모품/방역 일정을 통합 관리한다.

## 기술 스택
- Frontend: React + Vite
- Backend: Firebase (Auth, Firestore, Hosting)
- 배포: Firebase Hosting (`firebase deploy`)

## Firebase 프로젝트
- Project ID: airbnb-host-dashboard
- Firestore 컬렉션: bookings, settings
- Auth: Google OAuth

## 환경변수
`.env` 파일 사용 (`.gitignore` 처리됨)
- VITE_ 접두사 필수 (Vite 규칙)
- 민감 정보는 절대 소스코드에 하드코딩 금지

## Firestore 데이터 구조
\```
bookings/{bookingId}
  - id: string
  - guest: string
  - prop: 'A' | 'B' | 'C' | 'D'
  - checkin: 'YYYY-MM-DD'
  - checkout: 'YYYY-MM-DD'
  - pickup: boolean
  - dropoff: boolean
  - isNew: boolean
  - tasks:
    - clean: { date: string, note: string }
    - supply: { date: string, note: string }
    - pest: { date: string, note: string }

settings/allowedEmails
  - emails: string[]

settings/ical
  - A: string (iCal URL)
  - B: string
  - C: string
  - D: string
\```

## 보안 정책
- 관리자 이메일: .env의 VITE_ADMIN_EMAIL
- 일반 팀원: Firestore settings/allowedEmails 목록으로 관리
- 관리자만 팀원 목록 편집 UI 접근 가능

## 고도화 플랜
IMPROVEMENT_PLAN.md 참고

## 주요 컨벤션
- 컴포넌트: 함수형 + hooks
- 스타일: CSS modules 또는 Tailwind (결정 전)
- 언어: 한국어 UI, 영어 코드/주석
```

---

## 4. .env 파일 생성

```bash
# .env
VITE_FIREBASE_API_KEY=AIzaSyCh7zjdOtL02HuM3fh3okUtTID6ftnlPdc
VITE_FIREBASE_AUTH_DOMAIN=airbnb-host-dashboard.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=airbnb-host-dashboard
VITE_FIREBASE_STORAGE_BUCKET=airbnb-host-dashboard.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=1043650189053
VITE_FIREBASE_APP_ID=1:1043650189053:web:154d80c22600279452d094
VITE_ADMIN_EMAIL=wldmsidqwew@gmail.com
```

---

## 5. .gitignore 확인

GitHub에 올릴 예정이라면 아래 항목이 `.gitignore`에 반드시 있어야 합니다.

```
.env
.env.local
node_modules/
dist/
```

---

## 6. Claude Code에 첫 프롬프트 예시

셋팅 완료 후 Claude Code에서 이렇게 시작하면 돼요.

```
현재 index.html 단일 파일로 된 프로젝트를 React + Vite로 전환하려고 해.
CLAUDE.md와 IMPROVEMENT_PLAN.md를 먼저 읽고,
기존 index.html의 기능을 유지하면서 프로젝트 구조를 잡아줘.
Firebase 연동은 환경변수(.env) 기반으로 처리해줘.
```

---

## 참고

| 파일 | 설명 |
|------|------|
| `CLAUDE.md` | Claude Code가 매번 자동으로 읽는 프로젝트 컨텍스트 |
| `IMPROVEMENT_PLAN.md` | 고도화 로드맵 |
| `.env` | Firebase 설정 및 관리자 이메일 (gitignore) |
| `index.html` | 현재 작동 중인 단일 파일 (전환 전 참고용) |
