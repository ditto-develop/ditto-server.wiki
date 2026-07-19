# 채팅 API 연동 가이드 (프론트)

> ⚠️ 상태: REST(#103)·실시간(#105) 리뷰/머지 대기 중. 계약이 바뀔 수 있으니 머지 후 재확인하세요.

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
- 그룹 채팅은 아직 미지원.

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
    "roomType": "PERSONAL",
    "counterpartMemberId": 2,          // 상대 회원 ID (그룹이면 null)
    "lastMessage": {                   // 없으면 null
      "id": 30, "roomId": 1, "senderId": 2,
      "messageType": "TEXT", "content": "안녕하세요",
      "createdAt": "2026-07-20 12:00:00"
    },
    "unreadCount": 2,
    "createdAt": "2026-07-20 11:00:00"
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
  "messages": [ /* id DESC(최신 먼저) */ ],
  "nextCursor": 12                     // 더 없으면 null
}, "error": null }
```
- 최초 조회: `cursor` 생략. 위로 스크롤: 직전 응답의 `nextCursor`를 `cursor`로 전달.
- `size` 기본 30, 최대 100.
- 응답은 **최신 먼저(id 내림차순)** — 화면에는 역순으로 쌓으세요.

### 3) 읽음 처리
```
POST /api/v1/chat/rooms/{roomId}/read
{ "lastReadMessageId": 30 }
```
- 내 읽음 위치를 전진(단조 증가). 안읽음 수는 목록 API의 `unreadCount`에 반영.

---

## 실시간 — STOMP over WebSocket

- 엔드포인트: `wss://api.ditto.pics/ws` (STOMP, SockJS 아님)
- **인증은 STOMP `CONNECT` 프레임 헤더**로 전달 (브라우저 WebSocket 핸드셰이크엔 커스텀 헤더를 못 싣기 때문):
  - `X-API-Key: <키>`
  - `Authorization: Bearer <accessToken>`
- 구독: `SUBSCRIBE /sub/chat/rooms/{roomId}` — **본인이 속한 방만** 구독 가능(아니면 거부)
- 전송: `SEND /pub/chat/rooms/{roomId}` body `{ "content": "..." }`
- 수신 payload = 위 메시지 객체(`ChatMessageResponse`)와 동일 형태
- heartbeat 10s/10s 자동. 내용은 trim 후 공백 불가·최대 1000자.

### 예시 (@stomp/stompjs)
```js
import { Client } from '@stomp/stompjs';

const client = new Client({
  brokerURL: 'wss://api.ditto.pics/ws',
  connectHeaders: {
    'X-API-Key': API_KEY,
    Authorization: `Bearer ${accessToken}`,
  },
  reconnectDelay: 2000,          // 지터 백오프 권장
  heartbeatIncoming: 10000,
  heartbeatOutgoing: 10000,
});

client.onConnect = () => {
  client.subscribe(`/sub/chat/rooms/${roomId}`, (frame) => {
    const message = JSON.parse(frame.body);   // { id, senderId, content, createdAt, ... }
    // 화면에 append + 필요 시 read 처리
  });
};

// 메시지 보내기
client.publish({
  destination: `/pub/chat/rooms/${roomId}`,
  body: JSON.stringify({ content }),
});

client.activate();
```

### 재연결 & 리줌 (필수 구현)
- 서버는 현재 **단일 인스턴스**라 배포/네트워크 시 소켓이 끊길 수 있다. 클라는 **지터 백오프로 자동 재연결**할 것.
- 재연결 직후 **REST로 "마지막 수신 메시지 id 이후"를 재조회**해 공백을 메운다(리줌). 메시지는 DB에 영속되므로 **유실이 아니라 잠깐의 공백**이다.
- 대량 동시 재연결(썬더링 허드)을 피하려면 재연결 지연에 랜덤 지터를 꼭 넣을 것.

---

## 에러 코드 (채팅)

| code | HTTP | 의미 |
|------|------|------|
| `7001` | 404 | 존재하지 않는 채팅방 |
| `7002` | 403 | 채팅방에 참여한 회원이 아님(조회·구독·전송 모두) |
| `0001` | 400 | 잘못된 요청(빈 내용 / 1000자 초과 등) |
| `0002` | 401 | 인증 실패(API Key/JWT) |
| `0003` | 403 | 권한 없음 |

## 아직 미지원 (로드맵)
- 그룹 채팅 실시간, 타이핑 표시, 읽음 실시간 이벤트(현재 읽음은 REST만)
- 이미지 메시지 업로드(타입 `IMAGE`는 예약만)
- 스케일아웃 시 외부 브로커 전환 — 클라 계약은 동일 유지 예정
