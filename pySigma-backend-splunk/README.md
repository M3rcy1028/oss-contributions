# pySigma Splunk — 레지스트리 삭제 규칙의 CIM 변환 수정

**SigmaHQ/pySigma-backend-splunk · Merged · 2026.12.15 병합**

Windows 레지스트리 삭제 규칙을 Splunk CIM 쿼리로 변환할 때 삭제 동작 조건이 빠지는 문제를 수정했습니다. 생성·수정·조회 이벤트가 삭제 탐지 결과에 섞이지 않도록 `Registry.action="deleted"` 조건을 추가했습니다. 2026년 12월 15일 유지보수자 `thomaspatzke`가 `main`에 병합했습니다.

[PR #107](https://github.com/SigmaHQ/pySigma-backend-splunk/pull/107) · [수정 커밋](https://github.com/SigmaHQ/pySigma-backend-splunk/commit/d333de5ae22aae3b8c30dd86704890ba24e6dc13) · [병합 커밋](https://github.com/SigmaHQ/pySigma-backend-splunk/commit/d90fc56c9a0ed341dc618fe6b45db727b98f9776)

## 발견한 문제

`splunk_cim_data_model()`로 `registry_delete` 규칙을 변환하면 레지스트리 키 조건은 적용되지만 삭제 동작으로 범위를 좁히는 조건이 빠졌습니다. `Endpoint.Registry`에는 생성·삭제·수정·조회 이벤트가 함께 들어가므로, 같은 키에 대한 다른 동작도 삭제 탐지 결과에 포함될 수 있었습니다.

## 수정과 효과

CIM 필드 매핑 뒤에 Windows `registry_delete` 로그소스에만 삭제 동작 조건을 추가했습니다. 이 조건은 규칙의 탐지 조건과 AND로 결합됩니다. 일반 `registry_event` 규칙은 기존처럼 네 동작을 모두 검색합니다.

공식 CIM을 사용한 `tstats` 검증에서 확인한 결과입니다.

| 이벤트 | 수정 전 삭제 규칙 | 수정 후 삭제 규칙 |
| --- | --- | --- |
| 같은 키의 생성 | 검색됨 — 삭제 오탐 | 제외 |
| 같은 키의 삭제 | 검색됨 | 검색됨 |
| 같은 키의 수정 | 검색됨 — 삭제 오탐 | 제외 |
| 같은 키의 조회 | 검색됨 — 삭제 오탐 | 제외 |
| 조건과 다른 키 | 제외 | 제외 |

## 변경 범위

| 파일 | 변경 내용 |
| --- | --- |
| `sigma/pipelines/splunk/splunk.py` | 삭제 로그소스에 `Registry.action="deleted"` 조건 추가 |
| `tests/test_backend_splunk.py` | 변환 쿼리의 기대값 갱신 |
| `tests/test_splunk_pipelines.py` | 파이프라인 변환 결과의 기대값 갱신 |
| `tests/test_backend_splunk_connect.py` | 네 동작과 다른 키, 일반 레지스트리 이벤트를 비교하는 통합 회귀 검증 |

## 검증 기록

PR 제출 당시 기록한 검증 환경은 Python 3.14.4, 잠금된 pySigma 2.2.0, Splunk Enterprise 10.6.1.1입니다.

| 검증 | 제출 당시 결과 |
| --- | --- |
| 단위 테스트 | **254 passed** |
| Splunk 통합 테스트 | **57 passed** |
| 수정 전 원본 `bf57a5e`와 대조 | 삭제 쿼리 기대값 두 건과 삭제 통합 케이스가 실패하고, `registry_event` 대조군은 통과 |
| 공식 CIM 8.5.0의 Endpoint 모델로 `tstats` 실행 | 정확한 키 규칙과 Sigma RunMRU 삭제 규칙 모두 수정 전에는 네 동작을 반환하고, 수정 후에는 삭제만 반환 |

통합 회귀 테스트는 저장소의 일반 Splunk fixture를 사용합니다. 공식 CIM 검증은 CIM 8.5.0의 수정하지 않은 Endpoint 모델을 사용해 추가로 확인한 기록입니다.

2026년 12월 15일 GitHub에서 확인한 공식 CI는 **13개 검사 모두 성공**입니다. Ubuntu·Windows·ARM 환경의 Python 3.11–3.14 테스트 12개와 통합 검사 1개가 포함됩니다.

[공식 CI](https://github.com/SigmaHQ/pySigma-backend-splunk/actions/runs/48571884259) · [병합·검증 근거](evidence/merge.json)

위 테스트 수치는 PR 제출 당시의 검증 결과이며, 이번 기여 기록 업데이트에서는 당시 결과와 GitHub의 병합·CI 상태를 정리했습니다.

## 병합 결과

- **2026년 12월 15일 오전 8:13(KST), `main`에 병합 완료**.
- 병합자: `thomaspatzke`.
- 로그소스의 의미가 변환 쿼리에 유지되는지, 생성된 쿼리와 실제 Splunk 실행 결과를 함께 검증한 기여입니다.
