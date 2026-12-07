# CredSweeper — 토스페이먼츠 API 키 미탐 개선

**Samsung/CredSweeper · Merged · 2026.12.07**

토스페이먼츠 키의 미탐을 재현하고, 시크릿과 공개 클라이언트 키를 구분하는 탐지 룰 2개와 회귀 샘플을 추가했습니다. 리뷰에서 요청한 필터·샘플 검증 방식을 반영한 뒤 upstream `main`에 병합됐습니다.

[PR #1038](https://github.com/Samsung/CredSweeper/pull/1038) · [Issue #1037](https://github.com/Samsung/CredSweeper/issues/1037) · [병합 커밋](https://github.com/Samsung/CredSweeper/commit/27bde9c7d4f65660b9d4d36ea3cf18ac0315b246)

## 발견한 문제

기존 버전 `cf0d8b5`에서 토스 시크릿 키의 접두사 4종을 다음 문맥에 넣어 확인했습니다.

- 키 값만 단독으로 노출된 경우
- `value` 같은 일반 변수에 대입한 경우
- SDK 생성자의 인자로 전달한 경우
- `curl -u` 인자로 사용한 경우

접두사 4종 × 문맥 4종인 **합성 사례 16개가 기본 설정과 ML 비활성화 설정에서 모두 미탐**됐습니다. 같은 조사에서 명시적인 시크릿 변수명이나 Basic 인증 문맥은 기존 룰로 탐지되는 경우도 확인했습니다.

예를 들어 아래는 실제 계정에서 발급받지 않은 테스트 입력입니다.

```text
live_sk_KeUOtY3ypCYdEtNjy38SFStm8kQiPva9
```

기존 버전에서 놓치던 키 단독 노출을, 토스 전용 접두사와 키 형태를 근거로 찾도록 했습니다.

## 최종 변경

| 구분 | 지원 접두사 | 탐지 결과 |
| --- | --- | --- |
| 서버 시크릿 키 | `live_sk_`, `test_sk_`, `live_gsk_`, `test_gsk_` | `Toss Payments Secret Key` · `high` |
| 공개 클라이언트 키 | `live_ck_`, `test_ck_`, `live_gck_`, `test_gck_` | `Toss Payments Client Key` · `info` |

공식 문서의 키 종류와 가변 길이 본문을 참고해 룰을 설계했습니다. 실제 구현은 영숫자 본문 16자리 이상을 후보로 받고, 앞뒤 경계를 검사해 더 긴 식별자의 일부가 매칭되는 경우를 제한합니다. 이 최소 길이는 탐지 룰의 조건이며, 발급사의 고정 길이 규격을 뜻하지 않습니다.

최종 샘플에는 단독 키·일반 변수·SDK 호출·`curl` 문맥을 포함했습니다. 전체 정규식과 샘플은 [최종 룰](https://github.com/Samsung/CredSweeper/blob/c0ece5050f41868195de34184b88954a9ebf772f/credsweeper/rules/config.yaml#L839) 및 [회귀 샘플](https://github.com/Samsung/CredSweeper/blob/c0ece5050f41868195de34184b88954a9ebf772f/tests/samples/tosspayments)에서 확인할 수 있습니다.

## 설계 판단과 리뷰 반영

**시크릿과 공개키의 경고 수준 분리.** 클라이언트 키는 브라우저 SDK 초기화에 쓰이는 식별자입니다. 시크릿과 공개키를 별도 룰로 나눠, 서버 인증 비밀키는 `high`, 공개 클라이언트 키는 `info`로 보고하도록 했습니다.

**기존 필터 활용.** 리뷰 제안에 따라 `GeneralPattern`을 적용하고, 본문에 `EXAMPLE`이나 `12345` 같은 순차 문자열이 들어간 음성 샘플을 추가했습니다. 필터를 적용하지 않은 보고서와 적용한 보고서의 결과도 함께 확인했습니다.

**저장소의 회귀 검증 방식에 맞춤.** 초기 룰 전용 단위 테스트는 제거하고, 기존 샘플·기대 리포트 기반의 검증 체계에 통합했습니다. 샘플 수·무결성 검사·기대 리포트·룰 변경에 따른 배너 체크섬도 함께 갱신했습니다.

[리뷰 요청](https://github.com/Samsung/CredSweeper/pull/1038#pullrequestreview-6208346175) · [수정 반영 설명](https://github.com/Samsung/CredSweeper/pull/1038#issuecomment-7454192687)

## 검증 결과

최종 샘플은 다음 **28건**으로 구성했습니다.

| 샘플 유형 | 수 | 확인한 결과 |
| --- | ---: | --- |
| 정상 형식의 합성 키 | 8 | 시크릿 4건·클라이언트 4건을 각 전용 룰로 탐지 |
| `EXAMPLE` 포함 | 8 | 필터 적용 시 제외 |
| `12345` 순차 문자열 포함 | 8 | 필터 적용 시 제외 |
| 짧은 본문·대문자 접두사·잘못된 앞뒤 경계 | 4 | 필터 비활성화 상태에서도 매칭되지 않음 |

필터 비활성화 리포트에는 토스 관련 결과가 **24건**, 필터 적용 리포트에는 **8건** 남았습니다. 예제·순차 문자열 16건이 필터링됐고, 잘못된 형식 4건은 정규식 단계에서 제외됐습니다.

이 샘플을 포함한 기대 리포트를 갱신하고, 기존 리포트·필터·룰 설정·무결성 검증에서 선택한 **pytest 테스트 35개를 통과**했습니다. 위의 샘플 28건과 선택한 테스트 35개는 서로 다른 집계 단위입니다.

upstream에서는 최종 제출 커밋 `c0ece50`에 대한 **CI 검사 27개가 모두 통과**했습니다. 이는 CI 작업 수이며, 단위 테스트 개수를 뜻하지 않습니다. [CI 결과](https://github.com/Samsung/CredSweeper/pull/1038/checks)

초기 재현 비교와 최종 검증 수치는 [검증 기록](evidence/verification.json)에 정리했습니다. 해당 합성 샘플 범위에서 확인한 결과이며, 모든 실제 토스 키의 탐지율을 측정한 수치는 아닙니다.

## 결과와 의미

2026년 12월 7일 **17:38 KST**에 `babenek`이 PR을 병합했습니다. `babenek`과 `Pomidorry`의 승인을 받았고, 연결된 미탐 이슈도 닫혔습니다.

이번 기여는 국내 결제 플랫폼의 탐지 공백을 재현하고, 키의 용도에 맞는 분류와 음성 샘플을 포함해 공개 보안 도구의 지원 범위를 넓힌 사례입니다. 검토 과정에서는 탐지 대상 확대뿐 아니라 기존 필터와 회귀 검증 체계에 맞추는 작업을 함께 수행했습니다.

## 근거

- [미탐 재현 이슈 #1037](https://github.com/Samsung/CredSweeper/issues/1037): 초기 제안과 재현 범위. 최종 구현·검증 수치는 병합된 PR을 기준으로 정리했습니다.
- [병합된 PR #1038](https://github.com/Samsung/CredSweeper/pull/1038): 최종 변경·검증 결과·리뷰 대화.
- [최종 변경 파일](https://github.com/Samsung/CredSweeper/pull/1038/files): 탐지 설정, 샘플, 기대 리포트와 무결성 검사 갱신.
- [babenek 승인](https://github.com/Samsung/CredSweeper/pull/1038#pullrequestreview-6217308382) · [Pomidorry 승인](https://github.com/Samsung/CredSweeper/pull/1038#pullrequestreview-6217694223).
- [토스페이먼츠 API 키 문서](https://docs.tosspayments.com/reference/using-api/api-keys) · [요청·응답 문서](https://docs.tosspayments.com/reference/using-api/req-res).
