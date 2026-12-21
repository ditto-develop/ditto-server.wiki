# [IMP-3] BE 개발 요청서 · 비회원 웹 퀴즈 주간 공개

2026-12-21 · v1.0 리뷰용 초안

## 요청

직전 회차의 1:1 퀴즈 12문항과 선택지별 응답 비율을 월요일 00:00 KST부터 로그인 없는 브라우저에 제공해 주세요. FE는 해당 비율로 일치 확률을 계산합니다. 사용자의 웹 답변과 결과는 브라우저에서만 처리합니다.

| 우선순위 | 항목 | 현재 확인 상태 |
| --- | --- | --- |
| P0 | BE-1 월요일 공개용 스냅샷 | 기존 회차·정규 응답 기간·선택지 집계·회원 필터를 재사용하고, 공개 대상 필터와 월요일 게시만 추가 |
| P0 | BE-2 비회원 공개 조회 | 회원용 퀴즈 기록과 채팅방 통계가 있으나 비회원 웹 테스트 전용 조회는 main에서 확인되지 않음 |
| P0 | 테스트 선공개용 서버 플래그 | 기존 플래그 시스템에 새 키 추가 필요. `PUBLIC_WEB_QUIZ`는 제안 이름 |
| 조건부 | BE-3 출시 알림에 `source=play` | 공개 알림 신청 POST는 구현됨. DTO·저장 모델에 출처가 없음. Android 출시 후 신청 화면을 유지하기로 하면 진행 |

## 기존 BE 재사용 범위

- 회차 선택에는 `OperationWeek.minusWeeks(1)`, 기존 주차별 퀴즈셋 조회, `ONE_TO_ONE`, 정규 응답 기간을 재사용합니다. 문항과 선택지의 텍스트·순서를 가져오는 조회도 이미 있습니다. [운영 주 계산](https://github.com/ditto-develop/ditto-server/blob/923d3e63be1c8f8c0b3659e74498477a71efcde9/domain/src/main/kotlin/com/ditto/domain/system/OperationWeek.kt) · [퀴즈셋 저장소](https://github.com/ditto-develop/ditto-server/blob/923d3e63be1c8f8c0b3659e74498477a71efcde9/domain/src/main/kotlin/com/ditto/domain/quiz/repository/QuizSetRepository.kt)
- 운영 통계의 `countAnswersPerChoiceInWeek` 쿼리는 주차·매칭 유형·선택지별 카운트와 회원 필터를 지원합니다. 그 쿼리 패턴에 정규 기간 완주 및 추가 제외 계정 조건을 적용해 공개용 선택지 집계를 만드는 안을 권장합니다. 기존 쿼리 결과는 응답 중인 회원을 포함할 수 있어 그대로 쓰면 범위가 달라집니다. `MemberFilter`의 기본 관리자 제외는 재사용하고, 일반 `USER` 역할로 참여한 팀원·테스트 계정의 식별 기준은 운영에서 확인해 주세요. [선택지별 응답 조회](https://github.com/ditto-develop/ditto-server/blob/923d3e63be1c8f8c0b3659e74498477a71efcde9/domain/src/main/kotlin/com/ditto/domain/quiz/repository/querydsl/QuizAnswerRepositoryImpl.kt) · [기존 회원 필터](https://github.com/ditto-develop/ditto-server/blob/923d3e63be1c8f8c0b3659e74498477a71efcde9/domain/src/main/kotlin/com/ditto/domain/member/repository/querydsl/MemberFilter.kt)
- 기존 스냅샷의 트랜잭션·중복 방지와 기존 월요일 00:00 스케줄러의 KST·잠금 패턴을 재사용합니다. 공개 작업은 퀴즈 오픈 푸시와 독립적으로 재시도할 수 있어야 합니다. 기존 통계 계산기는 정수 %와 회원 간 일치 계산을 함께 수행하므로, 공개용에서는 필터를 통과한 선택 수로 정밀 비율만 만들면 됩니다. [기존 월요일 스케줄러](https://github.com/ditto-develop/ditto-server/blob/923d3e63be1c8f8c0b3659e74498477a71efcde9/api/src/main/kotlin/com/ditto/api/notification/scheduler/WeeklyNotificationScheduler.kt) · [기존 통계 계산기](https://github.com/ditto-develop/ditto-server/blob/923d3e63be1c8f8c0b3659e74498477a71efcde9/api/src/main/kotlin/com/ditto/api/quiz/stat/QuizStatCalculator.kt)
- 앱용 내부 통계와 별도로 공개 주차당 문항·선택지·비율 한 묶음을 고정합니다. 목요일 마감 이후 미리 준비하고 월요일 00:00부터 조회되게 하는 방식도 검토 가능합니다. 이 방식의 채택 여부는 ‘월요일 00:00 배치 실행’ 자체가 필수인지, ‘월요일 00:00 공개’가 요건인지 v1.0에서 확인한 뒤 결정합니다.

## BE-1 · 스냅샷 생성과 교체

1. `Asia/Seoul` 기준 월요일 00:00 공개 대상으로 직전 주의 `ONE_TO_ONE` 12문항을 선택합니다. 예를 들어 2026-12-28 00:00 KST는 12월 21~27일 회차의 공개 경계입니다. 12월 28일에 시작한 회차는 해당 주 내내 공개 대상으로 선택할 수 없어야 합니다.
2. 직전 회차의 정규 월~수 기간 내에 제출을 완료한 참여자만 포함합니다. 운영팀·테스트 계정과 목요일 이후 시크릿 매칭 늦은 참여는 제외합니다. 팀원 식별 기준과 `completedAt`이 비어 있는 과거 행의 처리 기준을 알려 주세요. 합의된 범위에서 각 선택지의 선택 비율을 계산합니다.
3. 문항·선택지 텍스트와 순서, 비율이 같은 버전의 데이터로 한 번에 공개되도록 고정합니다. 기존 통계 조회와 서버 시각 오버라이드가 공개 버전을 바꾸지 않게 합니다. 스케줄러 재실행이나 다중 인스턴스 실행 시에도 주차별 결과가 한 번만 공개되어야 합니다.
4. 최초 공개에는 검증된 직전 회차를 준비합니다. 유효 세트가 없는 휴회, 빈 집계, 허용 기준 미달, 12문항 불일치가 발생하면 v1.0 합의 전 기본안은 미게시입니다. 배치 실패는 재시도 가능하게 하고 공개 회차·게시 성공 여부를 운영에서 확인할 수 있게 해 주세요.

기존 목요일 스냅샷의 `isCompletedOnTime`은 완료 시각이 없는 과거 행과 더미를 허용하며, writer에 팀원 필터가 없습니다. 그 집계를 그대로 제공하면 대상 조건이 달라질 수 있어 공개 집계에서는 명시적인 자격 필터가 필요합니다. [기존 목요일 스케줄러](https://github.com/ditto-develop/ditto-server/blob/923d3e63be1c8f8c0b3659e74498477a71efcde9/api/src/main/kotlin/com/ditto/api/quiz/scheduler/QuizStatSnapshotScheduler.kt) · [기존 스냅샷 집계](https://github.com/ditto-develop/ditto-server/blob/923d3e63be1c8f8c0b3659e74498477a71efcde9/api/src/main/kotlin/com/ditto/api/quiz/stat/QuizStatSnapshotWriter.kt) · [기존 완료 시각 규칙](https://github.com/ditto-develop/ditto-server/blob/923d3e63be1c8f8c0b3659e74498477a71efcde9/domain/src/main/kotlin/com/ditto/domain/quiz/entity/QuizProgress.kt)

## BE-2 · 비회원 조회 계약 제안

- `GET /api/v1/web-quiz/current`는 제안 경로입니다. BE에서 최종 경로·표준 응답 스키마와 최소 예시를 제공해 주세요. 회원 토큰·세션 쿠키와 로그인 리다이렉트 없이 브라우저에서 읽을 수 있어야 합니다. 공용 클라이언트의 `X-API-Key` 필요 여부는 기존 비회원 API 정책에 맞춰 계약에 명시해 주세요.
- 표준 성공 응답의 `data`에는 순서가 보장된 문항 12개가 들어갑니다. 문항과 선택지는 안정적인 공개 식별자와 텍스트를 갖고, 선택지에 `ratio`를 제공합니다. 비율은 `0~1` 사이의 수를 제안합니다. 화면용 정수 %가 되기 전 정밀도와 합계 허용 오차를 문서화해 주세요.
- 응답 본문은 문항·선택지·비율만 제공합니다. 요일 안내는 서버 시간을 기준으로 하므로, 브라우저에서 기존 HTTP `Date` 헤더를 사용할 수 있는지 먼저 확인해 주세요. 사용이 가능하면 CORS에 `Date`만 노출하고, 불가능하면 비회원이 쓸 수 있는 서버 시각 전달 방식을 합의합니다. FE는 한 번 읽은 세트를 세션 종료까지 유지합니다.
- 상태는 정상 세트, 미게시, 일시 오류를 구분합니다. 예시 계약은 정상 `200` + 문항, 미게시 `200` + `data: null`, 일시 오류 `503` + 표준 오류입니다. 월요일 경계를 지난 신규 요청이 CDN의 지난 응답을 읽지 않도록 v1.0에는 `Cache-Control: no-store`를 제안합니다.
- 허용된 데이터는 공개 문항·선택지 및 집계 비율입니다. 회원 식별자·개인 응답·이메일·참여 인원·선택 인원이 응답에 포함되면 안 됩니다. 회차 ID 파라미터나 URL을 통해 비공개 회차를 조회할 수 없어야 합니다.
- 공개 기능 플래그는 기본 OFF로 등록합니다. FE 테스터도 정상적으로 확인할 수 있도록 API는 플래그 배포와 별개로 **현재 공개 가능 스냅샷만** 반환합니다. [서버 기능 플래그 키](https://github.com/ditto-develop/ditto-server/blob/923d3e63be1c8f8c0b3659e74498477a71efcde9/domain/src/main/kotlin/com/ditto/domain/system/entity/FeatureFlagKey.kt)

## BE-3 · Android 알림 신청을 유지하기로 결정한 경우

운영 홈은 Google Play로 연결 중이고 스토어에 디토 앱이 공개돼 있습니다. 출시 알림 CTA를 제거하는 안이면 이 요청은 닫아도 됩니다. 신청 기능이 별도 목적을 갖고 유지된다면 기존 `POST /api/v1/launch-notification-requests`에 웹 테스트 유입 출처 `source=play`를 추가하는 계약을 부탁드립니다.

- 기존 호출은 출처 없이도 성공하고 기존 이메일·플랫폼 중복 처리와 동의 증빙은 보존합니다. 반복 신청에서 출처를 최초 값으로 유지할지 최신 값으로 바꿀지 정의해 주세요.
- 공식 API 문서의 출처 필드, 허용 값, 기존 호출의 기본 처리, 중복 신청 예시를 같이 제공해 주세요. [기존 알림 신청 DTO](https://github.com/ditto-develop/ditto-server/blob/923d3e63be1c8f8c0b3659e74498477a71efcde9/api/src/main/kotlin/com/ditto/api/launchnotification/dto/CreateLaunchNotificationRequest.kt) · [Google Play](https://play.google.com/store/apps/details?id=pics.ditto.app&hl=ko)

## 수락 테스트 및 FE 전달물

- 동일 조건의 월~수 정규 완주자, 늦은 시크릿 완주자, 운영팀·테스트 계정, 미완주자를 준비하고 정규 유효 제출만 모든 선택지의 집계에 반영되는지 검증합니다.
- 월요일 00:00 KST 직전·정각·직후, 동시 실행·재실행, 최초 게시, 집계 실패·복구를 검증합니다. 어떤 요청에서도 진행 중인 회차 문항을 읽을 수 없어야 합니다.
- 로그인 토큰이 없는 운영 웹 Origin에서 정상 응답·빈 상태·재시도 가능한 오류를 확인합니다. 숫자 경계 `0`·`1`, 문항 및 선택지 순서, 비율 정밀도, 응답 헤더, 금지 필드 미포함도 계약 테스트에 포함합니다.
- FE 착수 시 **최종 경로·응답 예시 또는 OpenAPI·플래그 키·자격 필터 정의**를 전달해 주세요. 정상 응답과 미게시 응답 예시를 받으면 FE는 픽스처로 병행 작업할 수 있습니다. 연동 완료 시 운영 반영 브랜치 또는 PR과 최초 공개 스냅샷 확인 방법도 공유해 주세요.
