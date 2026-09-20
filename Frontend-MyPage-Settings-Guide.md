# 마이페이지·설정 API 연동 가이드 (프론트)

> 상태: **전부 머지 완료** (#125 마이프로필 · #126 설정 · #127 탈퇴). `main` 반영됐습니다.
> **프로필 수정 필드 확장(1-2번의 닉네임·성별·사는곳·직업)은 리뷰 중** ([PR #207](https://github.com/ditto-develop/ditto-server/pull/207) / 이슈 #204).
> 대응 화면: 피그마 `6.1 마이페이지 & 설정` (6.1 프로필 / 6.1.1 프로필 수정 / 6.2 설정 / 6.2.2 차단 목록 / 6.2.4 탈퇴)

## 공통

- Base URL: `https://api.ditto.pics`
- 인증 헤더 (모든 `/api/**`): `X-API-Key: <키>` + `Authorization: Bearer <accessToken>`
- 응답 래핑: **HTTP는 항상 200.** 성공/실패는 `success`로 구분.
  ```json
  { "success": true, "data": { }, "error": null }
  { "success": false, "data": null, "error": { "statusCode": 403, "code": "6011", "message": "..." } }
  ```

### ⚠️ 경로가 `/api/v1` 로 바뀌었습니다

기존 FE(`profileApi.ts`)는 구 백엔드 경로 `/api/users/me/profile`을 호출하고 있어 **현재 전부 404**입니다. 아래 표대로 `/api/v1`로 옮겨야 화면이 붙습니다.

| 화면 | 기존(구 백엔드) | 신규 |
|---|---|---|
| 내 프로필 조회 | `GET /api/users/me/profile` | `GET /api/v1/users/me/profile` |
| 프로필 수정 | `PATCH /api/users/me/profile` | `PATCH /api/v1/users/me/profile` |
| 내 통계 | `GET /api/users/me/stats` | `GET /api/v1/users/me/stats` |
| 받은 평가 | `GET /api/users/me/ratings` | `GET /api/v1/users/me/ratings` |
| 타인 프로필 | `GET /api/users/{id}/profile` | `GET /api/v1/users/{id}/profile` |

---

## 1. 내 프로필 (6.1 프로필)

### 1) 프로필 조회
```
GET /api/v1/users/me/profile
```
```json
{ "success": true, "data": {
  "userId": 1,
  "nickname": "개굴개굴렌",
  "gender": "MALE",                     // MALE | FEMALE (null 가능)
  "age": 27,
  "introduction": "주말마다 한강 산책하는 걸 좋아해요!",  // 소개노트 one-word 답변. 미작성이면 null
  "profileImageUrl": "/assets/avatar/m3.png",           // 캐리커쳐
  "location": "seoul",                  // code
  "occupation": "it-tech",              // code
  "interests": ["workout", "movie-drama", "exhibition"],  // code 목록
  "rating": null,                       // 평점 (아직 null)
  "preferredMinAge": null,              // 미사용
  "preferredMaxAge": null               // 미사용
}, "error": null }
```
- 응답 구조는 타인 공개 프로필(`GET /api/v1/users/{id}/profile`)과 **동일**합니다.
- `age`는 숫자입니다. 화면의 "25~29세" 연령대 표기는 FE에서 변환하세요.

### 2) 프로필 수정
```
PATCH /api/v1/users/me/profile
```
```json
{
  "introduction": "주말마다 한강 산책하는 걸 좋아해요!",  // 최대 50자, 공백만 불가
  "profileImageUrl": "/assets/avatar/m3.png",
  "interests": ["workout", "movie-drama", "exhibition"],  // 1~5개
  "nickname": "산책러버",                                  // 2~10자, 한글·영문·숫자
  "gender": "FEMALE",                                     // MALE | FEMALE
  "location": "busan",                                    // code
  "occupation": "design"                                  // code (서버 엔티티는 job 이지만 요청·응답 모두 occupation)
}
```
- **생략(또는 null)한 필드는 변경하지 않습니다.** 부분 수정이 가능합니다.
- 응답은 조회와 같은 프로필 객체(수정 후 상태)입니다.
- **나이·이메일은 수정할 수 없습니다.** 나이는 생년월일 파생값이고 이메일은 소셜 로그인 식별자입니다. 생년월일은 `PATCH /api/v1/users/me/personal-info`가 맡습니다.
- `introduction`은 소개노트 `one-word` 답변에 저장됩니다 — `GET /api/v1/users/me/intro-notes`로도 같은 값이 보입니다.
- 관심사 code 목록: `workout` `movie-drama` `exhibition` `performance` `photography` `reading` `music` `cooking` `travel` `gaming` `finance` `self-improvement` `pets` `etc`
  - ⚠️ `exhibition`(전시)이 새로 추가됐습니다. 기존에 온보딩 목록에만 없어서 저장 시 400이 났던 값입니다.
- `location`·`occupation` code 집합은 **회원가입과 같습니다.**

**닉네임**
- 형식은 가입과 같습니다 — 2~10자, 한글·영문·숫자(공백·특수문자 불가).
- 이미 쓰이는 닉네임이면 `3003`입니다. **내가 쓰던 닉네임을 그대로 실어 보내는 건 통과합니다** — 다른 항목만 바꿀 때 현재 값을 함께 보내도 됩니다.
- **금칙어 검증은 아직 없습니다**(가입도 마찬가지). 세 경로를 함께 다뤄야 해서 #205로 분리했습니다.
- 중복확인 API(`GET /api/v1/users/nickname/{nickname}/availability`)는 **온보딩 전용**입니다. 로그인 정보를 받지 않아 자기 닉네임에도 `3003`으로 답합니다 — 프로필 수정 화면에서는 쓰지 말고 저장 응답으로 판단하세요.

**성별 변경은 상대에게 바로 보입니다**
성별을 저장해 둔 스냅샷이 없어 매칭 목록·프로필 조회가 모두 현재 값을 읽습니다. 이미 매칭된 상대가 프로필을 다시 열면 바뀐 성별이 보입니다. 이미 성사된 매칭은 그대로 유지되고 다음 회차 후보만 새 성별로 계산됩니다.

**실패 응답**
| 상황 | code |
|---|---|
| 소개 50자 초과 / 공백만 / 관심사 0개·6개 이상 / 없는 관심사·사는곳·직업 code / 닉네임 형식 위반 | `0001` (BAD_REQUEST) |
| 이미 쓰이는 닉네임 | `3003` (NICKNAME_ALREADY_EXISTS) |

### 3) 내 통계
```
GET /api/v1/users/me/stats
```
```json
{ "success": true, "data": {
  "participationWeeks": 5,   // 참여 주차 = 완주한 퀴즈 수
  "matchCount": 3,           // 매칭 성사 = 개설된 채팅방 수
  "meetingCount": 2          // 만남 횟수 = 상대방 평가에서 '만났어요'를 받은 개수
}, "error": null }
```

### 4) 받은 평가
```
GET /api/v1/users/me/ratings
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
- **비공개 규칙**: `totalCount < publicThreshold(3)`이면 `averageScore: 0`, `noShowCount: 0`, `ratings: []`로 내려갑니다(`totalCount`만 실제 값). 화면은 "평가가 충분하지 않아요"를 노출하세요.
- `ratings`는 **최신순**입니다. 코멘트 3개 노출과 `+N`(= `totalCount - 3`) 표기는 FE 계산입니다.
- 별점 표시 반올림(평균 .5 이상 올림 — 3.6 → 별 4개)도 FE에서 처리하세요. 서버는 원본 평균을 줍니다.
- `comment`는 미입력이면 `null`입니다.
- **타인의 받은 평가**는 같은 스키마로 `GET /api/v1/users/{id}/ratings` 입니다 → [[Frontend-Native-Login-Peer-Profile-Guide]].

---

## 2. 설정 (6.2 설정)

### 계정 섹션
기존 `GET /api/v1/users/me`를 그대로 사용합니다 (`email`, `phoneNumber`, `name`, `birthDate`, `gender`).
휴대폰 마스킹(`010-****-1234`)은 FE 처리입니다.

### 1) 알림 설정 조회
```
GET /api/v1/users/me/notification-settings
```
```json
{ "success": true, "data": { "matching": true, "chat": true, "marketing": false }, "error": null }
```
- 한 번도 저장하지 않은 회원은 **기본값**(매칭·채팅 수신, 마케팅 미수신)을 받습니다. 404는 없습니다.

### 2) 알림 설정 수정 (부분 패치)
```
PATCH /api/v1/users/me/notification-settings
```
```json
{ "chat": false }
```
- 토글 하나를 누를 때 **그 항목만** 보내면 됩니다. 생략한 항목은 변경되지 않습니다.
- 응답은 수정 후 전체 설정 객체입니다.
- ℹ️ 현재는 값 저장·조회만 동작합니다(푸시 발송 인프라는 아직 없음).

### 3) 차단 목록
```
GET /api/v1/users/me/blocks
```
```json
{ "success": true, "data": [
  { "id": 42, "nickname": "댕이누나", "profileImageUrl": "/assets/avatar/f1.png", "blockedAt": "2026-08-04 12:00:00" }
], "error": null }
```
- **최신순**입니다. 차단 사유는 내려가지 않습니다(화면에도 노출하지 않음).
- `id`는 **차단된 회원 ID**입니다(차단 레코드 ID가 아님) — 해제 API 경로에 그대로 사용하세요.

### 4) 차단 해제
```
DELETE /api/v1/users/me/blocks/{memberId}
```
- 응답 `data`는 없습니다. **멱등** — 차단하지 않은 상대를 해제해도 성공입니다.

### 5) 차단 생성

두 경로가 있습니다.

**(a) 신고와 함께 차단** — 신고 화면 하단 체크박스 "이 사용자 차단하기"
```
POST /api/v1/user-reports
```
```json
{
  "reportedMemberId": 2,
  "reason": "inappropriate-behavior",
  "source": "chat-room",
  "detail": "...",
  "imageKeys": [],
  "block": true          // ← 체크박스. 생략 시 false (자동 차단 아님)
}
```
- `source` code에 **`chat-room`이 추가**됐습니다. 기존에 채팅에서 신고하면 400이 났던 값입니다.

**(b) 신고 없이 차단만**
```
POST /api/v1/users/me/blocks
```
```json
{ "memberId": 2 }
```
- **멱등** — 이미 차단한 상대면 아무 일도 일어나지 않고 성공합니다.
- 자기 자신은 차단할 수 없습니다(`0001`).

### 차단의 효력 (서버가 집행)
- 차단 상대는 **내 프로필을 조회할 수 없습니다** — `GET /api/v1/users/{id}/profile`이 `0003`(FORBIDDEN). **방향 무관**이며(내가 차단했든 상대가 차단했든) 매칭 이력이 있어도 막힙니다.
- **1:1 매칭 후보에서 서로 제외**됩니다.

---

## 3. 탈퇴 (6.2.4)

```
POST /api/v1/users/{id}/leave
```
```json
{ "reason": "not-useful" }     // 선택, 최대 50자. 화면은 사유 선택 전 제출 버튼 비활성
```
- `{id}`는 **본인 ID**여야 합니다(타인 지정 시 `0003`).
- 응답은 탈퇴 처리된 회원 정보입니다.

**소프트 삭제입니다.** 계정은 즉시 사용 불가가 되지만 데이터는 남고, **30일 이내 같은 소셜 계정으로 재로그인하면 자동 복구**됩니다(별도 복구 API 없음). 30일이 지나면 배치가 완전 삭제합니다.

**탈퇴 후 상태**
- 보유하던 accessToken·refreshToken은 무효입니다. 보호 API 접근·토큰 갱신 모두 `6012`(MEMBER_LEFT, 403).
- 복구 경로는 **재가입(소셜 로그인)** 뿐입니다.

**실패 응답**
| 상황 | code | 화면 문구 |
|---|---|---|
| 진행 중인 매칭(PENDING/ACCEPTED) 또는 끝나지 않은 채팅방이 있음 | `6011` | "진행 중인 매칭이 있어 탈퇴할 수 없습니다." |
| 재매칭이 성사됐는데 채팅방이 아직 없음 | `6011` | 위와 같은 코드·메시지입니다 — 보통 1분 안에 풀립니다. 자세한 조건은 [[Frontend-Review-Rematch-Guide]] |
| 본인 아님 | `0003` | — |
| 없는 회원 | `0004` | — |

---

## 서버가 담당하지 않는 것

FE에서 처리하거나 아직 없는 항목입니다.

| 항목 | 처리 |
|---|---|
| 서비스 이용약관 · 개인정보 처리방침 | FE 정적 문서 |
| 공지사항 · 자주 묻는 질문 | 노션 링크 이동 |
| 앱 버전 | FE 상수 |
| 휴대폰 번호 마스킹 | FE |
| 별점 반올림 · 코멘트 3개 노출 · `+N` | FE |
| 연령대("25~29세") 변환 | FE (`age` 숫자로 내려감) |
| 매칭 히스토리 (1:1 / 그룹 / 재매칭) | **미구현** — 화면·스펙 확정 후 |
| 알림 센터 (받은 알림 목록·읽음) | 별도 기능입니다 — [[Frontend-Notification-Guide]] (설정의 알림 토글과 무관하게 쌓입니다) |

## 참고

- 전체 스펙(Swagger UI): https://api.ditto.pics/docs
- 관련 이슈: #122(마이프로필) · #123(설정) · #124(탈퇴) / 프로필 수정 필드 확장: #204 · [PR #207](https://github.com/ditto-develop/ditto-server/pull/207)
- 탈퇴 정책 배경: 레포 `docs/adr/0016-member-leave-soft-delete-and-restore.md`
