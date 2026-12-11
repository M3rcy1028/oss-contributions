# 테스트 자료

Python Slack SDK PR [#2147](https://github.com/slackapi/python-slack-sdk/pull/2147)의 리뷰 반영 커밋 `be9360c`를 대상으로 실행한 선별 검증 목록입니다.

병합 과정에서 유지보수자가 테스트를 기존 패턴에 맞춰 재구성하고 `test_oauth_client_token.py`를 제거했습니다. 이 자료는 해당 커밋의 로컬 검증 이력을 보존합니다. [최종 승인과 테스트 정리 내용](https://github.com/slackapi/python-slack-sdk/pull/2147#pullrequestreview-6290425342)

- [selected-tests.txt](selected-tests.txt): 메서드·전송 방식 회귀 사례 30건과 기존 테스트 10건을 선택하는 목록.
- [검증 기록](../evidence/verification.json): 직접 실행한 결과와 검증 한계.
- [회귀 테스트 코드](https://github.com/slackapi/python-slack-sdk/blob/be9360ca568830d1d1d387a9fcc145ea27fc0527/tests/slack_sdk/web/test_oauth_client_token.py): 기존 `api_call` 재정의, Basic 인증 실패 후 토큰 보존, OpenID refresh 요청을 검증하는 코드.

목록의 첫 항목은 매개변수화된 테스트 30건으로 확장되고, 나머지 항목은 기존 테스트 10건입니다. 기록된 결과는 **40 passed, 35 subtests passed**이며 하위 검증 35건은 별도로 집계합니다.

## 다시 실행하기

검증 대상은 SDK의 [`be9360c`](https://github.com/slackapi/python-slack-sdk/commit/be9360ca568830d1d1d387a9fcc145ea27fc0527) 커밋입니다. Python 3.11.9와 pytest 9.2.0으로 실행했으며, 해당 SDK 커밋의 개발 의존성이 설치된 가상 환경이 필요합니다.

두 저장소를 같은 상위 폴더에 두고, 해당 커밋의 `python-slack-sdk` 루트에서 실행합니다.

```sh
./scripts/run_tests.sh "-n 0 @../oss-contributions/python-slack-sdk/tests/selected-tests.txt"
```

프로젝트 스크립트가 코드 생성과 포맷을 수행한 뒤 선택한 테스트를 실행합니다. Windows에서는 Bash/WSL과 Python 실행 경로의 별도 연결이 필요할 수 있습니다.

선별 테스트는 로컬 HTTP 모의 서버를 사용하므로 실제 Slack 토큰이 필요하지 않습니다. 실제 Slack API에 대한 25건의 별도 확인과 전체 스위트 결과는 [검증 기록](../evidence/verification.json)에 분리해 기록했습니다. 이 명령을 실행한 결과를 정상 OAuth 발급이나 공식 CI 통과로 해석하지 않습니다.
