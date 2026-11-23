# 알림 센터 API 연동 가이드 (프론트)

> 상태: 목록·읽음은 **머지 완료**. **삭제(5번)는 리뷰 중** ([PR #202](https://github.com/ditto-develop/ditto-server/pull/202) / 이슈 #200) — `main` 머지 후 사용 가능합니다.
> 대응 화면: 피그마 `7.2 알림 센터` (기본 / `_모두 읽음` / `_empty`) + 홈 헤더 벨 아이콘

## 공통

- Base URL: `https://api.ditto.pics`
- 인증 헤더 (모든 `/api/**`): `X-API-Key: <키>` + `Authorization: Bearer <accessToken>`
- 응답 래핑: **HTTP는 항상 200.** 성공/실패는 `success`로 구분합니다.
  ```json
  { "success": true, "data": { }, "error": null }
  { "success": false, "data": null, "error": { "statusCode": 404, "code": "0004", "message": "존재하지 않는 알림입니다." } }
  ```
- 일시 포맷: `"2026-08-11 21:12:07"` (다른 API와 동일)

### ⚠️ 설정의 알림 토글과 다른 기능입니다

`GET/PATCH /api/v1/users/me/notification-settings`(매칭·채팅·마케팅 토글, [[Frontend-MyPage-Settings-Guide]])는 **푸시 수신 동의**입니다. 알림 센터는 인앱 기록이라 **토글과 무관하게 항상 쌓입니다** — 채팅 알림을 끈 사용자도 센터에서는 새 메시지 알림을 봅니다. 토글로 목록을 필터링하지 마세요.

---

## 1. 알림 목록 (7.2 기본 화면)

```
GET /api/v1/notifications?category=CHAT&cursor=41&size=20
```

| 쿼리 | 필수 | 설명 |
|---|---|---|
| `category` | X | 상단 필터 칩. `MATCHING` / `CHAT` / `SYSTEM`. **"전체" 칩은 파라미터를 생략**합니다 |
| `cursor` | X | 이전 응답의 `nextCursor`. 생략 시 첫 페이지 |
| `size` | X | 기본 20, 최대 100 (초과 시 100으로 잘립니다) |

```json
{ "success": true, "data": {
  "notifications": [
    {
      "id": 2,
      "type": "CHAT_MESSAGE",
      "category": "CHAT",
      "title": "산책러버님의 새 메시지",
      "body": "주말에 시간 괜찮으세요?",
      "targetId": 22,                        // type이 정하는 대상 ID (여기선 채팅방)
      "readAt": null,                        // null이면 안읽음
      "createdAt": "2026-08-11 21:12:07"
    },
    {
      "id": 1,
      "type": "MATCH_RESULT",
      "category": "MATCHING",
      "title": "이번 주 매칭 결과가 나왔어요",
      "body": "나와 답변이 비슷한 사람들을 찾았어요. 지금 확인해 보세요.",
      "targetId": 11,
      "readAt": null,
      "createdAt": "2026-08-11 21:12:07"
    }
  ],
  "nextCursor": null                         // null이면 마지막 페이지
}, "error": null }
```

- **최신순**입니다. `id`가 곧 시간 순서라 정렬 키가 하나입니다.
- **안읽음 = `readAt === null`**. 별도 `read` 불리언은 없습니다. 화면은 안읽음이면 카드 배경 `Background/Normal/Normal`, 읽음이면 `Alternative`로 그립니다.
- **최근 30일만 조회됩니다.** 그보다 오래된 알림은 서버가 지웁니다(보관 기간).
- `body`는 `null`일 수 있습니다(제목만 있는 알림).
- 페이징: `nextCursor`를 다음 요청 `cursor`에 그대로 넣습니다. 마지막 페이지를 정확히 채운 경우에도 커서가 오므로, 다음 요청이 빈 배열 + `nextCursor: null`을 받고 끝납니다.

## 2. 미읽음 수 (홈 헤더 벨 배지)

```
GET /api/v1/notifications/unread-count
```
```json
{ "success": true, "data": { "count": 3 }, "error": null }
```
- 목록과 **같은 창(최근 30일)** 의 안읽은 알림 수입니다.
- 홈 진입·앱 포그라운드 복귀 시 호출하세요. 실시간 푸시는 아직 없습니다(폴링/재조회).

## 3. 개별 읽음

```
PUT /api/v1/notifications/{id}/read
```
```json
{ "success": true, "data": null, "error": null }
```
- **멱등**입니다. 이미 읽은 알림에 다시 요청해도 성공하며, 처음 읽은 시각은 덮이지 않습니다.
- 남의 알림 id를 넣으면 `0004`(404)입니다 — 존재 여부를 알려주지 않기 위해 403과 구분하지 않습니다.
- 카드를 탭할 때 이 호출과 화면 이동을 같이 하세요. 응답을 기다리지 않고 낙관적으로 회색 처리해도 됩니다(실패해도 다음 조회에서 원복).

## 4. 모두 읽음 (우상단 버튼)

```
PUT /api/v1/notifications/read-all
```
```json
{ "success": true, "data": { "readCount": 3 }, "error": null }
```
- `readCount`는 **이번 호출로 읽음이 된 건수**입니다. 이미 다 읽었으면 `0`이며 성공입니다.
- 호출 후 목록을 재조회하거나, 로컬에서 전체를 읽음 처리하세요.

## 5. 알림 삭제

```
DELETE /api/v1/notifications/{id}            // 개별 (스와이프)
DELETE /api/v1/notifications?category=CHAT   // 전체 (category 생략 시 전부)
```
```json
{ "success": true, "data": { "deletedCount": 1 }, "error": null }
```

- 두 API 응답 모양이 같습니다. **개별 삭제의 `deletedCount`는 항상 1**이고(없으면 404), 전체 삭제는 지운 건수입니다.
- **전체 삭제는 화면에 보이던 것만 지웁니다.** 보관 창(30일) 밖은 대상이 아니라 `deletedCount`가 목록에 보이던 수와 일치합니다.
- `category`는 목록과 같은 필터 칩 규칙입니다 — **"전체" 칩은 파라미터를 생략**하세요.
- 지울 것이 없어도 성공하며 `deletedCount: 0`입니다.
- 지운 알림은 목록·미읽음 수에서 함께 빠집니다. **배지를 따로 갱신하지 않아도 됩니다.**
- 사용자에게는 **되돌릴 수 없습니다.** 확인 모달이 필요하면 FE에서 띄우세요.
- 이미 지운 알림에 다시 삭제·읽음을 요청하면 `0004`(404)입니다.

### 서버는 행을 지우지 않고 표시만 합니다

같은 사건을 두 번 알리지 않는 판단이 **알림 행이 있는지**로 이뤄집니다. 행을 진짜 지우면 스케줄러가 같은 대상을 다시 집어와 **알림과 푸시가 다시 나갑니다**(지운 지 1분 안에). 그래서 서버는 지운 표시만 남기고 30일 뒤 정리합니다. FE에서는 그냥 사라진 것으로 다루면 됩니다.

### `hiddenItemStore.ts` 우회를 걷어내세요

`ditto.hiddenNotificationIds` 로컬 숨김은 이 API로 대체됩니다. 로컬에만 있어서 다른 기기·재설치에서 숨긴 알림이 다시 보이던 문제가 사라집니다.

---

## 유형별 처리 (아이콘 · 탭 이동)

`type`으로 아이콘을 고르고, **탭하면 항목의 `deepLink`로 이동합니다**([[Frontend-DeepLink-Guide]], 서버 PR #244 배포 후). `deepLink`가 `null`이면 이동하지 않습니다. 아래 표의 "탭했을 때"는 화면 설명이고, 경로는 직접 만들지 마세요.

| `type` | `category` | `targetId` | 탭했을 때 |
|---|---|---|---|
| `MATCH_RESULT` | MATCHING | `quizSetId` | 매칭 결과 (1:1 주와 그룹 주 화면이 다릅니다. `deepLink`가 알맞은 쪽을 가리킵니다) |
| `GROUP_FORMED` | MATCHING | `chatRoomId` (그룹) | 그룹 채팅방. 직접 수락으로 성사될 때만 옵니다. 마감 자동 참여로 성사되면 오지 않고 `CHAT_ROOM_OPENED`만 옵니다(#397) |
| `REMATCH_MATCHED` | MATCHING | `chatRoomId` (재매칭) | 재매칭 채팅방 (금요일 개방 전이면 "금요일에 열려요" 상태) |
| `REVIEW_REQUEST` | MATCHING | `chatRoomId` (끝난 방) | 평가 화면 ([[Frontend-Review-Rematch-Guide]]) |
| `CHAT_MESSAGE` | CHAT | `chatRoomId` | 채팅방 |
| `CHAT_ENDING_SOON` | CHAT | `chatRoomId` | 채팅방 |
| `SYSTEM_NOTICE` | SYSTEM | `null` | 이동 없음 (현재 발송되지 않습니다 — 아래 참조) |

- **enum은 늘어납니다.** 모르는 `type`/`category`가 오면 기본 아이콘 + 이동 없음으로 폴백하세요(투표 알림 등이 추가될 예정).
- `targetId`는 `null`일 수 있습니다.
- **문구(`title`·`body`)는 서버가 만든 것을 그대로 쓰세요.** 발송 시점에 확정된 값이라 나중에 닉네임이 바뀌어도 그때의 사실을 유지합니다. FE에서 재조립하지 마세요.

### 새 메시지 알림은 방당 한 줄로 접힙니다

같은 방에서 메시지가 10번 와도 **안읽은 알림은 최신 한 줄**만 남습니다(화면 디자인과 동일). 접힐 때 서버는 행을 갱신하지 않고 **지우고 다시 넣으므로 `id`가 바뀝니다** — 로컬 캐시를 `id`로 병합하고 있다면 이전 행이 사라진 것으로 처리해야 합니다. 이미 읽은 알림은 접히지 않고 기록으로 남습니다.

---

## 화면 구현 노트 (FE 담당)

| 화면 요소 | 처리 |
|---|---|
| `오늘` / `지난 소식` 그룹 헤더 | `createdAt` 날짜로 FE 그룹핑 |
| `방금 전` · `15분 전` · `3시간 전` · `5일 전` | `createdAt` 기준 상대시간 계산 (지금 몇 시인지에 달려 있어 서버가 만들 수 없습니다) |
| `04.08.토` (오래된 알림) | FE 절대일자 포맷 |
| 안읽음/읽음 카드 배경 | `readAt === null` 판정 |
| `새로운 알림이 없어요` empty | `notifications: []` |
| 필터 칩 활성 상태 | FE 상태 (전체는 파라미터 미전송) |
| 벨 배지 갱신 시점 | FE — 진입·복귀 시 `unread-count` 재호출 |
| 무한 스크롤 | `nextCursor` |

## 실패 코드

| code | statusCode | 상황 |
|---|---|---|
| `0004` | 404 | 존재하지 않는 알림 / **남의 알림** |
| `0002` | 401 | 인증 실패 |
| `0003` | 403 | API Key 누락 등 |
| `0001` | 400 | `cursor`·`size`에 숫자가 아닌 값, `category`에 없는 값 |

## 아직 미지원 (로드맵)

- ~~푸시 발송(FCM)~~ — 붙었습니다. 디바이스 토큰 등록/해제와 payload 계약은 [[Frontend-Push-Guide]] 참고.
- **실시간 배지/알림 이벤트** — STOMP 개인 큐 미정. 현재는 재조회 방식입니다.
- **`SYSTEM_NOTICE`("ditto 버전이 업데이트됐어요!")** — 유형·`시스템` 칩은 준비됐지만 발송 주체(어드민 공지 화면)가 없어 당분간 시스템 탭은 비어 있습니다. 앱 버전 안내가 급하면 FE 상수로 처리하세요.
- **투표 알림**("투표 결과가 확정됐어요" / "만남 투표가 종료됐어요") — 서버에 만남 투표 기능 자체가 없습니다. 그 기능과 함께 유형이 추가됩니다.

## 참고

- 전체 스펙(Swagger UI): https://api.ditto.pics/docs — 태그 `Notification`
- 관련 이슈/PR: #136 · [PR #137](https://github.com/ditto-develop/ditto-server/pull/137) / 삭제: #200 · [PR #202](https://github.com/ditto-develop/ditto-server/pull/202)
- 설계 배경: 레포 `docs/domains/notification.md` · `docs/adr/0018-notification-center-append-and-read.md`
- 알림 토글·차단·탈퇴: [[Frontend-MyPage-Settings-Guide]] / 채팅: [[Frontend-Chat-Guide]] / 평가·재매칭: [[Frontend-Review-Rematch-Guide]]
