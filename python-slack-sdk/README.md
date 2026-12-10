# Python Slack SDK — OAuth 토큰 교환의 기본 토큰 처리 개선

**slackapi/python-slack-sdk · PR Open · 2026.12.10 기준**

기존 클라이언트를 재사용할 때 남아 있는 기본 토큰이 OAuth 교환을 방해하는 문제를 수정했습니다. 두 리뷰어의 의견을 반영해 공개 메서드의 기존 호출 규약을 유지하고, Legacy aiohttp 전송의 Basic 인증 충돌도 함께 보완했습니다. 현재 PR은 열려 있으며, 관리자 승인과 공식 CI 확인을 기다리는 단계입니다.

[PR #2147](https://github.com/slackapi/python-slack-sdk/pull/2147) · [연결 이슈 #2109](https://github.com/slackapi/python-slack-sdk/issues/2109) · [리뷰 반영 커밋](https://github.com/slackapi/python-slack-sdk/commit/be9360ca568830d1d1d387a9fcc145ea27fc0527)

## 발견한 문제

클라이언트에 저장된 기본 토큰이 OAuth 토큰 교환 요청에도 Bearer 인증으로 붙었습니다. 오래된 토큰이 남아 있으면 PKCE 교환이 `invalid_auth`로 실패할 수 있었고, Legacy aiohttp에서는 Basic 인증과 Authorization 헤더를 동시에 전달해 아래 오류가 발생했습니다.

```text
ValueError: Cannot combine AUTHORIZATION header with AUTH argument
```

초기 PR에서 추가한 공개 `api_call` 인자에도 호환성 문제가 있었습니다. 기존 시그니처로 `api_call`을 재정의하고 `**kwargs`를 받지 않는 사용자 래퍼는 새 인자를 전달받으면 `TypeError`가 발생할 수 있었습니다.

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

[최초 리뷰](https://github.com/slackapi/python-slack-sdk/pull/2147#pullrequestreview-6262952018) · [리뷰 반영 답글](https://github.com/slackapi/python-slack-sdk/pull/2147#issuecomment-7572210467)

## 검증 결과

아래는 직접 수행한 로컬 검증 결과입니다. 리뷰어의 별도 실행 결과와 공식 CI 결과는 이 수치에 포함하지 않았습니다.

| 검증 | 결과 | 범위와 한계 |
| --- | --- | --- |
| 최종 선별 테스트 | **40 passed, 35 subtests passed** | 메서드·전송 방식 회귀 사례 30건과 기존 OAuth·명시적 인증·토큰 회전 테스트 10건 |
| 추가 Legacy aiohttp 회귀 재현 | 원본에서 **4 failed**, 수정본에서 통과 | 두 메서드 × legacy sync/async aiohttp의 Basic 인증 충돌 |
| 실제 Slack 호출 | **25 passed** | `api.test` 5건과 예상한 `invalid_code` 응답 20건. 정상 토큰 발급 성공 검증은 포함하지 않음 |
| 전체 단위 테스트 | **1161 passed, 11 failed, 4 collection errors, 6 skipped, 83 subtests passed** | 실패·수집 오류 15건 모두 원본 `55ef4f0`에서도 재현 |
| 코드 생성·Ruff·diff 검사 | 통과 | 생성 파일 일치, 포맷 및 변경 내용 검사 |
| 전체 Mypy | Linux 플랫폼 지정 시 **107개 소스 파일 통과** | 실행 환경은 Windows/Python 3.11.9이며 `--platform linux`를 사용. Windows 기본 검사에서는 기존 `signal.SIGHUP` 오류 1건 발생 |

전체 테스트의 실패·오류는 Windows SQLite 파일 잠금 3건, S3 모의 테스트의 리전 설정 8건, Windows 애플리케이션 제어 정책의 SQLAlchemy DLL 차단으로 인한 수집 오류 4건입니다. 전체 실행 뒤 회귀 테스트 10건을 보강했고, SDK 구현을 유지한 상태로 최종 선별 40건을 검증했습니다. 전체 스위트를 다시 반복하지는 않았습니다.

추가 검증에서는 잘못된 Basic 인증의 오류 처리, 실패 후 저장된 토큰 보존과 일반 Bearer 요청, 모의 서버의 정상 교환, OpenID refresh 요청 파라미터를 확인했습니다.

- [검증 기록](evidence/verification.json): 검증 대상 커밋, 실행 범위, 결과와 확인 당시 PR 상태.
- [테스트 자료](tests/README.md): 최종 선별 테스트 목록과 재실행 방법.

## 현재 상태와 남은 사항

- 2026년 12월 10일 기준 **PR은 Open이며 아직 병합되지 않았습니다**. `srtaalej`와 `mwbrooks`의 리뷰는 모두 `COMMENTED`이며 관리자 최종 승인은 대기 중입니다.
- 확인 당시 GitHub 검사에는 `salesforce-cla` 성공만 표시됐습니다. 공식 CI 전체 통과로 집계하지 않았습니다.
- 브랜치는 최신 upstream `main`보다 뒤처진 상태로, 병합 전 동기화와 필수 검사 확인이 필요합니다.
- 로컬 전체 검증은 아직 통과 상태가 아닙니다. 실제 앱 자격증명을 사용하는 정상 OAuth 교환과 워크스페이스 통합 테스트도 미실행입니다.
- 기존 Mypy 설정 옵션 경고와 aiohttp·pytest-asyncio deprecation 경고가 남아 있습니다.

## 기여 과정

클라이언트 재사용 상황의 실패를 재현하고, 인증 헤더가 실제 모의 서버에 도달하는지를 확인하는 테스트로 수정 효과를 검증했습니다. 리뷰에서는 동작 수정뿐 아니라 공개 메서드를 재정의하는 사용자의 호환성과 changeset 설명 범위를 함께 점검했습니다.

현재 기록은 PR 제출과 리뷰 반영까지의 진행 상황입니다. 병합·승인·공식 CI 결과는 확인된 뒤 갱신할 항목으로 남겨두었습니다.
