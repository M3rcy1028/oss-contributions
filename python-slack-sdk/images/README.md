# 수정 전후 비교 자료

GitHub README에서 왼쪽·오른쪽 코드를 함께 볼 수 있도록 만든 정적 비교 그림입니다. PNG는 README 표시용이고, SVG는 확대해서 읽을 수 있는 원본입니다.

| 그림 | 수정 전 | 수정 후 | 설명 |
| --- | --- | --- | --- |
| [기본 토큰 선택](01-default-token.svg) | upstream `55ef4f0` | `be9360c` | OAuth 기본 토큰 제외와 urllib 기본 토큰 재주입 제거 |
| [Legacy Basic 인증](02-legacy-basic-auth.svg) | upstream `55ef4f0` | `be9360c` | 기본 Bearer와 BasicAuth 충돌을 API 메서드별 내부 처리로 해결 |
| [공개 API 호환성](03-api-call-compatibility.svg) | 초기 PR `8fcf462` | `be9360c` | 새 공개 인자를 제거해 기존 `api_call` 재정의 호환성 보존 |

[source-excerpts.json](source-excerpts.json)에 원문 발췌, 대상 커밋, 파일·줄 번호와 링크를 기록했습니다. 줄바꿈과 타입 검사 주석은 가독성을 위해 정리했고, Legacy 요청 예제의 인증과 무관한 인자는 생략했습니다. 토큰 선택·urllib 호출·OAuth 호출의 정리된 코드는 원문과 AST가 같은지 확인했습니다. Legacy 예제는 표시한 키워드 인자가 원문에 존재하는지 대조했습니다.

그림은 코드와 검증 기록을 바탕으로 직접 구성했으며, PNG 세 장의 글자 잘림과 강조 위치를 확인했습니다. 비교의 검증된 영향은 인증 요청 실패와 하위호환성 오류입니다. 정상 실계정 토큰 발급이나 권한 상승·인증 우회 검증 결과를 나타내지 않습니다.
