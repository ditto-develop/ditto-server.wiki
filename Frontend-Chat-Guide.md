# 채팅 API 연동 가이드 (프론트)

> ⚠️ 상태: REST(#103)·실시간(#105) 리뷰 반영 중. 머지 후 최종 확인하세요.

## 공통

- Base URL: `https://api.ditto.pics`
- 인증 헤더 (모든 `/api/**`): `X-API-Key: <키>` + `Authorization: Bearer <accessToken>`
- 응답 래핑: **HTTP는 항상 200**. 성공/실패는 `success`로 구분.
  ```json
  { "success": true, "data": { }, "error": null }
  { "success": false, "data": null, "error": { "statusCode": 403, "code": "7002", "message": "..." } }
  ```

## 방 생성 시점

- 방은 **1:1 매칭 수락(ACCEPT) 시 서버가 자동 생성**한다. 클라가 방을 만들지 않는다.
- 그룹 채팅은 아직 미지원(응답 구조는 그룹까지 대비해 설계됨).

---

## REST — 조회

### 1) 내 채팅방 목록
```
GET /api/v1/chat/rooms
```
```json
{ "success": true, "data": [
  {
    "roomId": 1,
    "sourceType": "PERSONAL",              // 원본 유형 (PERSONAL, GROUP)
    "counterpartMemberIds": [2],           // 나를 제외한 참여 회원 (1:1이면 1명, 그룹이면 여러 명)
    "lastMessage": {                       // 없으면 null
      "id": 30, "roomId": 1, "senderId": 2,
      "messageType": "TEXT", "content": "안녕하세요",
      "imageUrl": null,                    // IMAGE면 열람용 URL, 아니면 null
      "createdAt": "2026-07-25 12:00:00"
    },
    "unreadCount": 2,
    "createdAt": "2026-07-25 11:00:00"
  }
], "error": null }
```
- 최근 대화순 정렬.

### 2) 과거 메시지 (커서 페이징 · 위로 스크롤)
```
GET /api/v1/chat/rooms/{roomId}/messages?cursor={messageId}&size=30
```
```json
{ "success": true, "data": {
  "messages": [ /* id DESC(최신 먼저), 각 항목은 아래 메시지 객체 */ ],
  "nextCursor": 12                         // 더 없으면 null
}, "error": null }
```
- 최초 조회: `cursor` 생략. 위로 스크롤: 직전 응답의 `nextCursor`를 `cursor`로 전달.
- `size` 기본 30, 최대 100. 응답은 **최신 먼저** — 화면에는 역순으로 쌓으세요.

**메시지 객체**
```json
{ "id": 30, "roomId": 1, "senderId": 2, "messageType": "TEXT|IMAGE|SYSTEM",
  "content": "본문 또는 IMAGE의 S3 key", "imageUrl": "IMAGE 열람 URL 또는 null",
  "createdAt": "2026-07-25 12:00:00" }
```
- IMAGE 메시지는 `content`에 S3 key가, `imageUrl`에 **열람용 presigned URL**이 채워져 옵니다. 표시는 `imageUrl` 사용.

### 3) 읽음 처리
```
POST /api/v1/chat/rooms/{roomId}/read
{ "lastReadMessageId": 30 }
```

### 4) 이미지 업로드 URL 발급
```
POST /api/v1/chat/rooms/{roomId}/image-upload-urls
{ "files": [ { "contentType": "image/jpeg", "contentLength": 20480 } ] }
```
```json
{ "success": true, "data": {
  "uploads": [ { "objectKey": "chat/2/uuid", "uploadUrl": "https://...presigned-put..." } ]
}, "error": null }
```
- 방 멤버만 발급. `image/*`만 허용, 최대 10MB, 한 번에 최대 10장.

---

## 이미지 전송 흐름 (3단계)

```
1) [REST] 업로드 URL 발급  → objectKey, uploadUrl 수신
2) [클라→S3] uploadUrl 로 이미지 바이트 직접 PUT (요청한 contentType/Length 그대로)
3) [STOMP] 메시지 전송: { "content": objectKey, "messageType": "IMAGE" }
```
- 이미지 바이트는 **서버/WebSocket을 통과하지 않습니다**(클라↔S3 직접). STOMP엔 작은 IMAGE 메시지만.

---

## 실시간 — STOMP over WebSocket

- 엔드포인트: `wss://api.ditto.pics/ws` (STOMP, SockJS 아님)
- **인증은 STOMP `CONNECT` 프레임 헤더**로 (핸드셰이크엔 커스텀 헤더 불가):
  - `X-API-Key: <키>`, `Authorization: Bearer <accessToken>`
- 구독: `SUBSCRIBE /sub/chat/rooms/{roomId}` — **본인이 속한 방만**
- 전송: `SEND /pub/chat/rooms/{roomId}` body `{ "content": "...", "messageType": "TEXT" }`
  - ⚠️ 전송은 **반드시 `/pub` 목적지로**. `/sub`로 직접 SEND하면 서버가 거부합니다(위조 주입 차단).
  - TEXT: content=본문(공백 불가·최대 1000자) / IMAGE: content=업로드한 objectKey
- 수신 payload = 위 **메시지 객체**와 동일(IMAGE면 `imageUrl` 포함)
- heartbeat 10s/10s 자동.

### 예시 (@stomp/stompjs)
```js
import { Client } from '@stomp/stompjs';

const client = new Client({
  brokerURL: 'wss://api.ditto.pics/ws',
  connectHeaders: { 'X-API-Key': API_KEY, Authorization: `Bearer ${accessToken}` },
  reconnectDelay: 2000,          // 지터 백오프 권장
  heartbeatIncoming: 10000, heartbeatOutgoing: 10000,
});
client.onConnect = () => {
  client.subscribe(`/sub/chat/rooms/${roomId}`, (frame) => {
    const message = JSON.parse(frame.body);  // { id, senderId, content, imageUrl, ... }
  });
};
// 텍스트
client.publish({ destination: `/pub/chat/rooms/${roomId}`,
  body: JSON.stringify({ content, messageType: 'TEXT' }) });
// 이미지 (업로드 URL 발급 → S3 PUT 후)
client.publish({ destination: `/pub/chat/rooms/${roomId}`,
  body: JSON.stringify({ content: objectKey, messageType: 'IMAGE' }) });

client.activate();
```

### 재연결 & 리줌 (필수 구현)
- 서버는 현재 **단일 인스턴스**라 배포/네트워크 시 소켓이 끊길 수 있다. **지터 백오프로 자동 재연결**할 것.
- 재연결 직후 **REST로 "마지막 수신 id 이후"를 재조회**해 공백을 메운다(리줌). 메시지는 DB 영속이라 유실이 아니라 잠깐의 공백.

---

## 에러 코드 (채팅)

| code | HTTP | 의미 |
|------|------|------|
| `7001` | 404 | 존재하지 않는 채팅방 |
| `7002` | 403 | 채팅방에 참여한 회원이 아님(조회·구독·전송) |
| `7003` | 400 | 유효하지 않은 채팅 이미지(내가 업로드한 key가 아님) |
| `0001` | 400 | 잘못된 요청(빈 내용 / 1000자 초과 / 이미지 아님 등) |
| `0002` | 401 | 인증 실패 |
| `0003` | 403 | 권한 없음 (예: `/sub`로 직접 SEND) |

## 아직 미지원 (로드맵)
- 그룹 채팅 실시간, 타이핑 표시, 읽음 실시간 이벤트(현재 읽음은 REST만)
- 스케일아웃 시 외부 브로커 전환 — 클라 계약은 동일 유지 예정
