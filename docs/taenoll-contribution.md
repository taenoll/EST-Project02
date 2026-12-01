# THE WITNESS — 개인 개발 기여 및 트러블슈팅

> **작성자:** [taenoll](https://github.com/taenoll) · **프로젝트:** 4인 팀 미스터리 방탈출 웹게임

[← 프로젝트 README로 돌아가기](../README.md)

이 문서는 THE WITNESS에서 **taenoll이 담당한 구현·수정 작업 및 Pull Request 기록**을 정리한 개인 포트폴리오 자료입니다. 프로젝트 전체 기능과 팀원의 담당 역할은 [메인 README](../README.md)를 참고해 주세요.

## 01. 주요 담당 영역

프로젝트 초기 구조 구성부터 공통 조사·모달 시스템, CH1 진행·퍼즐, 스토리·오디오 연동, 최종 코드 통합과 배포 후 안정화까지 작업했습니다.

| 영역 | 구체적인 담당 내용 | 참고 PR |
| --- | --- | --- |
| 프로젝트 초기 구조 | 기본 폴더 구조 및 개발 초기 구성 | [#2](https://github.com/taenoll/EST-Project02/pull/2) |
| 조사·모달 공통 시스템 | 오브젝트 조사 함수 및 여러 화면에서 재사용하는 공통 모달 구현 | [#7](https://github.com/taenoll/EST-Project02/pull/7), [#8](https://github.com/taenoll/EST-Project02/pull/8) |
| 메뉴·공통 기능 연동 | 게임 메뉴, 오디오 ON/OFF UI 연결 및 공통 모듈 `import` 구조 정리 | [#10](https://github.com/taenoll/EST-Project02/pull/10), [#16](https://github.com/taenoll/EST-Project02/pull/16) |
| CH1 기본 화면·조사 | 챕터 1 화면 구성, 조사 UI 및 조사 기능 연결 | [#19](https://github.com/taenoll/EST-Project02/pull/19), [#35](https://github.com/taenoll/EST-Project02/pull/35) |
| CH1 퍼즐·인터랙션 | 퍼즐 진행 흐름, 숫자 다이얼 UI, 대화 완료 이후 게임 진행 연동 | [#39](https://github.com/taenoll/EST-Project02/pull/39), [#41](https://github.com/taenoll/EST-Project02/pull/41), [#46](https://github.com/taenoll/EST-Project02/pull/46), [#49](https://github.com/taenoll/EST-Project02/pull/49) |
| CH1 시작 연출·상태 | 시작 대사 이후 조사 활성화, `introSeen` 상태로 중복 연출 방지, 힌트·출입문 조사 UI 연결 | [#54](https://github.com/taenoll/EST-Project02/pull/54) |
| 스토리·음성 연동 | 스토리 흐름 및 시작·이어하기 자동 재생 정리, 프롤로그 더빙 추가 | [#56](https://github.com/taenoll/EST-Project02/pull/56), [#59](https://github.com/taenoll/EST-Project02/pull/59) |
| 챕터 클리어·오디오 개선 | CH1 클리어 연출, 효과음 캐싱, 챕터 이동 타이밍 조정, 연속 클릭 방지 | [#66](https://github.com/taenoll/EST-Project02/pull/66), [#69](https://github.com/taenoll/EST-Project02/pull/69) |
| 동작 오류 수정 | 스크롤이 없는 프롤로그 화면의 진행 버튼·음성 재생 조건 처리 | [#71](https://github.com/taenoll/EST-Project02/pull/71) |
| 최종 통합·배포 안정화 | 개발 결과 `main` 통합, 이미지 경로·CH3 오류 수정 및 재배포 | [#74](https://github.com/taenoll/EST-Project02/pull/74), [#75](https://github.com/taenoll/EST-Project02/pull/75), [#76](https://github.com/taenoll/EST-Project02/pull/76) |

## 02. 구현 경험과 기술적 판단

### 공통 시스템과 모듈화

조사 대상의 정보를 조회하고 조사 여부에 따라 동작을 분기하는 로직과 공통 모달을 개발했습니다. `js/game/index.js`에서 공통 게임 기능을 다시 내보내도록 `import` 구조를 정리해, 챕터별 코드에서 기능을 불러오는 경로를 일관되게 관리했습니다.

**관련 기록:** [PR #7](https://github.com/taenoll/EST-Project02/pull/7) · [#8](https://github.com/taenoll/EST-Project02/pull/8) · [#16](https://github.com/taenoll/EST-Project02/pull/16)

### CH1 퍼즐과 진행 상태 관리

챕터 1의 조사 요소와 퍼즐 흐름을 연결하고 숫자 다이얼 조작 UI를 개선했습니다. 시작 대사가 종료되어야 조사할 수 있도록 순서를 구성했으며, 재진입 시 인트로가 반복되지 않도록 `introSeen` 상태를 추가했습니다. 힌트·출입문 조사 요소도 연결했습니다.

**관련 기록:** [PR #39](https://github.com/taenoll/EST-Project02/pull/39) · [#41](https://github.com/taenoll/EST-Project02/pull/41) · [#46](https://github.com/taenoll/EST-Project02/pull/46) · [#54](https://github.com/taenoll/EST-Project02/pull/54)

### 스토리 연출과 오디오 연동

스토리 내용과 재생 흐름을 다듬고 음성 연출을 추가했습니다. 이후 오디오와 화면 전환 동작을 연결하면서 효과음 준비, 입력 중복 방지, 조건별 재생 처리를 개선했습니다.

**관련 기록:** [PR #56](https://github.com/taenoll/EST-Project02/pull/56) · [#59](https://github.com/taenoll/EST-Project02/pull/59) · [#69](https://github.com/taenoll/EST-Project02/pull/69) · [#71](https://github.com/taenoll/EST-Project02/pull/71)

## 03. 트러블슈팅

### 1. 화면 전환 시 효과음 지연 및 연속 클릭

**문제:** 챕터 이동 중 효과음 재생이 늦거나, 빠른 연속 클릭으로 이벤트가 중복 실행될 수 있었습니다.

**조치:** 문 효과음을 사전에 준비해 재사용하고, 전환 버튼의 중복 입력을 차단했으며, 효과음 재생과 화면 전환의 실행 순서를 조정했습니다.

**근거:** [PR #69](https://github.com/taenoll/EST-Project02/pull/69)

### 2. 스크롤이 없는 스토리 화면의 진행 오류

**문제:** 스토리 내용이 짧으면 스크롤 이벤트가 발생하지 않아 다음 버튼이나 후속 음성이 의도대로 작동하지 않는 경우가 있었습니다.

**조치:** 스크롤이 필요한 화면인지 먼저 판단하고, 스크롤 위치 또는 첫 음성의 종료 이벤트를 기준으로 다음 진행을 처리하도록 분기했습니다. 중복 재생도 차단했습니다.

**근거:** [PR #71](https://github.com/taenoll/EST-Project02/pull/71)

### 3. 최종 통합과 배포 후 안정화

**문제:** 서로 다른 브랜치에서 개발된 챕터·공통 기능을 최종 결과물에 연결하고, 배포 이후 발견된 이미지 경로 및 챕터 오류를 수정해야 했습니다.

**조치:** 팀 개발 결과물을 최종 브랜치로 통합하고, 이미지 경로·CH3 오류를 수정해 재배포했습니다. 통합 PR에 포함된 팀원들의 코드까지 모두 직접 작성했다는 의미는 아닙니다.

**근거:** [PR #74](https://github.com/taenoll/EST-Project02/pull/74) · [#75](https://github.com/taenoll/EST-Project02/pull/75) · [#76](https://github.com/taenoll/EST-Project02/pull/76)

## 04. GitHub 협업 기록

프로젝트 전체 **77건의 PR 중 32건을 작성**했으며, 해당 32건 중 **27건이 병합**되었습니다. 이 수치는 PR 작성 건수로서 코드 작성량이나 팀 전체 개발 기여 비율을 뜻하지 않습니다.

- [본인 작성 PR 모아보기](https://github.com/taenoll/EST-Project02/pulls?q=is%3Apr+author%3Ataenoll)
- [프로젝트 최종 통합 PR #74](https://github.com/taenoll/EST-Project02/pull/74)

> 본 문서는 개인의 확인 가능한 작업을 설명하기 위한 자료입니다. 프로젝트는 4인 팀의 공동 결과물이며, 팀 전체 기능과 타 팀원의 기여를 개인 성과로 주장하지 않습니다.
