# 테스트 자료

토스페이먼츠 키 탐지 PR [#1038](https://github.com/Samsung/CredSweeper/pull/1038)에 썼던 자료입니다. 키 값은 모두 합성 데이터입니다.

- [samples.txt](tosspayments/samples.txt): 정상 키 8건, EXAMPLE 8건, 순차 문자열 8건, 잘못된 형식 4건.
- [cases.json](tosspayments/cases.json): 샘플의 줄 번호, 입력, 종류와 키 값.
- [selected-tests.txt](tosspayments/selected-tests.txt): 당시 실행한 기존 pytest 테스트 35개.
- [test-result.json](tosspayments/test-result.json): 선택한 테스트 수와 종료 코드.
- [report-summary.json](tosspayments/report-summary.json): 필터 적용 전후의 리포트 집계.

`cases.json`의 `positive`는 필터 적용 여부와 관계없이 탐지되는 입력입니다. `example`과 `sequence`는 필터 적용 시 제외되고, `invalid`는 필터를 꺼도 매칭되지 않습니다.

샘플 28건과 pytest 테스트 35개는 별도 집계입니다. 결과 파일은 당시 실행 기록입니다.

## 다시 실행하기

테스트 코드는 [CredSweeper 병합 커밋](https://github.com/Samsung/CredSweeper/tree/27bde9c7d4f65660b9d4d36ea3cf18ac0315b246)에 있습니다. `samples.txt`도 이 커밋의 [원본 샘플](https://github.com/Samsung/CredSweeper/blob/27bde9c7d4f65660b9d4d36ea3cf18ac0315b246/tests/samples/tosspayments)과 같습니다.

CredSweeper 개발 환경과 pytest 8.2 이상이 필요합니다. 두 저장소를 같은 상위 폴더에 두고, 해당 커밋의 CredSweeper 루트에서 실행합니다.

```sh
python -m pytest --collect-only -q "@../oss-contributions/credsweeper/tests/tosspayments/selected-tests.txt"
python -m pytest -q --disable-warnings --tb=short --durations=5 "@../oss-contributions/credsweeper/tests/tosspayments/selected-tests.txt"
```

첫 명령은 목록 확인, 두 번째는 선택한 35개 테스트 실행입니다.
