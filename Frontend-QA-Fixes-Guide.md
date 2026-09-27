# QA 수정사항 FE 작업 목록 (닉네임·평가 상태·신고·방 알림)

> 상태: **PR 리뷰 중**(#223, 이슈 #222). 머지 후 dev 배포되면 아래 순서로 붙이면 된다.
> 공통(인증 헤더·`ApiResponse` 래핑·HTTP 항상 200)은 [[Frontend-Chat-Guide]]와 같다. 실패는 `success=false` + `error.code`로 가른다.

## 한눈에

| # | QA 항목 | FE 작업 | 필수 여부 |
|---|---|---|---|
| 1 | 가입 중 닉네임 선점 | 온보딩 닉네임 확인을 **v2로 교체** | **필수** (안 바꾸면 선점 효과 없음) |
| 2 | 닉네임 수정 2회/14일, 채팅 중 불가 | 프로필 수정에 남은 횟수·잠금 안내 + 에러 2종 처리 | **필수** |
| 3 | 평가 완료 / 아직 안 열림 구분 | 채팅방 목록의 `reviewStatus`로 분기 | **필수** |
| 4 | 신고 사유 다중 선택 | 신고 화면 다중 선택 + `reasons[]` 전송 | **필수** |
| 5 | 대화방별 알림 끄기 | 방 메뉴에 토글 + `isMuted` 표시 | **필수** |
| – | 개방 전 방이 "종료"로 보임 | `isEnded` 대신 `status` 사용 권장 | 권장 |

모든 응답 변경은 **필드 추가**라 기존 화면은 깨지지 않는다. 신고의 `reason`(단일)도 당분간 계속 받는다.

---

## 1. 온보딩 닉네임 확인 → v2 (10분 예약)

```
GET /api/v2/users/nickname/availability?nickname=산책러버
Authorization: Bearer {accessToken}   ← v1과 달리 JWT 필수 (가입 중 PENDING 토큰 OK)
X-API-Key: …
```
```jsonc
{ "success": true, "data": { "available": true, "reservedUntil": "2026-09-27T18:40:12.123456" }, "error": null }
```

- `available=true`면 **그 닉네임을 10분 동안 내가 쥔다.** 그 사이 다른 사람은 확인(v1·v2)에서 `available=false`, 가입 버튼에서 `3003`을 받는다.
- 경로 변수가 아니라 **쿼리 파라미터**다(`?nickname=`). URL 인코딩은 쿼리 규칙대로.
- 다른 닉네임을 다시 확인하면 이전 예약은 풀리고 새 닉네임으로 옮겨 간다. 같은 닉네임을 다시 확인하면 10분이 연장된다.
- 형식이 틀리면(2~10자, 한글·영문·숫자 외) `0001 BAD_REQUEST` — 기존 입력 검증 메시지를 그대로 쓰면 된다.
- 가입(`POST /api/v1/users`)이 성공하면 예약은 서버가 푼다. FE가 할 일 없음.

작업:

- [ ] 온보딩 닉네임 단계(`Step_2.tsx` → `checkExternalNicknameAvailability`)를 v2 경로 + Bearer 토큰으로 교체
- [ ] (선택) `reservedUntil`이 지나면 가입 전에 다시 확인하도록 안내 — 10분 넘게 머무는 경우만 해당
- [ ] 가입 버튼에서 `3003`(이미 사용 중)을 받으면 닉네임 단계로 돌려보내기 — 예약이 만료된 뒤 남이 가져간 경우

> v1(`/api/v1/users/nickname/{nickname}/availability`)은 그대로 남아 있다. 프로필 수정처럼 로그인한 화면에서도 v2를 쓰면 똑같이 예약된다.

## 2. 프로필 수정 — 닉네임 변경 제한

규칙: **2회 바꾸면 14일 잠금 → 풀리면 다시 2회.** 가입 때 정한 닉네임, 지금과 같은 값을 다시 보내는 것은 세지 않는다. **끝나지 않은 채팅방(예약·진행 중)이 하나라도 있으면 바꿀 수 없다.**

남은 횟수는 내 정보에 있다:

```
GET /api/v1/users/me
```
```jsonc
{
  "email": "…", "birthDate": "…", "name": "…", "phoneNumber": "…", "gender": "MALE",
  "nicknameChangeRemaining": 1,            // 0이면 잠김
  "nicknameChangeLockedUntil": null        // 잠겨 있으면 해제 시각 ("2026-10-11T12:00:00")
}
```

`PATCH /api/v1/users/me/profile`에서 새로 나올 수 있는 에러:

| code | 의미 | 화면 처리 예 |
|---|---|---|
| `3004` NICKNAME_CHANGE_LOCKED | 2회 소진, 14일 잠금 중 | "MM월 DD일부터 다시 바꿀 수 있어요" (`nicknameChangeLockedUntil`) |
| `3005` NICKNAME_CHANGE_IN_ACTIVE_CHAT | 진행·예약 중인 채팅방이 있음 | "대화 중에는 닉네임을 바꿀 수 없어요" |
| `3003` NICKNAME_ALREADY_EXISTS | 남이 쓰는 중이거나 예약 중 | 기존 중복 처리 그대로 |

작업:

- [ ] 프로필 수정 진입 시 `GET /users/me`로 `nicknameChangeRemaining`·`nicknameChangeLockedUntil` 읽기
- [ ] 닉네임 입력 옆에 "남은 변경 N회" 표시, 0이면 입력 비활성 + 해제 날짜 안내
- [ ] `3004`·`3005` 에러 문구 처리
- [ ] **닉네임을 안 바꿨으면 요청에서 `nickname`을 빼거나 기존 값 그대로 보내기** — 같은 값은 세지 않고 채팅방 제한에도 안 걸린다. 다른 항목(사는곳 등)만 바꾸는 저장이 막히지 않게.

## 3. 평가 상태 — 채팅방 목록의 `reviewStatus`

`GET /api/v1/chat/rooms` 각 항목에 세 필드가 추가됐다:

```jsonc
{
  "roomId": 2,
  "status": "ENDED",                 // SCHEDULED(개방 전) / ACTIVE / ENDED — 서버 시각 기준
  "reviewStatus": "IN_PROGRESS",     // 아래 표
  "reviewId": 31,                    // 열린 평가 ID (없으면 null)
  "isMuted": false,                  // §5
  "isEnded": true,
  …
}
```

| `reviewStatus` | 의미 | 화면 |
|---|---|---|
| `NOT_APPLICABLE` | 평가가 없는 방 (재매칭 방) | 평가 버튼 숨김 |
| `NOT_OPENED` | 아직 안 열림 — 방이 안 끝났거나, 끝났는데 평가 생성 대기 중(곧 열림) | "평가가 곧 열려요" / 비활성 |
| `NOT_STARTED` | 열렸고 아직 시작 안 함 | "평가하기" |
| `IN_PROGRESS` | 일부 대상만 제출 | "이어서 평가하기" |
| `COMPLETED` | 평가 완료 | "평가 완료" (재진입 막기) |

작업:

- [ ] 채팅방 목록·종료된 방 화면의 평가 진입점을 `reviewStatus`로 분기 (지금은 `/member-reviews` 목록에 없으면 전부 같은 상태로 보임)
- [ ] 평가 제출 경로에 `reviewId` 사용 가능 (`PUT /api/v1/member-reviews/{reviewId}/targets/{memberId}`)
- [ ] 푸시/알림 센터에서 평가 요청(`REVIEW_REQUEST`·`REVIEW_REMINDER`, `targetId = roomId`)으로 들어올 때도 방 목록의 `reviewStatus`로 완료 여부 판단

## 4. 신고 사유 다중 선택

```
POST /api/v1/user-reports
```
```jsonc
{
  "reportedMemberId": 12,
  "reasons": ["inappropriate-behavior", "false-information"],   // 1개 이상 (신규)
  "source": "profile",
  "detail": "대화 중 폭언을 반복했습니다.",                         // etc 가 하나라도 있으면 필수
  "imageKeys": [],
  "block": false
}
```

- 사유 code는 기존과 같다: `inappropriate-behavior` · `money-demand` · `false-information` · `underage` · `etc`.
- `reasons`가 있으면 `reason`(단일)은 무시된다. 둘 다 없거나 빈 배열이면 `0001`.
- `etc`가 섞였는데 `detail`이 비면 `6003`(기존과 같음).
- 내 제재 조회(`/users/me/sanction`)의 `reason`은 **하나**(선택한 것 중 가장 심각한 사유)로 그대로 나온다.

작업:

- [ ] 신고 화면 사유 선택을 단일 → 다중(체크박스)으로
- [ ] 요청 바디를 `reason` → `reasons[]`로 교체
- [ ] `etc` 체크 시 상세 입력 필수 처리(기존 로직을 "하나라도 etc면"으로)

## 5. 대화방별 알림 끄기

```
PUT    /api/v1/chat/rooms/{roomId}/mute     // 끄기
DELETE /api/v1/chat/rooms/{roomId}/mute     // 켜기
```

- 둘 다 멱등이고 응답 `data`는 없다. 성공 후 방 목록의 `isMuted`가 바뀐다(목록을 다시 받거나 로컬에서 토글).
- **막는 것: 이 방의 채팅 알림 푸시 6종** — 새 메시지 · 방 오픈 · 첫 메시지 리마인드 · 종료 임박 · 투표 생성 · 투표 마감.
- **안 막는 것:** 알림 센터 적재(센터에는 계속 쌓임), 평가 요청 같은 매칭 알림.
- 전체 채팅 알림 토글(설정 화면)이 꺼져 있으면 방 설정과 상관없이 채팅 푸시는 안 간다.
- 방 멤버가 아니거나 나간 방이면 `7001`/`7002`.

작업:

- [ ] 채팅방 상단 메뉴(또는 방 설정)에 "알림 끄기/켜기" 토글
- [ ] 방 목록 항목에 음소거 아이콘 (`isMuted`)

## (권장) 개방 전 방 표시 — `status` 사용

- 목록 항목에 `status`(`SCHEDULED`/`ACTIVE`/`ENDED`)가 생겼다. **서버 시각 기준**이라 dev 시각 오버라이드에서도 맞게 나온다.
- `opensAt`을 기기 시계와 비교하거나 `isEnded`만 보고 그리던 곳은 `status`로 바꾸는 걸 권장한다. `SCHEDULED`면 "금요일에 열려요", `ENDED`면 "종료".
- 1:1·그룹 방이 오버라이드에서 곧바로 종료되던 문제는 #219에서 고쳐졌다.

---

## 에러 코드 요약 (신규)

| code | 이름 | 나오는 곳 |
|---|---|---|
| `3004` | NICKNAME_CHANGE_LOCKED | 프로필 수정 |
| `3005` | NICKNAME_CHANGE_IN_ACTIVE_CHAT | 프로필 수정 |

기존 `3003` NICKNAME_ALREADY_EXISTS는 이제 **남의 10분 예약**에도 나오고, 동시 가입 충돌에서 `9999` 대신 나온다.

## 관련

- [[Frontend-Chat-Guide]] · [[Frontend-Review-Rematch-Guide]] · [[Frontend-MyPage-Settings-Guide]] · [[Frontend-Push-Guide]]
- 서버 설계: 레포 `docs/adr/0032-nickname-reservation-and-change-limit.md`, `docs/domains/member.md`·`chat.md`·`notification.md`·`memberreport.md`
