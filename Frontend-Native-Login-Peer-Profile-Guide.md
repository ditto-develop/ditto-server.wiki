# 네이티브 소셜 로그인 · 타인 프로필 API 연동 가이드

> 상태: 둘 다 **리뷰 중** — 네이티브 로그인 [PR #158](https://github.com/ditto-develop/ditto-server/pull/158)(이슈 #157) / 타인 프로필 [PR #160](https://github.com/ditto-develop/ditto-server/pull/160)(이슈 #159)
> 대응: FE 요청 문서 `BE-Request-App`의 **D**(앱) · `BE-Request`의 **5**(웹)

한 장에 앱·웹 두 건이 들어 있습니다. 앱 담당은 [1번](#1-네이티브-소셜-로그인-앱--d), 웹 담당은 [2번](#2-타인-프로필-보조-웹--5)만 보셔도 됩니다.

---

## ⚠️ 요청서와 달라진 점 (먼저 확인해 주세요)

| 항목 | 요청서 | 실제 구현 | 이유 |
|---|---|---|---|
| `GET /users/{id}/answers` | 상대의 이번 주 퀴즈 **답변** | 상대 답변 대신 **나와의 일치 요약**(`matchedCount`·`totalCount`·`matchRate`) | 피그마 `3.1 매칭 & 프로필`에서 화면이 그리는 건 일치 개수 + 등급 라벨(그룹은 평균 일치 수)뿐이고, 선택지 원문을 쓰는 화면이 없습니다. "일치 개수만 줘도 된다"고 열어주신 쪽을 택했습니다 |
| 네이티브 로그인 응답 | `accessToken`·`signupRequired`·`sanctioned` | + `sanctionCode`·`suspendedUntil` | "제재 분기 의미를 콜백과 동일하게" 요청에 맞추려면 콜백 쿼리가 주던 두 값이 함께 필요합니다. 안 쓰시면 무시하면 됩니다 |
| `PublicProfileResponse.rating` | "아직 null" | **채워집니다** (공개 기준 미달이면 여전히 null) | 별도 호출 없이 프로필만으로 평균 별점 표시가 가능합니다 |
| 타인 받은 평가의 코멘트 | "정책상 안 되면 평균+총건수만" | **코멘트까지 공개** | 화면이 코멘트 칩을 쓰고 평가가 프로필의 신뢰 지표라 공개로 정했습니다. 이견 있으면 알려주세요 — `ratings`만 빈 배열로 비우면 되고 스키마는 그대로입니다 |

---

## 공통

- Base URL: `https://api.ditto.pics`
- 응답 래핑: **HTTP는 항상 200.** 성공/실패는 `success`로 구분합니다.
  ```json
  { "success": true,  "data": { }, "error": null }
  { "success": false, "data": null, "error": { "statusCode": 403, "code": "0003", "message": "접근 권한이 없습니다." } }
  ```
- 일시 포맷은 JSON 본문 기준 **`yyyy-MM-dd HH:mm:ss`** 입니다(ISO-8601 아님). 기존 리다이렉트 콜백의 `suspendedUntil` **쿼리 파라미터**만 ISO-8601(`2026-09-04T00:00`)이니 파서를 공유하지 마세요.

---

## 1. 네이티브 소셜 로그인 (앱) — D

> ⚠️ **2026-09-07 갱신**: 카카오 비즈 앱 전환이 불가해 요청 동의항목이 `profile_nickname` 하나로 줄었습니다.
> 네이티브 SDK 로그인 시 요청할 동의항목·가입 계약 변경은 [[Frontend-Kakao-General-App-Guide]]를 함께 보세요.
> 애플 로그인(App Store 심사 요건)은 [[Frontend-Apple-Login-Guide]]에 따로 있습니다.

기존 리다이렉트 로그인(`GET /api/v1/users/social-login/KAKAO`)은 **그대로 둡니다.** 웹의 유일한 로그인 경로이고, 이건 대체가 아니라 앱용 추가 창구입니다.

```
POST /api/v1/users/social-login/kakao/native
X-API-Key: <키>
Content-Type: application/json

{ "accessToken": "<카카오 SDK가 발급받은 액세스 토큰>" }
```

> **`Authorization` 헤더는 필요 없습니다.** 로그인 전 호출이라 JWT가 없고, 서버도 이 경로에서는 요구하지 않습니다(API Key만 검사).

### 정상 응답

```json
{ "success": true, "data": {
  "accessToken": "eyJhbGciOi...",   // 우리 서비스 accessToken (Bearer로 쓰세요)
  "signupRequired": true,           // true면 아직 PENDING — 회원가입 화면으로
  "sanctioned": false,
  "sanctionCode": null,
  "suspendedUntil": null
}, "error": null }
```

- `signupRequired: true`면 **회원가입(`POST /api/v1/users`)을 마쳐야** 나머지 API가 열립니다. 미완료 상태로 다른 API를 부르면 `3001`(403)입니다. 리다이렉트 로그인의 `signupRequired` 쿼리와 같은 의미입니다.
- 같은 카카오 계정이면 리다이렉트 로그인으로 만든 회원과 **동일한 회원**으로 이어집니다(웹에서 가입 → 앱에서 네이티브 로그인 OK).

### 제재 회원

```json
{ "success": true, "data": {
  "accessToken": null,
  "signupRequired": false,
  "sanctioned": true,
  "sanctionCode": "MEMBER_SUSPENDED",     // 또는 MEMBER_BANNED
  "suspendedUntil": "2026-09-04 00:00:00" // 정지만 존재. 영구 차단은 null
}, "error": null }
```

- **`success`는 `true`입니다** — 요청이 실패한 게 아니라 "제재 상태"라는 사실을 정상 응답으로 전달합니다. `sanctioned`로 분기하세요.
- 이때는 토큰을 발급하지 않으므로 `Set-Cookie`도 없습니다.
- 정지 해제일이 지난 회원은 로그인 시점에 자동 원복되어 정상 응답을 받습니다.

### refreshToken 쿠키 (앱에서 특히 주의)

- refreshToken은 **본문에 없습니다.** 리다이렉트 로그인과 동일하게 `Set-Cookie`로 내려갑니다: `HttpOnly`, `SameSite=Lax`, `Secure`(운영), **`Path=/api/v1/users/auth`**.
- `Path` 때문에 이 쿠키는 **`/api/v1/users/auth/**` 요청에만 실립니다.** 갱신은 지금처럼 `POST /api/v1/users/auth/refresh`를 부르면 브라우저/웹뷰가 알아서 붙입니다(C 항목의 RefreshToken 전략 그대로).
- fetch/axios에 **`credentials: 'include'`(withCredentials)** 를 반드시 켜세요. 로그인 응답의 쿠키 저장과 이후 갱신 요청 양쪽에 필요합니다.
- **앱이 원격 URL 로드를 유지하는 한**(웹뷰 origin이 `*.ditto.pics`) `SameSite=Lax`로 정상 동작합니다. 만약 로컬 번들(`capacitor://localhost` 등)로 전환하면 크로스사이트가 되어 쿠키가 실리지 않습니다 — 그 경우 서버를 `SameSite=None; Secure`로 바꿔야 하니 **전환 전에 알려주세요.**

### 카카오 앱 설정

- 앱의 네이티브 SDK는 **서버가 쓰는 카카오 앱과 같은 앱**이어야 합니다(같은 앱의 네이티브 앱 키). 다른 앱 키로 받은 토큰은 카카오 회원번호 체계가 달라 계정이 어긋납니다.
- 서버는 아직 토큰의 소속 앱(`app_id`)을 **검증하지 않습니다.** 실배포 전에 서버에서 검증을 추가할 예정이며(별도 이슈), 그때 FE 작업은 없습니다.
- 서버는 `GET /v2/user/me`로 프로필을 읽으므로 SDK 로그인 시 **동의 항목**(이메일·생년월일·이름·전화번호·성별)을 기존 웹과 동일하게 요청해 주세요. 미동의 항목은 서버가 null로 저장하고 로그인 자체는 성공합니다.

### 실패 코드

| code | statusCode | 상황 | 앱 처리 |
|---|---|---|---|
| `1002` | 401 | 카카오 토큰이 만료·위조·다른 앱 발급 | SDK에서 토큰 갱신 후 1회 재시도, 그래도 실패하면 로그인 화면 |
| `0001` | 400 | `accessToken` 누락·빈 문자열 | 요청 점검 |
| `0003` | 403 | `X-API-Key` 누락/오류 | 헤더 점검 |
| `9999` | 500 | 카카오 장애 등 | 잠시 후 재시도 안내 |

---

## 2. 타인 프로필 보조 (웹) — 5

두 API 모두 **인증 필요**(`X-API-Key` + `Authorization: Bearer <accessToken>`)하고, 열람 권한은 **공개 프로필(`GET /users/{id}/profile`)과 동일**합니다 — 매칭이 성사된 상대 또는 같은 그룹채팅 참여자만, 차단 관계면 `0003`(403). 프로필은 보이는데 평점만 403인 상황은 없습니다.

### 2-1) 상대가 받은 평가

```
GET /api/v1/users/{id}/ratings
```

```json
{ "success": true, "data": {
  "averageScore": 4.666666666666667,
  "totalCount": 30,
  "publicThreshold": 3,
  "noShowCount": 1,
  "ratings": [
    { "comment": "대화가 편하고 좋았어요", "createdAt": "2026-08-04 09:00:00" },
    { "comment": null, "createdAt": "2026-08-03 09:00:00" }
  ]
}, "error": null }
```

- `GET /users/me/ratings`와 **완전히 같은 스키마·같은 규칙**입니다([[Frontend-MyPage-Settings-Guide]]의 "받은 평가" 참고). 타입을 그대로 재사용하세요.
- 비공개 규칙도 동일: `totalCount < 3`이면 `averageScore: 0`, `noShowCount: 0`, `ratings: []`(`totalCount`만 실제 값).
- 반올림 표시·코멘트 3개 노출·`+N` 표기는 FE 계산입니다.

### 2-2) 답변 일치 — "나와 같은 답"

```
GET /api/v1/users/{id}/answers
```

```json
{ "success": true, "data": {
  "quizSetId": 12,
  "matchedCount": 8,
  "totalCount": 12,
  "matchRate": 66.7
}, "error": null }
```

- **상대가 무엇을 골랐는지는 내려가지 않습니다.** 배지에 필요한 수치만 줍니다.
- 기준 퀴즈셋은 **두 사람이 함께 완주한 가장 최근 퀴즈셋**입니다. 매칭 주에는 곧 "이번 주 퀴즈"이고, 주가 지나도 값이 비지 않습니다.
- **함께 완주한 퀴즈셋이 없으면** `quizSetId: null`, 나머지 `0` / `0.0`으로 옵니다 → **배지를 감추세요.** 403이 아닙니다.
- `matchRate`는 매칭 알고리즘과 **같은 계산**(일치 문항 ÷ 전체 문항 × 100, 소수점 1자리)이라 매칭 결과 화면의 점수와 어긋나지 않습니다.
- **등급 라벨 문구는 FE 몫입니다** — 피그마의 `matchedCount` 구간(🌟 11~12 / 😊 8~10 / 🙂 6~8 / 👀 5개 이하)이 정본이고 이미 구현돼 있어, 서버가 문자열을 내려주면 정본이 둘이 됩니다.
- **그룹 화면의 "평균 일치 수"도 FE 계산**입니다 — 멤버별로 이 API를 부른 뒤 `matchedCount`를 평균 내세요.

### 2-3) 공개 프로필의 `rating`

```
GET /api/v1/users/{id}/profile   ·   GET /api/v1/users/me/profile
```

- `rating`이 이제 **받은 평가 평균**으로 채워집니다. 공개 기준(3건) 미달이면 `null` — 2-1의 비공개 규칙과 같은 기준이라 두 화면이 어긋나지 않습니다.
- 평균 별점만 보여주는 자리라면 `/ratings`를 따로 부르지 않아도 됩니다. 총 건수·코멘트 칩이 필요할 때만 2-1을 쓰세요.
- `preferredMinAge`·`preferredMaxAge`는 여전히 미사용(`null`)입니다.

### 실패 코드

| code | statusCode | 상황 |
|---|---|---|
| `0003` | 403 | 매칭되지 않은 상대 / 차단 관계(양방향) |
| `0004` | 404 | 없는 회원 id |
| `0002` | 401 | accessToken 만료·누락 |

---

## 이견이 있으면

요청서에 "스펙에 이견 있으면 구현 전에 알려달라"고 적어주셨는데, 위 표의 4가지가 그 대상입니다. 특히 **`/answers`가 요약을 준다는 점**은 FE가 이미 코드를 넣어 두셨다면 영향이 있으니, 원문이 필요한 화면이 있으면 알려주세요 — 계약을 다시 여는 쪽으로 잡겠습니다.

## 참고

- 전체 스펙(Swagger UI): https://api.ditto.pics/docs — 태그 `OAuth` · `Users`
- 이슈/PR: #157 · [PR #158](https://github.com/ditto-develop/ditto-server/pull/158) / #159 · [PR #160](https://github.com/ditto-develop/ditto-server/pull/160)
- 설계 배경(레포): `docs/adr/0019-native-social-login-token-exchange.md` · `docs/adr/0020-peer-profile-answer-match-summary.md` · `docs/domains/auth.md`
- 관련 가이드: [[Frontend-MyPage-Settings-Guide]](내 프로필·받은 평가) · [[Frontend-Push-Guide]](앱 A·B) · [[Frontend-Review-Rematch-Guide]](평가 제출)
