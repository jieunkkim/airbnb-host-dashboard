# 에어비앤비 호스트 대시보드 — 고도화 플랜

> 기능 개발 완료 후 서비스 품질을 높이기 위한 개선 로드맵입니다.
> 우선순위 순으로 정렬되어 있으며, 각 항목은 독립적으로 진행 가능합니다.

---

## Phase 1. 프로젝트 구조 전환 (단일 HTML → React + Vite)

### 배경
현재 모든 코드가 `index.html` 한 파일에 집중되어 있어 유지보수와 기능 확장이 어렵습니다.

### 목표 구조
```
airbnb-dashboard/
├── .env                        # 환경변수 (gitignore 처리)
├── index.html
├── vite.config.js
├── firebase.json
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── firebase.js             # Firebase 초기화
│   ├── components/
│   │   ├── Calendar.jsx
│   │   ├── BookingCard.jsx
│   │   ├── DetailPanel.jsx
│   │   ├── AlertBanner.jsx
│   │   └── modals/
│   │       ├── EditTaskModal.jsx
│   │       ├── IcalModal.jsx
│   │       └── AdminModal.jsx
│   ├── hooks/
│   │   ├── useAuth.js          # 로그인 상태 관리
│   │   └── useBookings.js      # Firestore 실시간 연동
│   └── pages/
│       ├── LoginPage.jsx
│       └── DashboardPage.jsx
```

### 작업 순서
1. `npm create vite@latest` 로 프로젝트 생성
2. Firebase SDK 설치 (`npm install firebase`)
3. 기존 `index.html` 로직을 컴포넌트 단위로 분리
4. 기존 Firestore 데이터 구조 유지 (마이그레이션 불필요)
5. `firebase deploy` 로 동일하게 배포

---

## Phase 2. 보안 강화

### 2-1. Firebase 환경변수 분리

**현재 문제**
`firebaseConfig` 값이 소스코드에 하드코딩되어 있습니다.

**개선 방법**
```bash
# .env 파일
VITE_FIREBASE_API_KEY=AIzaSy...
VITE_FIREBASE_AUTH_DOMAIN=airbnb-host-dashboard.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=airbnb-host-dashboard
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
VITE_ADMIN_EMAIL=wldmsidqwew@gmail.com
```

```js
// src/firebase.js
const firebaseConfig = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
  // ...
};
```

> `.env` 파일은 `.gitignore`에 추가하여 GitHub에 올라가지 않도록 합니다.

---

### 2-2. 팀원 접근 권한 관리 (관리자 UI)

**현재 문제**
허용 이메일이 소스코드에 하드코딩되어 있어 팀원 추가/제거 시 재배포가 필요합니다.

**개선 방법**

Firestore 구조:
```
settings (컬렉션)
└── allowedEmails (문서)
    └── emails: ["팀원1@gmail.com", "팀원2@gmail.com"]
```

로그인 검증 로직:
```
로그인 시도
→ 관리자 이메일(.env)이면 → 바로 허용
→ 일반 계정이면 → Firestore allowedEmails 확인
→ 목록에 있으면 허용 / 없으면 차단
```

관리자 전용 UI (`AdminModal.jsx`):
- 현재 허용된 팀원 목록 표시
- 팀원 이메일 추가 / 제거
- 관리자 로그인 시에만 메뉴 노출

---

### 2-3. Firestore 보안 규칙 설정

**현재 문제**
테스트 모드로 생성되어 인증 없이도 DB 접근이 가능합니다.

**적용할 보안 규칙** (`firestore.rules`):
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // 인증된 사용자만 예약 데이터 읽기/쓰기
    match /bookings/{bookingId} {
      allow read, write: if request.auth != null;
    }

    // 허용 이메일 목록은 인증된 사용자만 읽기, 쓰기는 관리자만
    match /settings/allowedEmails {
      allow read: if request.auth != null;
      allow write: if request.auth.token.email == "관리자이메일";
    }

    // iCal URL은 인증된 사용자만
    match /settings/ical {
      allow read, write: if request.auth != null;
    }
  }
}
```

> Firebase 콘솔 → Firestore → 규칙 탭에서 직접 적용 가능합니다.

---

## Phase 3. 기능 고도화

### 3-1. 알림 시스템 개선

**현재 문제**
대시보드를 열어야만 알림을 확인할 수 있습니다.

**개선 방향 (선택)**

| 방법 | 난이도 | 비용 |
|------|--------|------|
| 브라우저 푸시 알림 | 낮음 | 무료 |
| 카카오톡 알림 (카카오 API) | 중간 | 무료~유료 |
| 이메일 알림 (Firebase + SendGrid) | 중간 | 소규모 무료 |
| Firebase Cloud Messaging (FCM) | 중간 | 무료 |

> 우선 브라우저 푸시 알림부터 구현하고 필요 시 카카오톡으로 확장 권장

---

### 3-2. iCal 자동 동기화

**현재 문제**
동기화 버튼을 수동으로 눌러야 합니다.

**개선 방법**
Firebase Cloud Functions를 사용해 주기적으로 자동 동기화:
```
Firebase Cloud Functions
└── 매 1시간마다 iCal URL 읽기 → Firestore 업데이트
```

> Cloud Functions는 Firebase 유료 플랜(Blaze)이 필요하지만,
> 사용량이 적으면 실제 비용은 거의 0원입니다.

---

### 3-3. 숙소 설정 관리 UI

**현재 문제**
숙소 이름이 A/B/C/D로 고정되어 있고 코드에 하드코딩되어 있습니다.

**개선 방향**
```
settings/properties (Firestore)
└── [{ id: 'A', name: '제주 협재 숙소', icalUrl: '...' }, ...]
```
- 관리자가 숙소 이름, iCal URL을 UI에서 직접 관리
- 숙소 추가/삭제 가능

---

## 작업 우선순위 요약

| 순서 | 항목 | 이유 |
|------|------|------|
| 1 | Firestore 보안 규칙 적용 | 현재 DB가 외부에 열려 있음 — 즉시 적용 권장 |
| 2 | React + Vite 전환 | 이후 모든 작업의 기반 |
| 3 | 환경변수 분리 | 전환과 동시에 처리 |
| 4 | 팀원 권한 관리 UI | 관리 편의성 |
| 5 | 자동 동기화 | 편의 기능 |
| 6 | 알림 시스템 | 편의 기능 |
| 7 | 숙소 설정 관리 UI | 확장성 |

---

> 📌 **즉시 할 수 있는 것 (배포 없이 Firebase 콘솔에서)**
> - Firestore 보안 규칙 테스트모드 → 인증 필요 모드로 변경
> - `settings/allowedEmails` 문서 수동 생성
> - 숙소별 iCal URL 직접 입력
