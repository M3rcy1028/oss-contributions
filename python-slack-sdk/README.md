# Python Slack SDK — OAuth 토큰 교환의 기본 토큰 처리 개선

**slackapi/python-slack-sdk · Merged · 2026.12.11 병합**

기존 클라이언트를 재사용할 때 남아 있는 기본 토큰이 OAuth 교환을 방해하는 문제를 수정했습니다. 두 리뷰어의 의견을 반영해 공개 메서드의 기존 호출 규약을 유지하고, Legacy aiohttp 전송의 Basic 인증 충돌도 함께 보완했습니다. 2026년 12월 11일 유지보수자 `zimeg`의 승인을 받아 `main`에 병합됐습니다.

[PR #2147](https://github.com/slackapi/python-slack-sdk/pull/2147) · [연결 이슈 #2109](https://github.com/slackapi/python-slack-sdk/issues/2109) · [리뷰 반영 커밋](https://github.com/slackapi/python-slack-sdk/commit/be9360ca568830d1d1d387a9fcc145ea27fc0527) · [병합 커밋](https://github.com/slackapi/python-slack-sdk/commit/a73e4478fb6c1eca2544770e88e6d50057298333)

## 발견한 문제

클라이언트에 저장된 기본 토큰이 OAuth 토큰 교환 요청에도 Bearer 인증으로 붙었습니다. 오래된 토큰이 남아 있으면 PKCE 교환이 `invalid_auth`로 실패할 수 있었고, Legacy aiohttp에서는 Basic 인증과 Authorization 헤더를 동시에 전달해 아래 오류가 발생했습니다.

```text
ValueError: Cannot combine AUTHORIZATION header with AUTH argument
```

초기 PR에서 추가한 공개 `api_call` 인자에도 호환성 문제가 있었습니다. 기존 시그니처로 `api_call`을 재정의하고 `**kwargs`를 받지 않는 사용자 래퍼는 새 인자를 전달받으면 `TypeError`가 발생할 수 있었습니다.

## 코드 수정 전후

본 기여에서 확인한 영향은 **OAuth 인증 실패와 기존 사용자 래퍼의 호환성 오류**로 권한 상승이나 무단 접근 가능성은 검증하지 않았습니다.

### 1. OAuth 요청의 기본 토큰 제외와 재주입 방지

![기본 토큰 선택과 urllib 재주입의 수정 전후 코드. 왼쪽은 기본 토큰 유지와 재주입, 오른쪽은 네 메서드의 기본 토큰 제외와 재주입 제거.](images/01-default-token.png)

- **수정 전:** 메서드 종류를 구분하지 않고 기본 토큰을 사용했고, urllib 전송에서도 `token or self.token`으로 저장된 토큰을 다시 채웠습니다. 오래된 Bearer 토큰이 PKCE 교환을 방해할 수 있었습니다.
- **수정 후:** 네 토큰 교환 메서드의 기본 토큰을 제외하고 urllib에서도 그 결정을 유지합니다. 명시적으로 전달한 요청 토큰과 저장된 `client.token`은 보존합니다.

[확대용 SVG](images/01-default-token.svg) · [토큰 선택 원본](https://github.com/slackapi/python-slack-sdk/blob/55ef4f0253189cecb930ae4161a59f4a734c0145/slack_sdk/web/internal_utils.py#L166) / [수정본](https://github.com/slackapi/python-slack-sdk/blob/be9360ca568830d1d1d387a9fcc145ea27fc0527/slack_sdk/web/internal_utils.py#L168) · [urllib 원본](https://github.com/slackapi/python-slack-sdk/blob/55ef4f0253189cecb930ae4161a59f4a734c0145/slack_sdk/web/base_client.py#L288) / [수정본](https://github.com/slackapi/python-slack-sdk/blob/be9360ca568830d1d1d387a9fcc145ea27fc0527/slack_sdk/web/base_client.py#L289)

### 2. Legacy aiohttp의 Bearer·Basic 인증 충돌 보완

![Legacy aiohttp 요청의 수정 전후. 왼쪽은 Bearer와 BasicAuth를 동시에 전달해 ValueError가 발생하며, 오른쪽은 API 메서드를 전달해 기본 Bearer를 제외하고 Basic 인증 요청을 보낸다.](images/02-legacy-basic-auth.png)

- **수정 전:** `oauth_access`와 `openid_connect_token`의 Basic 인증에 기본 Bearer 헤더까지 붙어, aiohttp가 요청을 서버로 보내기 전에 `ValueError`로 중단했습니다.
- **수정 후:** 내부 요청 생성 함수에 API 메서드를 전달해 해당 요청의 기본 Bearer만 제외합니다. Basic 인증 요청이 전송되고 서버의 인증 결과를 처리할 수 있습니다.

두 메서드와 두 aiohttp 모드를 조합한 **원본의 회귀 사례 4건**에서 충돌을 재현했고 수정본에서 통과시켰습니다. 모의 서버에서 정상·실패 인증 처리와 실패 후 토큰 보존을 확인했습니다.

[확대용 SVG](images/02-legacy-basic-auth.svg) · [Legacy 요청 생성 원본](https://github.com/slackapi/python-slack-sdk/blob/55ef4f0253189cecb930ae4161a59f4a734c0145/slack_sdk/web/legacy_base_client.py#L158) / [수정본](https://github.com/slackapi/python-slack-sdk/blob/be9360ca568830d1d1d387a9fcc145ea27fc0527/slack_sdk/web/legacy_base_client.py#L158)

### 3. 초기 PR의 공개 API 변경을 내부 처리로 이동

![초기 PR과 리뷰 반영본의 api_call 비교. 왼쪽의 새 include_client_token 공개 인자와 호출 인자를 제거하고, 오른쪽은 기존 공개 시그니처와 호출 형태를 유지한다.](images/03-api-call-compatibility.png)

**기존 래퍼에서의 결과**

- **수정 전(초기 PR `8fcf462`):** `**kwargs`를 받지 않는 기존 재정의 메서드에 새 인자 `include_client_token`이 전달되면 `TypeError`가 발생해 OAuth 호출이 중단됐습니다.
- **수정 후:** 새 인자를 제거하고 기존 `api_call` 시그니처와 호출 형태를 유지합니다. 기본 토큰 제외는 내부 함수가 처리하며, 다섯 전송 방식의 기존 재정의 래퍼로 검증했습니다.

리뷰 반영본의 공개 시그니처는 upstream 원본과 같으며, 당시 선별 검증에서 **40 passed, 35 subtests passed**를 확인했습니다.

[확대용 SVG](images/03-api-call-compatibility.svg) · [초기 PR 시그니처](https://github.com/slackapi/python-slack-sdk/blob/8fcf462cef0733a4c99f3b92f6546f7f0fe9d0b6/slack_sdk/web/base_client.py#L107) / [최종 시그니처](https://github.com/slackapi/python-slack-sdk/blob/be9360ca568830d1d1d387a9fcc145ea27fc0527/slack_sdk/web/base_client.py#L107) · [초기 호출](https://github.com/slackapi/python-slack-sdk/blob/8fcf462cef0733a4c99f3b92f6546f7f0fe9d0b6/slack_sdk/web/client.py#L5542) / [최종 호출](https://github.com/slackapi/python-slack-sdk/blob/be9360ca568830d1d1d387a9fcc145ea27fc0527/slack_sdk/web/client.py#L5542)

그림은 관련 코드를 발췌해 줄바꿈과 타입 검사 주석을 정리했습니다. 두 번째 그림은 인증과 무관한 요청 인자를 생략했습니다. [원문 발췌와 커밋별 출처](images/source-excerpts.json)에 표시 범위를 기록했습니다.

## 최종 변경

- `oauth_v2_access`, `oauth_v2_user_access`, `oauth_access`, `openid_connect_token`의 기본 클라이언트 토큰 제외를 공통 내부 함수 `_build_req_args`에서 처리했습니다.
- 공개 `api_call` 시그니처를 기존대로 유지해 사용자 재정의 메서드와 테스트 대역의 호환성을 보존했습니다.
- 저장된 `client.token`과 요청에 명시적으로 지정한 인증값은 보존했습니다.
- sync, async, legacy urllib, legacy sync aiohttp, legacy async aiohttp 전송을 검증하고 changeset을 네 메서드의 실제 수정 범위에 맞췄습니다.

## 리뷰 반영

| 리뷰 의견 | 반영 내용 |
| --- | --- |
| `srtaalej`: 새 공개 인자로 인한 기존 `api_call` 재정의 호환성 문제 | 기본 토큰 처리를 내부 함수로 이동하고 기존 시그니처의 래퍼로 HTTP 회귀 검증 |
| `srtaalej`, `mwbrooks`: `oauth_access`와 `openid_connect_token`의 Basic 인증 충돌도 보완하거나 설명 범위 축소 | 두 메서드를 보완하고 changeset 범위를 실제 동작과 일치시킴 |
| 전체 검증 실행 여부와 결과 구분 | 직접 실행한 결과, 기존 코드에서도 재현되는 실패, 정상 OAuth 성공 경로 미검증을 PR 본문에 명시 |
| `zimeg`: 최종 승인과 테스트 구성 정리 | 유지보수자가 기존 `unittest.TestCase`·`MockHandler` 패턴에 맞춰 테스트를 재구성하고 중복 회귀 테스트 파일을 제거한 뒤 승인 |

[최초 리뷰](https://github.com/slackapi/python-slack-sdk/pull/2147#pullrequestreview-6262952018) · [리뷰 반영 답글](https://github.com/slackapi/python-slack-sdk/pull/2147#issuecomment-7572210467) · [최종 승인](https://github.com/slackapi/python-slack-sdk/pull/2147#pullrequestreview-6290425342)

## 검증 결과

아래는 리뷰 반영 커밋 `be9360c`를 대상으로 직접 수행한 로컬 검증 결과입니다. 병합 전 유지보수자가 테스트 구성을 정리했으며, 이 표는 당시 실행 이력을 보존합니다.

| 검증 | 결과 | 범위와 한계 |
| --- | --- | --- |
| 리뷰 반영본 선별 테스트 | **40 passed, 35 subtests passed** | 메서드·전송 방식 회귀 사례 30건과 기존 OAuth·명시적 인증·토큰 회전 테스트 10건 |
| 추가 Legacy aiohttp 회귀 재현 | 원본에서 **4 failed**, 수정본에서 통과 | 두 메서드 × legacy sync/async aiohttp의 Basic 인증 충돌 |
| 실제 Slack 호출 | **25 passed** | `api.test` 5건과 예상한 `invalid_code` 응답 20건. 정상 토큰 발급 성공 검증은 포함하지 않음 |
| 전체 단위 테스트 | **1161 passed, 11 failed, 4 collection errors, 6 skipped, 83 subtests passed** | 실패·수집 오류 15건 모두 원본 `55ef4f0`에서도 재현 |
| 코드 생성·Ruff·diff 검사 | 통과 | 생성 파일 일치, 포맷 및 변경 내용 검사 |
| 전체 Mypy | Linux 플랫폼 지정 시 **107개 소스 파일 통과** | 실행 환경은 Windows/Python 3.11.9이며 `--platform linux`를 사용. Windows 기본 검사에서는 기존 `signal.SIGHUP` 오류 1건 발생 |

전체 테스트의 실패·오류는 Windows SQLite 파일 잠금 3건, S3 모의 테스트의 리전 설정 8건, Windows 애플리케이션 제어 정책의 SQLAlchemy DLL 차단으로 인한 수집 오류 4건으로 확인되었습니다. 전체 실행 뒤 회귀 테스트 10건을 보강했고, SDK 구현을 유지한 상태로 최종 선별 40건을 검증했습니다. 

추가 검증에서는 잘못된 Basic 인증의 오류 처리, 실패 후 저장된 토큰 보존과 일반 Bearer 요청, 모의 서버의 정상 교환, OpenID refresh 요청 파라미터를 확인했습니다.

- [검증 기록](evidence/verification.json): 검증 대상 커밋, 실행 범위, 결과와 확인 당시 PR 상태.
- [테스트 자료](tests/README.md): 리뷰 반영본의 선별 테스트 목록과 재실행 방법.

검증 당시 기존 Mypy 설정 옵션 경고와 aiohttp·pytest-asyncio deprecation 경고가 있었습니다.

## 병합 결과

- **2026년 12월 11일 `main`에 병합 완료**. 유지보수자 `zimeg`가 최종 승인하고 병합했습니다.
- 유지보수자는 [병합 안내](https://github.com/slackapi/python-slack-sdk/pull/2147#issuecomment-7608050797)에서 다음 릴리스에 포함될 예정이라고 밝혔습니다.
- [병합·승인 기록](evidence/merge.json)에 최종 커밋과 승인 정보를 보관했습니다. 기존 로컬 검증 기록은 검증 당시 상태로 보존합니다.

## 기여 과정

클라이언트 재사용 상황의 실패를 재현하고, 인증 헤더가 실제 모의 서버에 도달하는지를 확인하는 테스트로 수정 효과를 검증했습니다. 리뷰에서는 동작 수정뿐 아니라 공개 메서드를 재정의하는 사용자의 호환성과 changeset 설명 범위를 함께 점검했습니다.
