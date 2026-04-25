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


