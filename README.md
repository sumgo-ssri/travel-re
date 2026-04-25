# travel-planner-app



> 비행기 예약부터 숙소, 일정 플랜까지 AI와 대화하며 한 번에 끝내는 여행 어시스턴트

[![Status](https://img.shields.io/badge/status-prototype-purple)]()
[![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20Android-blue)]()
[![Stack](https://img.shields.io/badge/stack-React%20Native-61DAFB)]()

---

## 📌 프로젝트 소개
AI와 자연스럽게 대화하며 여행을 계획하는 모바일 앱입니다. 사용자가 "오사카 5/4~5/7로 맛집 위주로 가고 싶어"라고 말하면, AI가 비행기·숙소·일자별 일정·예상 경비까지 모두 분석해 동적으로 결과 페이지를 띄워줍니다.

### 왜 또 다른 AI 여행 플래너인가?

기존 서비스(Trip-Genie 등)는 다음과 같은 한계가 있습니다.

- 복잡한 요청에 대한 완성도 낮은 결과물
- AI 채팅창과 결과 페이지가 분리되어 있어 정적인 사용 경험
- 여행 *당일* 실시간 변수(날씨, 위치)에 대응하지 못함
- 여행 성향이 다른 일행들과의 조율 기능 부재

Aria는 위 모든 지점을 **동적 페이지 + 실시간 데이터 + 그룹 협업**으로 해결합니다.

---

## ✨ 핵심 차별점

### 🌧️ 1. 날씨 기반 일정 자동 조정

여행 일정은 보통 몇 달 전에 짜기 때문에 날씨를 고려할 수 없습니다. 이 어플은 여행 *당일* 날씨를 실시간으로 분석해 일정을 효율적으로 재조정합니다.

> **예시**: "5/5 오후 강수확률 80%. 14:00 우메다 공중정원을 실내 코스인 그랑프론트 쇼핑몰로 바꿀까요?" → 사용자 동의 시 자동 반영

### 📍 2. GPS 기반 실시간 주변 추천

계획 없이 떠나는 여행자도, 계획에 없던 장소를 마주친 여행자도 모두 만족시킵니다. 현재 위치를 기준으로 주변 맛집·관광지·카페를 거리순으로 보여주고, 즉석에서 일정에 추가할 수 있습니다.

### 🎯 3. 일행별 여행 성향 매칭

액티비티 좋아하는 사람 + 쇼핑 좋아하는 사람 + 맛집 탐방 좋아하는 사람이 함께 가도 모두 만족할 수 있도록, 각자의 성향 가중치를 반영한 루트를 추천합니다.

### 👥 4. 그룹 투표로 합의된 여행

같이 가는 사람들끼리 방을 만들고, 단계별로 함께 결정합니다.

```
비행기 선택 → 전원 동의 → 숙소 선택 → 전원 동의 → 일정 계획
```

각 단계는 일행 모두의 동의가 있어야 다음으로 넘어가, 분쟁 없이 합의된 여행을 만들 수 있습니다.

### 💬 5. 사용 후 후기 커뮤니티

다녀온 사람들이 SNS처럼 사진과 글을 남깁니다. 다른 사용자가 참고할 수 있고, 반응이 좋은 장소는 AI가 다음에 일정을 짤 때 우선적으로 참고합니다.

---

## 🎨 화면 구성 (14 screens · 4 flows)

### 01 · 온보딩 & 메인
| # | 화면 | 핵심 요소 |
|---|------|-----------|
| 1 | 로그인 | 이메일/비밀번호 + 소셜 로그인 (Google, Apple) |
| 2 | 메인 | "새 여행 만들기" 큰 CTA + 진행 중인 여행 + 인기 여행지 |

### 02 · 새 여행 만들기 (셋업 플로우)
| # | 화면 | 핵심 요소 |
|---|------|-----------|
| 3 | 일행 초대 | 인원 카운터 + 이메일 초대 + 수락/대기 상태 |
| 4 | 여행지·기간 | 도시 검색 + 날짜 + 예산 슬라이더 + 여행 스타일 다중 선택 |

### 03 · AI 채팅 + 동적 결과 (4단계 진행)
| # | 화면 | 핵심 요소 |
|---|------|-----------|
| 5 | AI Chat 탭 | 상단 4단계 진행바 + 챗 버블 + 동적 결과 갱신 |
| 6 | Results — 목적지 | 매칭 점수% 카드 (3개 추천) |
| 7 | Results — 비행기 | 그룹 투표 + 가격 비교 카드 |
| 8 | Results — 숙소 | 3/3 합의 표시 + 호텔 카드 |
| 9 | Results — 일자별 일정 | Day 1~4 탭 + 타임라인 + 실내/야외 태그 |
| 10 | 날씨 알림 | 외부→실내 일정 재추천 카드 |

### 04 · 부가 기능
| # | 화면 | 핵심 요소 |
|---|------|-----------|
| 11 | GPS | 지도 + 현재 위치 핀 + 카테고리 필터 + 거리순 추천 |
| 12 | 커뮤니티 | SNS형 후기 카드 + 별점 + "내 일정 추가" |
| 13 | 저장한 여행 | 진행 중/완료/초안 분류 |
| 14 | 프로필 | 여행 통계 + 권한 관리 + 성향 설정 |

> 디자인 미리보기: `mockup/travel_app_mockup.html`을 브라우저에서 열어보세요.

---

## 🧭 하단 내비게이션

```
┌─────────┬─────┬───────────┬───────┬─────────┐
│  Chat   │ GPS │ Community │ Saved │ Profile │
└─────────┴─────┴───────────┴───────┴─────────┘
```

---

## 🛠️ 기술 스택

### Android (Native)
- **Kotlin** `2.0+` — 메인 개발 언어
- **Jetpack Compose** — 선언형 UI 프레임워크
- **Material 3** — 디자인 시스템
- **Navigation Compose** — 화면 전환
- **Coroutines + Flow** — 비동기 처리
- **Hilt** — 의존성 주입
- **Room** — 로컬 DB (오프라인 캐시)
- **DataStore** — 사용자 설정 저장
- **Retrofit + OkHttp + Moshi** — REST API 통신
- **Coil** — 이미지 로딩
- **Google Maps Compose** — 지도 표시
- **Firebase Cloud Messaging** — 푸시 알림 (날씨 알림 등)
- **Accompanist Permissions** — 위치 권한 처리

### Backend
- **Kotlin + Spring Boot 3** (또는 **Ktor 3**)
- **PostgreSQL 15** — 사용자·여행·일정 데이터
- **Redis 7** — 캐싱 + 실시간 그룹 투표 상태
- **Spring WebSocket / STOMP** — 그룹 채팅, 실시간 알림
- **Exposed** 또는 **Spring Data JPA** — ORM
- **Flyway** — DB 마이그레이션
- **JWT (jjwt)** — 인증
- **Spring AI** 또는 **Anthropic Java SDK** — Claude 연동

### AI / External APIs
- **Anthropic Claude API** — 여행 계획 생성, 자연어 대화, 일정 재조정
- **OpenWeather API** — 날씨 예보
- **Skyscanner / Amadeus API** — 항공권 검색
- **Booking.com / Agoda API** — 숙소 검색
- **Google Maps Platform** — 지도, 장소 검색, 거리 계산
- **FCM** — 푸시 알림

### Infra & DevOps
- **Gradle (Kotlin DSL)** — 빌드 시스템
- **AWS** (EC2, RDS, S3, CloudFront) 또는 **GCP**
- **Docker + Docker Compose** — 컨테이너화
- **GitHub Actions** — CI/CD (Android 빌드 + 서버 배포)
- **ktlint + detekt** — 코드 품질 검사
- **JUnit 5 + MockK + Compose UI Test** — 테스트

---

## 📁 프로젝트 구조 (예정)

```
ai-travel-concierge/
├── android/                       # Android 앱 (Kotlin + Compose)
│   ├── app/
│   │   ├── src/main/java/com//travel/
│   │   │   ├── ui/                # 14개 화면 (Compose)
│   │   │   │   ├── auth/          # 로그인, 회원가입
│   │   │   │   ├── home/          # 메인 화면
│   │   │   │   ├── tripsetup/     # 새 여행 만들기 (3-4)
│   │   │   │   ├── chat/          # AI 채팅 + 결과 (5-9)
│   │   │   │   ├── weather/       # 날씨 알림 (10)
│   │   │   │   ├── gps/           # GPS 주변 추천 (11)
│   │   │   │   ├── community/     # 커뮤니티 (12)
│   │   │   │   ├── saved/         # 저장한 여행 (13)
│   │   │   │   ├── profile/       # 프로필 (14)
│   │   │   │   ├── components/    # 공통 Composable
│   │   │   │   └── theme/         # Color, Typography, Shape
│   │   │   ├── data/
│   │   │   │   ├── remote/        # Retrofit API 인터페이스
│   │   │   │   ├── local/         # Room DAO, Entity
│   │   │   │   └── repository/    # Repository 구현체
│   │   │   ├── domain/
│   │   │   │   ├── model/         # 도메인 모델
│   │   │   │   ├── usecase/       # UseCase
│   │   │   │   └── repository/    # Repository 인터페이스
│   │   │   ├── di/                # Hilt 모듈
│   │   │   └── util/
│   │   └── src/main/res/
│   ├── build.gradle.kts
│   └── settings.gradle.kts
├── server/                        # Kotlin 백엔드 (Spring Boot)
│   ├── src/main/kotlin/com/aria/travel/
│   │   ├── controller/            # REST 컨트롤러
│   │   ├── service/
│   │   │   ├── ai/                # Claude 연동
│   │   │   ├── weather/           # 날씨 분석 + 일정 재조정
│   │   │   ├── flight/            # 항공권 검색
│   │   │   ├── hotel/             # 숙소 검색
│   │   │   └── group/             # 그룹 투표 로직
│   │   ├── domain/                # 엔티티 + 도메인 모델
│   │   ├── repository/            # JPA Repository
│   │   ├── ws/                    # WebSocket 핸들러
│   │   ├── config/                # Spring 설정
│   │   └── security/              # JWT, Spring Security
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   └── db/migration/          # Flyway SQL
│   └── build.gradle.kts
├── mockup/                        # UI 목업
│   └── travel_app_mockup.html
├── docs/
└── docker-compose.yml
```

> 추후 iOS도 추가한다면 **Kotlin Multiplatform (KMP) + Compose Multiplatform**으로 `domain`, `data` 모듈을 공유할 수 있도록 모듈화를 고려하세요.

---

## 🚀 시작하기 (개발 환경)

### 사전 요구 사항
- **JDK 17** 이상
- **Android Studio Hedgehog (2023.1)** 이상
- **Android SDK 34** (compileSdk) / **SDK 26** (minSdk)
- **PostgreSQL 15+**
- **Redis 7+**
- **Docker Desktop** (선택, DB/Redis 실행 편의)

### 저장소 클론

```bash
git clone https://github.com/your-org/ai-travel-concierge.git
cd ai-travel-concierge
```

### 환경 변수 설정

`local.properties`(android), `application.yml`(server)에 API 키를 설정합니다.

```properties
# android/local.properties
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_MAPS_API_KEY=AIza...
SERVER_BASE_URL=http://10.0.2.2:8080
```

```yaml
# server/src/main/resources/application.yml
anthropic:
  api-key: ${ANTHROPIC_API_KEY}
openweather:
  api-key: ${OPENWEATHER_API_KEY}
google:
  maps-api-key: ${GOOGLE_MAPS_API_KEY}
```

### DB / Redis 실행

```bash
docker-compose up -d postgres redis
```

### 백엔드 실행

```bash
cd server
./gradlew bootRun
# http://localhost:8080
```

### Android 앱 실행

```bash
cd android
./gradlew installDebug
# 또는 Android Studio에서 'Run' (Shift+F10)
```

### 테스트

```bash
# 안드로이드 단위 테스트
./gradlew :app:testDebugUnitTest

# Compose UI 테스트
./gradlew :app:connectedDebugAndroidTest

# 백엔드 테스트
cd server && ./gradlew test


## 🎨 디자인 시스템

| 토큰 | 값 |
|------|-----|
| Primary Gradient | `#6366F1 → #A855F7` |
| Background Deep | `#0B0B1A` |
| Background Card | `#1E1E36` |
| Text Primary | `#FFFFFF` |
| Text Secondary | `#B8B8D4` |
| Accent Green | `#10B981` |
| Accent Amber | `#F59E0B` |
| Border Radius (Card) | `16px` |
| Border Radius (Phone) | `42px` |
| Font | SF Pro Display / Pretendard |

> 디자인 토큰은 `app/src/main/java/com/example/travelplanner/ui/theme/Color.kt` 에 정의되어 있다. 새로운 색을 만들지 말고 항상 토큰을 import 해서 사용한다.

---

## 🧑‍💻 코딩 컨벤션

> **여러 명이 같이 개발하므로 충돌·중복 의존성·패턴 일관성 깨짐을 방지하기 위해 아래 규칙을 따른다.**
> Claude/Cursor 같은 AI 코딩 도구에 작업 지시할 때도 이 컨벤션을 함께 첨부할 것.

### 1. 패키지 / 폴더 구조

```
com.example.travelplanner
├── auth/         로그인·회원가입
├── chat/         AI 채팅 + 결과 화면 (예정)
├── result/       비행기·숙소·관광지 결과 카드 (예정)
├── home/         메인 화면 (예정)
├── community/    커뮤니티 (예정)
├── gps/          GPS 주변 추천 (예정)
├── saved/        저장한 여행 (예정)
├── profile/      프로필 (예정)
├── ui/
│   ├── theme/    Color, Theme, Type
│   └── components/  공통 Composable (Button, Card 등)
├── data/         (도입 시) Retrofit, Room, Repository
└── domain/       (도입 시) UseCase, 도메인 모델
```

**규칙**
- 한 기능은 한 패키지에. 다른 기능 패키지를 직접 import 하지 말고, 공통은 `ui/components` 또는 `domain/` 으로 추출한다.
- 화면 단위 Composable 파일은 `XxxScreen.kt`, ViewModel 은 `XxxViewModel.kt`, 상태는 `XxxState.kt`.

### 2. 의존성 관리 (중요!)

**모든 라이브러리는 `gradle/libs.versions.toml` 에 등록한 후 `libs.xxx` 로만 참조한다.**

```kotlin
// ❌ 금지 — 직접 좌표 작성
implementation("com.squareup.retrofit2:retrofit:2.11.0")

// ✅ 올바름 — 카탈로그 키 사용
implementation(libs.retrofit)
```

**라이브러리 추가 절차**
1. `libs.versions.toml` 의 `[versions]` 에 버전 추가
2. `[libraries]` 에 키 등록 (`-` 구분, 예: `retrofit-converter-moshi`)
3. `app/build.gradle.kts` 에 `implementation(libs.xxx)` 추가
4. `docs/IMPLEMENTATION.md` 의 해당 기능 섹션에 *왜 추가했는지* 기록

**버전 충돌 회피**
- AndroidX Compose 관련은 항상 `platform(libs.androidx.compose.bom)` 을 통해 BOM 으로 관리. 개별 버전 명시 금지.
- 같은 라이브러리를 `compileOnly` / `runtimeOnly` / `implementation` 등 여러 모드로 동시 추가 금지.
- 한 패키지(예: kotlinx-coroutines)에서 여러 아티팩트를 쓸 때는 같은 `version.ref` 를 공유하도록 등록.

### 3. 시크릿 / API 키

- 절대 코드에 하드코딩 금지. **`local.properties` → `BuildConfig` 주입** 패턴을 사용한다.
- `app/build.gradle.kts` 에서 `buildConfigField` 로 노출, 코드에서는 `BuildConfig.FOO` 로 접근.
- `local.properties` 는 `.gitignore` 에 포함되어야 한다.
- 새 시크릿을 추가할 때는 `local.properties` 에 빈 값으로 라인을 추가하고, 발급 절차를 `docs/` 에 마크다운으로 정리한다 (예: `SETUP_GOOGLE_SIGNIN.md`).

### 4. UI / Compose 규칙

- **다크 테마 고정**. `lightColorScheme` / `dynamicColor` 사용 금지. 색은 항상 `ui/theme/Color.kt` 의 토큰만 사용.
- **하드코딩 금지**: `Color(0xFF...)` 직접 작성 금지. 새 색이 필요하면 먼저 `Color.kt` 에 추가.
- **상태 호이스팅**: `XxxScreen` 은 ViewModel 을 직접 받고, 실제 UI 는 `XxxScreenContent(state, onEvent...)` stateless Composable 로 분리해 `@Preview` 가능하게 만든다.
- **`@Preview` 필수**: 화면 단위 Composable 은 항상 Preview 를 함께 작성한다 (다크 배경 `0xFF0B0B1A`).
- **`Modifier` 는 인자 끝**, 기본값 `Modifier`. 외부에서 주입 가능하게.
- **단위는 항상 `.dp` / `.sp`**. `px` 직접 사용 금지.
- 폰트 사이즈, 간격은 가능하면 디자인 토큰화 (현재는 inline 허용, 패턴 굳어지면 `Type.kt` / `Spacing.kt` 로 추출 예정).

### 5. 상태 관리 / 비동기

- 화면 상태는 `data class XxxUiState` + `MutableStateFlow<XxxUiState>` 로 단일화.
- ViewModel 안에서만 `_uiState.update { ... }` 호출, 외부엔 `StateFlow` (read-only) 만 노출.
- 외부 IO (네트워크, Credential Manager 등) 는 모두 `suspend fun` 으로 작성, ViewModel 에서 `viewModelScope.launch` 로 실행.
- 컨텍스트가 필요한 SDK 는 별도 클래스로 래핑 (예: `GoogleAuthClient`) — ViewModel 에 안드로이드 SDK 의존을 누설하지 않는다.

### 6. 네이밍

| 대상 | 규칙 | 예 |
|---|---|---|
| 클래스 / Composable | PascalCase | `LoginScreen`, `AuthViewModel` |
| 함수 / 변수 | camelCase | `signInWithGoogle`, `passwordVisible` |
| 상수 | UPPER_SNAKE_CASE 또는 PascalCase (Compose 토큰) | `GOOGLE_WEB_CLIENT_ID`, `BgDeep` |
| 파일 | 클래스명과 동일 | `LoginScreen.kt` |
| Composable 함수 | 명사 또는 명사구 (PascalCase) | `GradientButton`, `AppLogo` |
| 콜백 함수 | `on` 접두 + 사건 | `onSignInSuccess`, `onEmailChange` |

### 7. 커밋 / PR

- 기능 단위 브랜치: `feat/login`, `feat/chat`, `fix/login-validation`
- 커밋 메시지는 **한 줄 한국어** 가능, 하지만 동사로 시작: `로그인 화면 추가`, `Credential Manager 폴백 추가`

### 8. AI 코딩 도구 사용 시 권장 프롬프트 헤더

```text
이 프로젝트는 Kotlin + Jetpack Compose Android 앱이다.
README.md 의 "코딩 컨벤션" 섹션과 docs/IMPLEMENTATION.md 의 기존 구현을 반드시 따른다.
- 의존성은 gradle/libs.versions.toml 에 등록 후 libs.xxx 로 참조
- 색은 ui/theme/Color.kt 토큰만 사용 (하드코딩 금지)
- 화면 = XxxScreen.kt + XxxViewModel.kt + XxxUiState
- 다크 테마 고정 (lightColorScheme / dynamicColor 사용 금지)
- 새 기능 추가 시 docs/IMPLEMENTATION.md 에 섹션 추가
```

---
