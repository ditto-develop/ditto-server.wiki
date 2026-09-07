# 카카오 일반 앱 전환 — 로그인·회원가입 연동 가이드

> 상태: **리뷰 중** — [PR #162](https://github.com/ditto-develop/ditto-server/pull/162) (이슈 #161)
> 요약: 카카오가 주던 개인정보 5종이 **더 이상 오지 않습니다.** 회원가입에서 `gender`·`age`가 **필수**가 되고, 나머지는 새 API로 나중에 채웁니다.

## 왜 바뀌었나

카카오 로그인의 **개인정보 동의항목은 비즈 앱(사업자 정보 등록)이라야 신청할 수 있습니다.** 비즈 앱 전환이 불가해 일반 앱으로 가야 하고, 일반 앱이 기본 제공받는 건 닉네임·프로필 사진뿐입니다 — 이메일조차 비즈 앱이 필요합니다.

| 동의항목 | scope | 일반 앱 |
|---|---|---|
| 닉네임 / 프로필 사진 | `profile_nickname` / `profile_image` | ✅ 기본 제공 |
| 카카오계정(이메일) | `account_email` | ❌ 비즈 앱 |
| 이름 · 성별 · 연령대 · 생일 · 출생연도 · 전화번호 | `name`·`gender`·`age_range`·`birthday`·`birthyear`·`phone_number` | ❌ 비즈 앱 |

서버는 이제 `profile_nickname` 하나만 요청합니다. (설정되지 않은 동의항목을 scope로 넘기면 카카오가 **로그인 자체를 거부**하기 때문에, 이건 선택이 아니라 필수 변경이었습니다.)

---

## 1. `GET /api/v1/users/me` — prefill이 비어서 옵니다

로그인 직후 폼을 미리 채우는 용도로 쓰던 이 응답이, 이제 대부분 `null`입니다.

```json
{ "success": true, "data": {
  "email": null, "birthDate": null, "name": null, "phoneNumber": null, "gender": null
}, "error": null }
```

- **엔드포인트도 스키마도 그대로입니다.** 값만 비어서 옵니다 — 기존 prefill 로직은 살려두세요. 나중에 비즈 앱이 승인되면 코드 수정 없이 다시 채워집니다
- 폼 초기값을 `data.gender` 같은 값에 의존해 만들고 있었다면 빈 상태에서의 렌더를 한 번 확인해 주세요

## 2. `POST /api/v1/users` — `gender`·`age`가 필수가 됩니다 ⚠️

**계약 변경입니다.** 두 값이 없으면 이제 `0001`(400)로 거부합니다.

```jsonc
{
  "nickname": "철수123",
  "gender": "MALE",        // 필수 (MALE | FEMALE)
  "age": 27,               // 필수 (20~100)
  "interests": ["travel"], "location": "seoul", "job": "it-tech", "caricature": "m1",
  // 아래는 여전히 선택 — 일반 앱에서는 카카오가 주지 않습니다
  "name": null, "phoneNumber": null, "email": null, "birthDate": null, "introduction": null
}
```

- **왜 필수인가**: 매칭이 두 값을 하드 필터로 씁니다(성별 선호 + 나이차 10 이내). 값이 없으면 후보 풀 구성 단계에서 제외돼 **가입은 되는데 매칭 결과만 계속 비는** 상태가 됩니다. 조용히 실패하느니 입구에서 막는 쪽으로 정했습니다
- **FE는 이미 대응돼 있습니다** — `Step_2.tsx`가 성별·나이를 필수 검증하고 있어 정상 흐름에서는 달라지는 게 없습니다. 다만 카카오 prefill에 기대 두 값을 건너뛰는 경로가 있다면 그쪽만 확인해 주세요
- `age`는 지금처럼 **구간 중앙값**을 보내면 됩니다(20~24 → 22, 25~29 → 27 … 60 이상 → 60). 서버 문서에 "20, 25, 30…"으로 적혀 있던 건 오기라 이번에 정정했습니다

## 3. `PATCH /api/v1/users/me/personal-info` — 나머지는 나중에 (신규)

카카오가 주지 않는 신원 정보를 **가입 후 언제든** 채우는 창구입니다.

```
PATCH /api/v1/users/me/personal-info
X-API-Key: <키> / Authorization: Bearer <accessToken>

{ "name": "김철수", "phoneNumber": "010-1234-5678",
  "email": "chulsoo@example.com", "birthDate": "1995-03-15 00:00:00" }
```

```json
{ "success": true, "data": {
  "email": "chulsoo@example.com", "birthDate": "1995-03-15",
  "name": "김철수", "phoneNumber": "010-1234-5678", "gender": "MALE"
}, "error": null }
```

- **모든 항목이 선택이고, 보낸 항목만 바뀝니다.** 하나만 보내도 되고 호출 횟수 제한도 없습니다
- 응답은 `GET /api/v1/users/me`와 **같은 스키마**라 타입을 재사용하면 됩니다
- **성별·나이는 여기 없습니다** — 가입 필수값이고, 프로필 수정 화면에서도 변경 대상이 아닙니다(피그마 6.1.1)
- 가입을 마친 회원만 호출할 수 있습니다(PENDING이면 `3001`)
- 검증: `name` 최대 50자 / `phoneNumber`는 `010-0000-0000` 형식 / `email` 형식 / `birthDate`는 과거 날짜. 위반 시 `0001`(400)

### 언제 부르면 되나

지금 화면에는 이 정보를 받는 자리가 없습니다. **당장은 호출하지 않아도 됩니다.** 필요해지는 시점은 둘 중 하나입니다.

- 신고·제재 대응 등으로 실명·연락처를 받기로 결정할 때
- 피그마 `1.2 로그인`의 **PASS 본인인증**이 붙을 때 (현재 "순서 및 방법 미정, 화면만 구현" 상태) — 인증에서 받은 이름·전화번호를 이 API로 넘기면 됩니다

## 4. 나중에 비즈 앱이 승인되면

**FE 작업은 없습니다.** 서버가 요청 scope를 환경변수로 늘리면 됩니다.

- 그 뒤 회원이 **재로그인만 하면** 이름·전화번호·성별·생년월일이 자동으로 채워집니다
- 사용자가 3번 API로 직접 입력해 둔 값이 있어도, 카카오가 값을 주지 않는 항목은 그대로 남습니다(미동의는 `null`로 와서 덮지 않습니다)

---

## FE 체크리스트

| 확인 | 내용 |
|---|---|
| ☐ | `GET /users/me`가 전부 `null`인 상태에서 온보딩 폼이 정상 렌더되는지 |
| ☐ | 성별·나이를 건너뛸 수 있는 경로가 없는지 (있으면 `0001`로 가입 실패) |
| ☐ | 카카오 닉네임을 쓰던 자리 — 서버는 원래 카카오 닉네임을 쓰지 않고 임의 닉네임을 만들어 두므로 영향 없음 |
| ☐ | 이메일을 계정 식별·표시에 쓰는 화면이 있으면 빈 값 처리 |

## 실패 코드

| code | statusCode | 상황 |
|---|---|---|
| `0001` | 400 | 가입에 `gender`·`age` 누락, 또는 신원 정보 형식 위반 |
| `3001` | 403 | 가입 미완료(PENDING) 상태로 신원 정보 보완 호출 |
| `0002` | 401 | accessToken 만료·누락 |

## 참고

- 전체 스펙(Swagger UI): https://api.ditto.pics/docs — 태그 `Users` · `OAuth`
- 이슈/PR: #161 · [PR #162](https://github.com/ditto-develop/ditto-server/pull/162)
- 설계 배경(레포): `docs/adr/0021-kakao-general-app-profile-input.md` · `docs/domains/auth.md` · `docs/domains/member.md`
- 카카오 문서: [개인정보 동의항목](https://developers.kakao.com/docs/ko/kakaologin/utilize) · [비즈 앱 전환](https://developers.kakao.com/docs/ko/app-setting/app)
- 관련 가이드: [[Frontend-Native-Login-Peer-Profile-Guide]](앱 네이티브 로그인·타인 프로필)
