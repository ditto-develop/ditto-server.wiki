# 그룹 매칭 API 연동 가이드 (프론트)

> 상태: **머지 완료**(#174 · 이슈 #171).
> 인증 헤더·응답 래핑 등 공통 규약은 [[Frontend-Chat-Guide]]를 볼 것 — 이 문서는 그룹 매칭만 다룬다.

## 한눈에

그룹 매칭이 **선착순 방 배정에서 "미리 짜인 후보 그룹에 수락/거절"로 바뀌었다.**

- 목 05:00 배치가 후보 그룹(3~6명)을 미리 만든다. 사용자는 만들어진 그룹에 응답만 한다.
- **수락자가 3명이 되면 성사**되고, 금 00:00에 그룹 채팅방이 열린다.
- **수락·거절 모두 되돌릴 수 없다.** 시안의 "한 번 참여하기를 선택하면 취소할 수 없어요"가 그대로다.
- 한 그룹을 수락하면 같은 주의 **다른 후보는 자동 거절**된다. 한 주에 열리는 채팅방이 하나뿐이라서다.
- 서버는 후보 그룹을 **최대 3개** 점수 내림차순으로 내려주지만, 시안상 **화면은 첫 번째만 그린다.**
  거절하면 다음 후보를 추가 요청 없이 보여줄 수 있다.

### 없어진 API

| 구 | 신 |
|---|---|
| `POST /api/v1/matches/group/join` `{quizSetId}` | `POST /api/v1/matches/group/{groupMatchId}/accept` |
| `POST /api/v1/matches/group/decline` `{quizSetId}` | `POST /api/v1/matches/group/{groupMatchId}/decline` |

**퀴즈셋이 아니라 그룹 ID로 지정한다.** 후보가 여럿이라 어느 그룹에 응답하는지 서버가 알 수 없다.

`GET /api/v1/matches/1on1`은 **1:1 전용이다.** 이전에는 이 응답의 `matchingType`으로 그룹 화면을
분기했지만, 그 엔드포인트는 1:1 퀴즈셋만 찾으므로 `GROUP`이 나올 수 없었다(그래서 그룹 화면이
한 번도 뜨지 않았다). 그룹은 아래 전용 엔드포인트를 쓴다.

## REST

### 1) 후보 그룹 목록

```
GET /api/v1/matches/group
```

대상 퀴즈셋은 **서버가 정한다** — 내가 최근 완주한 그룹 퀴즈셋이다. 응답의 `quizSetId`로 확인한다.

```jsonc
{
  "quizSetId": 10,
  "groups": [                              // 그룹 점수 내림차순, 최대 3개
    {
      "groupMatchId": 5,                   // 수락·거절 요청에 쓴다
      "myStatus": "PENDING",               // PENDING | ACCEPTED
      "isFormed": false,                   // 성사 여부(3명 이상 수락)
      "averageMatchedQuestions": 8,        // 나와 각 구성원의 일치 문항 수 평균
      "totalQuestions": 12,
      "members": [                         // 나는 빠진다. 나와의 일치 수 내림차순
        {
          "userId": 2,
          "nickname": "댕이누나",
          "gender": "FEMALE",              // null 가능
          "age": 27,                       // null 가능
          "introduction": "느긋한 집순이",  // 소개노트 한 줄 소개, null 가능
          "location": "seoul",
          "profileImageUrl": "…",
          "matchRate": 66.7,               // 나와의 매칭 점수 (0~100)
          "scoreBreakdown": {
            "quizMatchRate": 66.7,
            "matchedQuestions": 8,         // 나와 이 사람의 일치 문항 수
            "totalQuestions": 12,
            "reasons": ["전체 12문항 중 8문항이 일치했어요"]
          }
        }
      ]
    }
  ]
}
```

- **`groups`가 빈 배열이면 매칭 실패 화면**이다. 참여한 그룹 퀴즈셋이 아예 없으면 `0004`(NOT_FOUND).
- **이미 거절한 그룹은 목록에 없다.** 자동 거절된 것도 마찬가지다.
- `members`는 **나를 제외한** 구성원이다. "댕이누나님 외 3명"은 `members[0].nickname`과
  `members.length`로 조립한다(총원은 나 포함 `members.length + 1`).

#### 점수 표시가 두 가지다 — 헷갈리지 말 것

| 화면 | 필드 |
|---|---|
| 그룹 카드 "12개중 **평균 8개** 일치" | `groups[].averageMatchedQuestions` / `totalQuestions` |
| 프로필 선택 목록 "12개중 8개 일치" | `members[].scoreBreakdown.matchedQuestions` / `totalQuestions` |

`averageMatchedQuestions`는 **나와 각 구성원의 일치 수 평균**이다(시안의 8·9·7 → 평균 8).
멤버 배지 문구("🌟 당신과 가장 비슷해요" 등)는 개인별 `matchedQuestions` 기준으로 FE가 정한다.

### 2) 수락

```
POST /api/v1/matches/group/{groupMatchId}/accept
```

요청 본문 없음.

```jsonc
{
  "groupMatchId": 5,
  "quizSetId": 10,
  "acceptedCount": 3,   // 지금까지 수락한 인원
  "isFormed": true      // 이번 수락으로 성사됐거나 이미 성사된 상태
}
```

- **성사 뒤에도 수락할 수 있다.** 정원이 4~6명인데 성사는 3명이라 4번째 이후 수락이 정상이다.
  이 경우 이미 열린 채팅방에 합류한다(`isFormed: true`, `acceptedCount`만 늘어남).
- 수락 직후 같은 주의 다른 후보는 자동 거절되므로, 목록을 다시 부르면 그 그룹들이 사라진다.

### 3) 거절

```
POST /api/v1/matches/group/{groupMatchId}/decline
```

요청 본문 없음, 응답 `data`는 `null`이다. 거절한 그룹은 목록에서 사라진다.

## 화면 상태 판단

`groups[0]`만으로 전부 갈린다. **`matchingStatus`의 `groupJoined`/`groupJoinPending`/`groupDeclined`는
쓰지 말 것** — "후보를 받았지만 아직 응답 안 함"을 표현하지 못해 초대가 없는 회원과 같은 응답이
나온다. 그 세 플래그는 FE 반영 후 서버에서 제거할 예정이다.

| 화면 | 조건 |
|---|---|
| 매칭 결과 (거절하기 / 참여하기) | `myStatus === "PENDING"` |
| 참여함 · 인원 대기 | `myStatus === "ACCEPTED" && !isFormed` |
| 매칭 완료 (채팅 대기) | `myStatus === "ACCEPTED" && isFormed` |
| 매칭 실패 | `groups.length === 0` |

## 에러 코드

| code | HTTP | 언제 | FE 처리 |
|---|---|---|---|
| `0004` | 404 | 없는 그룹 / 참여한 그룹 퀴즈셋 없음 | 매칭 실패 화면 |
| `0003` | 403 | **내가 후보가 아닌 그룹**에 응답 | 목록 재조회 |
| `5005` | 409 | 이미 수락한 초대 | 목록 재조회 후 상태 반영 |
| `5006` | 409 | 이미 거절한 초대(자동 거절 포함) | 목록 재조회 |

`5005`·`5006`은 **다른 탭·기기에서 먼저 응답했을 때** 나온다. 에러를 띄우기보다 목록을 다시 받아
화면을 맞추는 편이 자연스럽다.

## 주의할 점

- **정원과 성사 인원이 다르다.** 정원은 풀 크기에 따라 4~6명, 성사는 3명 이상이다.
  "N명 중 3명 이상 참여하면 대화를 나눌 수 있어요" 문구가 이 때문이다.
- **성별·나이 조건이 없다.** 1:1과 달리 이성 선호·나이차를 따지지 않아 동성·나이 차이 큰 구성원이
  같은 그룹에 들어온다. 성별·나이 미입력 회원도 후보가 되므로 `gender`·`age`가 `null`일 수 있다.
- **프로필 상세는 성사 후에만 열린다.** 같은 후보 그룹에 묶였더라도 양쪽이 수락하고 그룹이
  성사돼야 `GET /api/v1/users/{id}/profile`·`/ratings`·`/answers`가 허용된다. 후보 카드에 필요한 정보
  (닉네임·나이·성별·지역·한 줄 소개·일치 수)는 후보 목록 응답에 이미 다 들어 있다.
- **소개노트는 후보 단계에서도 열린다.** `GET /api/v1/users/{id}/intro-notes`가 성사 전 구성원에게
  미리보기 3문항을 내려준다(#173·#174). 자세한 규칙은 [[Frontend-Candidate-Profile-Guide]].
- **일정은 1:1과 같다.** 월~수 퀴즈 / 목 05:00 후보 생성 / 금 00:00 채팅 개방.
