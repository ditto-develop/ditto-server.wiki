# IMP-1 퀴즈 기록 · 대화방 답변 비교 — 개발 상세 (FE / BE)

> 상태: **설계 확정 전 초안** (2026-11-02). 기획서(IMP-1)와 리뷰 결정을 합쳐 개발 단위로 쪼갰다.
> API 경로·필드는 BE 제안이며 구현 PR에서 바뀔 수 있다. 바뀌면 이 문서를 고친다.
> 채팅 공통(인증·응답 래핑·STOMP 연결)은 [[Frontend-Chat-Guide]], 투표 배너는 [[Frontend-Vote-Guide]]를 볼 것.

## 0. 기획서 대비 바뀐 것 (리뷰 결정)

| # | 결정 | 기획서에 주는 영향 |
|---|---|---|
| 1 | **재매칭 방은 원래 그룹 퀴즈 기준으로 1:1 비교를 보여 준다** | CH-01·02를 재매칭 방에도 적용. 퀴즈는 `rematch.quiz_set_id`(그 주 그룹 퀴즈) |
| 2 | **그룹 "개인 답 비공개"는 완전하지 않아도 된다.** 소수 인원에서 유추되는 건 허용 | CH-04 원칙 문구를 "이름과 답을 직접 연결해 보여 주지 않는다"로 수정 |
| 3 | **답변 비교는 방이 생긴 뒤부터 채팅이 끝나기 전까지만 보인다.** 목요일 매칭데이(방 생성)부터 노출 | CH-01·02·03·04의 "대화 종료 후 열람 가능" → **종료 후 미노출**로 수정 |
| 4 | **그룹 통계는 방에 참여한 사람(수락자) 중 나가지 않은 사람 기준**, 실시간 | 늦게 수락한 멤버는 들어온 시점부터 분포에 포함 |
| 5 | **힌트는 서버가 만드는 메시지라 안 읽음 수와 푸시에서 뺀다.** 사용자가 보내는 질문 카드는 채팅과 동일 | D-6 "생성 시" → **채팅이 열리는 순간 1회**로 수정. 같은 순간 '채팅방 오픈' 푸시가 이미 나간다 |
| 6 | **채팅 열리기 전 말 걸기 버튼은 딤드 + 열리는 시각 안내** (예: "금요일 0시부터 보낼 수 있어요") | CH-02·04 버튼 상태 추가 |
| 7 | **그룹 배너 '반반 M'의 M = 만장일치가 아닌 문항 수** (`문항 수 − N`) | CH-03 배너 정의 추가. CH-04 '반반 갈린 질문'(인원 차 최소, 최대 3개)과는 다른 숫자 |
| 8 | **'겹친 사람' 기준 = 문항 수 × 2/3 올림** (12문항 8개, 10문항 7개, 15문항 10개). 문구 숫자도 따라 바뀜 | QH-03 '나와 8개 이상' → '나와 {기준}개 이상' |

방 상태별 정리:

| 방 상태 | 언제 | 배너·비교 화면 | 힌트 | 질문 카드 전송 |
|---|---|---|---|---|
| `SCHEDULED` | 목 매칭 성사 ~ 금 00:00 (재매칭은 다음 금요일까지) | 보임 | 아직 없음 | 버튼 딤드 + "{열리는 시각}부터 보낼 수 있어요" |
| `ACTIVE` | 금 00:00 ~ 월 00:00 | 보임 | 열리는 순간 1회 생성 | 가능 |
| `ENDED` | 종료 후 | **안 보임** | 메시지로 남아 있음 | 불가 |

---

## 1. 공통 규칙

| 항목 | 규칙 |
|---|---|
| 기준 시간 | 모든 기간 판단은 서버 시각(KST, `ServerTimeProvider`). FE는 기기 시계로 기간을 판단하지 않고 서버가 준 상태 값을 쓴다 |
| "참여" | 해당 퀴즈 세트를 **끝까지 제출(`quiz_progress` COMPLETED)** 한 사람. 중간에 멈춘 사람은 기록·통계 모두 제외 |
| 통계 모집단 | 마감 시점 완주자, **어드민 계정 제외** |
| 문항 수 | 서버는 12개를 강제하지 않는다. 화면 문구의 "12개"는 **그 주 문항 수**로 그린다 |
| 비율 | 정수 %, 두 선택지 합 100이 되도록 보정 (최대 잉여법) |
| 소수 의견 | `선택 수 × 5 ≤ 참여자 수` (반올림한 % 아님) **그리고** 그 트랙 참여자 20명 이상. 정확히 50:50은 해당 없음 |
| 문항 문구 | 문구는 최신 값, 숫자는 스냅샷 값. 단, 이미 보낸 힌트·질문 카드는 **보낸 시점 값으로 고정** |

---

## 2. BE

### BE-1 마감 스냅샷 (P0)

**언제**: 목요일 00:00 배치(`@Scheduled`, 마감 직후, `MatchingScheduler` 00:01보다 앞). 세트당 1회, 이미 있으면 건너뜀(멱등).
조회 시 스냅샷이 없으면(배치 실패·서버 재시작) 그 자리에서 계산해 저장한다. 동시 생성은 유니크 키로 막고 진 쪽은 다시 읽는다.

**테이블 (신규 3개)**

| 테이블 | 컬럼 | 키 |
|---|---|---|
| `quiz_set_stat` | quiz_set_id, participant_count, overlap_threshold, created_at | UK(quiz_set_id) |
| `quiz_choice_stat` | quiz_set_id, quiz_id, choice_id, select_count, percent | UK(quiz_set_id, choice_id) |
| `quiz_member_stat` | quiz_set_id, member_id, minority_count, overlap_count | UK(quiz_set_id, member_id) |

- `percent`는 합 100 보정 뒤 값으로 저장한다. 화면마다 다시 계산하면 반올림이 갈린다.
- `overlap_threshold` = `ceil(문항 수 × 2 / 3)`. 스냅샷 시점 문항 수로 계산해 저장한다(이후 문항이 바뀌어도 고정).
- `overlap_count`: 같은 세트(=같은 주·같은 트랙) 완주자 중 본인 제외, 같은 답이 `overlap_threshold`개 이상인 사람 수. 트랙당 300명 기준 약 4.5만 쌍 × 문항 수라 배치 안에서 충분하다.
- 어드민 통계: 마감된 세트는 스냅샷을 보여 준다(§7 "같은 소스"). 진행 중인 세트는 지금처럼 실시간 쿼리. **완주자만 세므로 기존 어드민 숫자보다 작아질 수 있다** — 어드민 화면에 기준 문구 추가.

### BE-2 퀴즈 기록 API (P0)

#### `GET /api/v1/quiz-history`

```jsonc
{
  "summary": {
    "participatedWeeks": 5,
    "answeredQuestions": 60,
    "minorityCount": 7            // 마감된 주만 합산
  },
  "currentWeek": {                // 이번 주 완주했을 때만. 아니면 null
    "quizSetId": 41,
    "resultOpen": false,          // 목 00:00 이후 true → 뱃지 '결과 공개'
    "resultOpensAt": "2026-11-05 00:00:00"
  },
  "weeks": [                      // 완주한 주만, 최신순. 이번 주 포함
    { "quizSetId": 41, "weekStartedOn": "2026-11-02", "matchingType": "ONE_TO_ONE",
      "title": "…", "minorityCount": null }   // 마감 전이면 null
  ]
}
```
- 이번 주 미참여 시 "참여하기" 노출 여부는 기존 `GET /api/v1/quiz-sets/current-week`로 판단한다.

#### `GET /api/v1/quiz-history/{quizSetId}`

```jsonc
{
  "quizSetId": 41, "title": "…", "matchingType": "GROUP", "weekStartedOn": "2026-11-02",
  "phase": "IN_PROGRESS",          // IN_PROGRESS | CLOSED
  "resultOpensAt": "2026-11-05 00:00:00",
  "participantCount": 52,          // IN_PROGRESS: 홈과 같은 값(표기 규칙은 FE 공통), CLOSED: 최종 참여자 수
  "answers": [
    { "quizId": 301, "order": 1, "question": "…",
      "choices": [ { "choiceId": 1, "content": "…", "percent": 62, "minority": false },
                   { "choiceId": 2, "content": "…", "percent": 38, "minority": false } ],
      "myChoiceId": 1 }
  ],
  "result": {                      // CLOSED일 때만. IN_PROGRESS 응답에는 키 자체가 없다
    "overlapThreshold": 8,         // 문구 '나와 {overlapThreshold}개 이상 답이 겹친 사람'
    "overlapCount": 14,
    "minorityCount": 2
  }
}
```
- `IN_PROGRESS`에서는 `choices[].percent`, `minority`, `result`를 **내려주지 않는다** (QA 포인트).
- 완주하지 않은 세트는 404(신규 코드, 번호는 PR에서 확정).

### BE-3 1:1 답변 비교 API (P0)

#### `GET /api/v1/chat/rooms/{roomId}/quiz-compare`

대상 방: `PERSONAL`, `REMATCH`. 퀴즈 세트는 `chat_room.source_type/source_id`로 찾는다 (`PERSONAL` → personal_match.quiz_set_id, `REMATCH` → rematch.quiz_set_id).

| 상황 | 응답 |
|---|---|
| 방 멤버가 아님 | 403 `7002` |
| 방이 `ENDED` | 409 `7004` → FE는 배너·아이콘 숨김 |
| 상대 탈퇴·차단 | 409 `7008` (신규, 비교 불가) → 배너·아이콘 숨김 |
| 그룹 방 | 400 (분포 API 사용) |

```jsonc
{
  "quizSetId": 41, "totalCount": 12, "sameCount": 7, "diffCount": 5,
  "highlightQuizId": 305,          // 같은 답 중 소수 의견, 내 선택 비율이 가장 낮은 1개. 없으면 null
  "canSendCard": true,             // 방이 ACTIVE일 때만 true (SCHEDULED는 false)
  "chatOpensAt": "2026-11-06 00:00:00",  // 방 개방 시각. SCHEDULED일 때 딤드 버튼 문구에 쓴다
  "items": [
    { "quizId": 301, "order": 1, "question": "…",
      "choices": [ { "choiceId": 1, "content": "…", "percent": 62 }, { "choiceId": 2, "content": "…", "percent": 38 } ],
      "myChoiceId": 1, "peerChoiceId": 2, "same": false,
      "minority": false,           // 내 선택 기준
      "hintQuestion": "…",         // 문항별 '대화 힌트 질문'. 비어 있으면 null → FE 공통 문구
      "sent": false }              // 이 방에서 이미 카드로 보낸 문항
  ]
}
```
- 배너 숫자(`같은 답 N · 다른 답 M`)도 이 응답으로 그린다. 별도 API 없음.
- ADR 0020("상대의 문항별 선택 비공개")을 이 엔드포인트 한정으로 갱신하는 ADR을 같이 남긴다.

### BE-6 그룹 분포 API (P1)

#### `GET /api/v1/chat/rooms/{roomId}/quiz-distribution`

대상 방: `GROUP`. 접근 규칙은 BE-3과 같다 (`7002`/`7004`).
**집계 대상**: 그 방의 `chat_room_member` 중 나가지 않은 사람(=수락자). 요청마다 계산(최대 6명 × 문항 수라 캐시 불필요).

```jsonc
{
  "quizSetId": 42, "memberCount": 4, "totalCount": 12,
  "unanimousCount": 3,            // 배너 '다 같은 답 N'
  "splitCount": 9,                // 배너 '반반 M' = totalCount − unanimousCount
  "splitQuizIds": [303, 307, 310],  // 인원 차가 가장 작은 문항, 만장일치 제외, 최대 3개, 동률은 문항 순서
  "canSendCard": true,
  "chatOpensAt": "2026-11-06 00:00:00",
  "items": [
    { "quizId": 303, "order": 3, "question": "…",
      "choices": [ { "choiceId": 5, "content": "…", "count": 2 }, { "choiceId": 6, "content": "…", "count": 2 } ],
      "myChoiceId": 5, "unanimous": false, "hintQuestion": null, "sent": false }
  ]
}
```
- **멤버 ID·닉네임과 선택을 연결하는 필드는 넣지 않는다.** 아바타는 기존 방 멤버 API로 그린다.
- 3명 이하가 되면 "반반"은 인원 차 1명 문항이 된다. 위 정렬 규칙에서 자연히 나온다.

### BE-4 첫 대화 힌트 메시지 (P1)

**메시지 타입 신설**: `QUIZ_HINT`.

| 항목 | 규칙 |
|---|---|
| 생성 시점 | 방이 `ACTIVE`가 되는 순간 1회. ① `ChatRoomLifecycleScheduler.openDue` 직후 ② 방이 처음부터 `ACTIVE`로 만들어진 경우(주말 중 수락) 생성 커밋 직후 |
| 누락 복구 | 매 주기 "ACTIVE인데 힌트 없는 방"을 찾아 만든다 (평가 누락 복구와 같은 패턴). 방당 1개는 유니크 제약으로 보장 |
| 기준 멤버 | 1:1·재매칭: 두 사람. 그룹: 열리는 순간의 미이탈 멤버. 이후 합류자는 이미 있는 힌트를 본다 |
| 선정 규칙 | 1:1: ① 같은 답 중 스냅샷 비율 최저 ② 없으면 Q1 '갈렸어요'. 그룹: ① 만장일치 중 비율 최저 ② 없으면 인원 차 최소. 동률은 문항 순서 |
| content | 문장이 아니라 구조화 JSON(암호화 저장은 그대로): `{"quizId":301,"kind":"SAME","question":"…","answer":"…","hintQuestion":"…"}` — `kind`: `SAME`·`DIFFERENT`·`UNANIMOUS`·`SPLIT`. 문구 조립은 FE |
| 보낸 사람 | 없음. **`chat_message.sender_id`를 NULL 허용으로 바꾼다** (아래 영향 범위) |
| 안 읽음 | **세지 않는다.** 메시지별 `unreadCountAmong`은 SYSTEM처럼 0. 방 목록 안 읽음 수(`countByRoomIdAndIdGreaterThan`)는 지금 타입 구분 없이 세므로 `QUIZ_HINT`를 빼는 조건 추가 |
| 푸시·알림 센터 | **보내지 않는다.** 같은 순간 '채팅방 오픈' 알림(`ChatRoomOpenedNotifier`)이 나가므로 그걸로 충분 |
| 실시간 | 스케줄러에서 방 토픽으로 브로드캐스트 (STOMP 컨트롤러 밖에서 보내는 첫 경로) |

`sender_id` NULL 허용 영향 범위: `ChatMessage.senderId`, `ChatMessageResponse.senderId`, SYSTEM 메시지로 "누가 끝냈나" 판별하는 곳. 힌트는 알림을 안 보내므로 `ChatMessageNotifier`는 영향 없음. FE도 `senderId: number | null` 처리 필요.

### BE-5 질문 카드 메시지 (P1)

**메시지 타입 신설**: `QUIZ_CARD`. 기존 STOMP 전송 프레임에 카드를 함께 싣는다 — 카드와 한마디의 순서를 서버가 보장하기 위해서다.

```jsonc
// SEND /app/chat/rooms/{roomId}  (기존 목적지)
{ "messageType": "QUIZ_CARD", "quizId": 301, "content": "이거 진짜 궁금했어요" }  // content 선택(빈 문자열 허용)
```

| 항목 | 규칙 |
|---|---|
| 처리 | 한 트랜잭션에서 카드 저장 → `content`가 있으면 TEXT 저장 → 둘 다 브로드캐스트 |
| 카드 내용 | **서버가 만든다**(클라이언트 값 안 믿음). 1:1: `{"quizId","question","choices","senderChoiceId","peerChoiceId","hintQuestion"}` → FE가 보는 사람 기준으로 '나/상대' 표시. 그룹: `{"quizId","question","choices":[{"content","count"}],"hintQuestion"}` — 내 선택 미포함 |
| 중복 | `chat_quiz_card(room_id, quiz_id)` 유니크. 이미 보낸 문항이면 **카드는 버리고 한마디만 저장**, 보낸 사람에게 `7007`(신규, "이미 올라온 질문이에요") 오류 이벤트 |
| 방 상태 | `ACTIVE`만 (기존 `validateActiveMember`) |
| 문항 검증 | 그 방의 퀴즈 세트 문항인지 확인 |
| 안 읽음·푸시 | 일반 메시지와 동일. 푸시 문구: "{닉네임}님이 질문을 보냈어요" |

**같이 막는 구멍**: 클라이언트가 보낼 수 있는 타입을 `TEXT`·`IMAGE`·`QUIZ_CARD`로 제한한다. 지금은 `SYSTEM`을 직접 보낼 수 있다.

### BE-7 어드민 '대화 힌트 질문' (P1)

- `quiz.hint_question VARCHAR(200) NULL` 추가.
- 어드민 퀴즈 등록·일괄 수정 폼에 문항별 입력칸 1개 (선택 입력).
- 기획서 §7 "어드민 변경 없음" 문구는 삭제 요청.

### BE-8 기록 탭 뱃지 → **BE 작업 없음**

FE가 기기에 "마지막으로 본 결과 주"를 저장해 처리한다(FE-1). 서버는 BE-2의 `currentWeek.resultOpen`만 준다.

### DB 마이그레이션 (머지 전 수동 실행)

| 파일 | 내용 |
|---|---|
| `V…__quiz_stat_snapshot.sql` | BE-1 테이블 3개 |
| `V…__quiz_hint_question.sql` | `quiz.hint_question` |
| `V…__chat_message_sender_nullable.sql` | `chat_message.sender_id` NULL 허용 |
| `V…__chat_quiz_card.sql` | `chat_quiz_card` (UK room_id, quiz_id) + 힌트 방당 1개 보장용 키 |

### BE 공수

| 묶음 | 항목 | 일 |
|---|---|---|
| P0 | BE-1 스냅샷(겹친 사람 수 포함) · BE-2 기록 API · BE-3 1:1 비교 | 4.5 |
| P1 | BE-4 힌트(sender NULL 전환·복구 포함) · BE-5 질문 카드 · BE-6 그룹 분포 · BE-7 어드민 | 4.5 |
| 합계 | | **약 9일** |

---

## 3. FE

### FE-0 공통 (P0)

- `ChatMessageType`에 `QUIZ_HINT`·`QUIZ_CARD` 추가, `senderId: number | null`.
- 방 목록 미리보기(`messagePreview.ts`): 힌트 → "첫 대화 힌트가 도착했어요", 카드 → "질문을 보냈어요". (힌트는 안 읽음 숫자는 안 올리지만 마지막 메시지 미리보기에는 보인다)
- 연속 메시지 묶음·프로필 표시 로직이 `senderId === null`에서 깨지지 않게 처리.
- 재매칭 방은 1:1 컴포넌트를 그대로 쓴다.

### FE-1 '기록' 탭 + QH-01 (P0)

- `MainBottomNav` 4탭: 홈 · 기록 · 대화방 · 프로필. 경로 `/history`(안).
- QH-01은 `GET /quiz-history` 하나로 그린다. 이번 주 미참여 + 기간 중이면 `current-week` API로 참여하기 버튼.
- **탭 뱃지(기기 저장)**: `currentWeek?.resultOpen === true` 이고 저장된 `quizHistory.seenResultWeek`가 그 주가 아니면 빨간 점. 이번 주 QH-03 진입 시 저장. 알림 벨 seen 처리(`bellSeen`)와 같은 방식.

### FE-2 주차 상세 QH-02 / QH-03 (P0)

- `phase`로 분기. 기기 시계로 판단하지 않는다.
- QH-02 남은 시간 카운트다운이 0이 되면 재조회해 QH-03으로 전환.
- 참여자 수 표기('50명+')는 홈과 같은 함수 재사용.
- 소수 의견 뱃지는 `choices[].minority`를 그대로 쓴다 (20명 기준은 서버가 이미 반영).

### FE-3 1:1 방 배너 · 헤더 아이콘 · 힌트 렌더 (P0)

- 방 진입 시 `GET /quiz-compare` 호출. 성공하면 상단 배너 + 헤더 ⋮ 왼쪽 문서 아이콘.
- `7004`·`7008` 또는 방 상태 `ENDED`면 배너·아이콘 숨김. 방이 진행 중 종료 이벤트를 받으면 즉시 숨김.
- `QUIZ_HINT` 메시지: 가운데 정렬 카드형. `kind`별 문구는 기획서 CH-01 문구, `hintQuestion`이 null이면 "왜 이 답을 골랐는지 서로 이야기해보세요."
- 힌트는 안 읽음·푸시 대상이 아니다. 읽음 커서는 다른 메시지처럼 지나가면 된다.

### FE-4 우리의 답변 CH-02 (P1)

- `/quiz-compare` 응답 하나로 그린다. 같은 답·다른 답 분리, `highlightQuizId` 강조.
- 말 걸기 버튼 3상태:
  - `canSendCard && !sent` → 활성
  - `sent` → '보냄' 비활성
  - `!canSendCard`(채팅 열리기 전) → **딤드 + 버튼 안 문구 "{chatOpensAt}부터 보낼 수 있어요"**. 이번 주 금요일이면 "금요일 0시부터 보낼 수 있어요", 그 뒤 주(재매칭)면 "11월 13일(금) 0시부터 보낼 수 있어요". 말풍선 아이콘 버튼은 딤드만 하고 탭하면 같은 문구 토스트
- 누르면 방으로 돌아가 FE-7 담기 상태.

### FE-7 입력창 '질문 담기' (P1, 1:1·그룹 공통)

- 담기 상태는 방 화면 로컬 상태. 나가면 비움(임시저장 없음), 새 질문 누르면 교체.
- 미리보기 + X, placeholder '한마디 덧붙여 보세요 (선택)', 텍스트 없이도 전송 가능.
- 전송은 **프레임 1개**(`messageType: QUIZ_CARD, quizId, content`). 카드·한마디 순서는 서버가 보장.
- `7007` 수신 시 토스트 '이미 올라온 질문이에요'. 한마디는 서버가 이미 저장했으므로 재전송하지 않는다.
- `QUIZ_CARD` 렌더: 1:1은 `senderChoiceId`/`peerChoiceId`를 보는 사람 기준으로 '나/상대'로 바꿔 그린다. 같은 답이면 '둘 다 {답}'.

### FE-5 그룹 방 헤더 아이콘 · 툴팁 · 상단 고정 (P1)

- 헤더 아이콘 상시 노출(`ENDED` 제외). 진입 시 `GET /quiz-distribution`.
- 첫 진입 툴팁: 기기 저장 `quizHistory.groupTooltipSeen`(유저 단위 1회). X 또는 아이콘 탭 시 저장.
- 상단 고정: 진행 중 투표(`VoteBanner`) > 답변 배너. 투표 종료·삭제 이벤트에 배너로 복귀.

### FE-6 우리 그룹의 답변 CH-04 (P1)

- `/quiz-distribution` 응답으로 그린다. 배너는 `unanimousCount`·`splitCount`, 상세의 '반반 갈린 질문' 칸은 `splitQuizIds`(최대 3개). 둘은 다른 숫자다.
- 질문 올리기 버튼 상태는 FE-4와 같다(딤드 + `chatOpensAt` 문구).
- 담긴 미리보기에는 내 선택(✓) 표시, 전송 카드에는 없음(서버가 안 넣는다).
- 멤버 이탈 SYSTEM 이벤트(`MEMBER_LEFT`) 수신 시 재조회 (실시간 반영).

### FE 공수 (대략)

| 묶음 | 항목 | 일 |
|---|---|---|
| P0 | FE-0 · FE-1 · FE-2 · FE-3 | 4~5 |
| P1 | FE-4 · FE-7 · FE-5 · FE-6 | 5~6 |

> FE 공수는 BE 쪽 추정이다. FE 담당이 고쳐 주세요.

---

## 4. 남은 확인 (기획)

1. **기획서 문구 수정**: 대화 종료 후 행 4곳, D-6 생성 시점, §7 "어드민 변경 없음", 성공 지표 계측(카드 전송 수·기록 방문 이벤트) 추가.

## 5. QA 추가 포인트 (기획서 §10 외)

- 목 00:00 직후 방 생성 → 배너 보임, 카드 버튼 딤드+개방 시각 문구, 힌트 없음 → 금 00:00 힌트 생성, 힌트로 안 읽음·푸시 안 생김
- 주말 중 수락으로 처음부터 `ACTIVE`인 방에도 힌트 1개
- 그룹 늦은 수락자 합류 → 분포 인원 증가, 힌트는 그대로
- 종료 직후 배너·아이콘 사라짐, 비교 API 409
- 재매칭 방 → 그룹 퀴즈 기준 1:1 비교
- 클라이언트가 `SYSTEM`·`QUIZ_HINT` 타입으로 보내면 거부
