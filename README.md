# THE WITNESS

> 기억의 조각을 모아, 사건의 진실을 밝혀라.

**Point & Click · 미스터리 방탈출 웹게임 · 4인 팀 프로젝트**

![THE WITNESS 타이틀 배경](./assets/images/backgrounds/title-bg.png)

**프로젝트 바로가기:** [소스 코드](https://github.com/taenoll/EST-Project02) · [개발 브랜치](https://github.com/taenoll/EST-Project02/tree/develop) · [프로젝트 최종 통합 PR #74](https://github.com/taenoll/EST-Project02/pull/74)

## 01. 프로젝트 소개

**THE WITNESS**는 기억을 잃은 주인공이 병원을 탐색하며 단서를 모으고 퍼즐을 풀어 사건의 진실에 접근하는 Point & Click 미스터리 웹게임입니다. **HTML5, CSS3, Vanilla JavaScript(ES Modules)**로 제작했으며, 상태 저장·이어하기, 대사, 인벤토리, 조사, 퍼즐과 오디오 연출을 연결했습니다.

- **탐색과 조사:** 장면 속 사물을 클릭해 정보와 단서 확인
- **수집과 추리:** 아이템과 기록을 비교하고 퍼즐 해결
- **게임 진행:** 프롤로그 → CH1(병실) → CH2(간호사실) → CH3(원장실) → 엔딩
- **편의 기능:** LocalStorage 기반 진행 상태 저장·이어하기, BGM·효과음 설정

| 항목 | 내용 |
| --- | --- |
| 프로젝트 유형 | 웹 개발 부트캠프 4인 팀 프로젝트 |
| 구현 방식 | 정적 웹사이트 / Vanilla JavaScript / ES Modules |
| 주요 기술 | HTML5, CSS3, JavaScript, LocalStorage, HTML Audio API |
| 협업 방식 | Git 브랜치, GitHub Pull Request, 코드 통합 |
| 실행 방법 | 아래 **실행 방법** 참고 (정적 서버 필요) |

> **프로젝트 범위:** 팀원별로 게임의 여러 챕터와 공통 기능을 나누어 개발했습니다. 아래의 `개인 담당 작업`과 `팀 전체 기능`을 구분해서 정리했습니다.

## 02. 개인 담당 작업 — [taenoll](https://github.com/taenoll)

**프로젝트 초기 구조 구성부터 공통 조사·모달 시스템, CH1 게임 진행·퍼즐, 스토리·오디오 연동, 최종 코드 통합과 배포 후 안정화까지 담당했습니다.**

| 영역 | 담당 내용 | 참고 PR |
| --- | --- | --- |
| 프로젝트 초기 구조 | 기본 폴더 구조 및 개발 초기 구성 | [#2](https://github.com/taenoll/EST-Project02/pull/2) |
| 조사·모달 공통 시스템 | 오브젝트 조사 함수 및 여러 화면에서 재사용하는 공통 모달 구현 | [#7](https://github.com/taenoll/EST-Project02/pull/7), [#8](https://github.com/taenoll/EST-Project02/pull/8) |
| 메뉴·공통 기능 연동 | 게임 메뉴, 오디오 ON/OFF 등 UI 연결 및 공통 모듈 `import` 구조 정리 | [#10](https://github.com/taenoll/EST-Project02/pull/10), [#16](https://github.com/taenoll/EST-Project02/pull/16) |
| CH1 기본 화면·조사 | 챕터 1 화면 구성, 조사 UI, 조사 기능 연결 | [#19](https://github.com/taenoll/EST-Project02/pull/19), [#35](https://github.com/taenoll/EST-Project02/pull/35) |
| CH1 퍼즐·인터랙션 | 퍼즐 진행 흐름, 숫자 다이얼 UI, 대화 완료 후 게임 진행 연동 | [#39](https://github.com/taenoll/EST-Project02/pull/39), [#41](https://github.com/taenoll/EST-Project02/pull/41), [#46](https://github.com/taenoll/EST-Project02/pull/46), [#49](https://github.com/taenoll/EST-Project02/pull/49) |
| CH1 시작 연출·상태 | 시작 대사와 조사 활성화 연결, 재진입 시 인트로 중복 방지를 위한 `introSeen` 상태, 힌트·출입문 조사 UI 연결 | [#54](https://github.com/taenoll/EST-Project02/pull/54) |
| 스토리·음성 연동 | 스토리 흐름 및 시작·이어하기 이후 자동 재생 정리, 프롤로그 더빙 추가 | [#56](https://github.com/taenoll/EST-Project02/pull/56), [#59](https://github.com/taenoll/EST-Project02/pull/59) |
| 챕터 클리어·오디오 개선 | CH1 클리어 연출, 효과음 캐싱, 챕터 이동 타이밍 조정, 중복 클릭 방지 | [#66](https://github.com/taenoll/EST-Project02/pull/66), [#69](https://github.com/taenoll/EST-Project02/pull/69) |
| 동작 오류 수정 | 스크롤이 없는 프롤로그 화면의 진행 버튼·음성 재생 조건 처리 | [#71](https://github.com/taenoll/EST-Project02/pull/71) |
| 최종 통합·배포 안정화 | 팀 개발 결과물을 `main`으로 통합하고 배포 후 이미지 경로·CH3 오류 수정 및 재배포 | [#74](https://github.com/taenoll/EST-Project02/pull/74), [#75](https://github.com/taenoll/EST-Project02/pull/75), [#76](https://github.com/taenoll/EST-Project02/pull/76) |

### 주요 구현 경험 자세히 보기

**공통 시스템과 모듈화**  
조사 대상의 정보를 조회하고 조사 여부에 따라 기능을 분기하는 로직 및 공통 모달을 작업했습니다. `js/game/index.js`에서 게임 기능을 다시 내보내도록 `import` 구조를 정리해 여러 챕터에서 공통 기능을 호출할 수 있게 했습니다. ([PR #7](https://github.com/taenoll/EST-Project02/pull/7), [PR #8](https://github.com/taenoll/EST-Project02/pull/8), [PR #16](https://github.com/taenoll/EST-Project02/pull/16))

**CH1 퍼즐과 진행 상태**  
챕터 1의 조사 요소와 퍼즐을 연결하고 숫자 다이얼의 조작 UI를 개선했습니다. 시작 대사 이후 조사가 가능하도록 흐름을 구성하고, 재진입했을 때 인트로가 반복되지 않도록 `introSeen` 상태를 추가했습니다. ([PR #39](https://github.com/taenoll/EST-Project02/pull/39), [PR #41](https://github.com/taenoll/EST-Project02/pull/41), [PR #54](https://github.com/taenoll/EST-Project02/pull/54))

**스토리 연출과 오디오 연동**  
CH1 스토리 흐름과 재생 시점을 다듬고 더빙을 추가했습니다. 이후 효과음·화면 전환 순서와 프롤로그의 스크롤 조건별 진행 오류를 수정했습니다. ([PR #56](https://github.com/taenoll/EST-Project02/pull/56), [PR #59](https://github.com/taenoll/EST-Project02/pull/59), [PR #69](https://github.com/taenoll/EST-Project02/pull/69), [PR #71](https://github.com/taenoll/EST-Project02/pull/71))

**GitHub 기여 기록:** 팀 전체 **77건**의 PR 중 **32건**을 작성했으며, 작성한 PR 중 **27건이 병합**되었습니다. 이 수치는 PR 작성 건수이고 코드 작성량이나 팀 전체 개발 지분을 뜻하지 않습니다.

### 기억에 남는 문제 해결

**화면 전환과 오디오 재생 순서**  
챕터 이동 중 효과음이 늦게 재생되거나 빠른 연속 클릭으로 이벤트가 중복 실행되는 문제를 다뤘습니다. 효과음을 미리 준비해 재사용하고, 이동 버튼의 중복 입력을 막으면서 화면 전환 타이밍을 조정했습니다. ([PR #69](https://github.com/taenoll/EST-Project02/pull/69))

**스크롤이 없는 화면의 진행 처리**  
짧은 스토리에서는 스크롤 이벤트가 발생하지 않아 다음 버튼이나 음성 전환이 의도대로 작동하지 않는 문제를 수정했습니다. 실제 스크롤이 필요한지 확인하고, 스크롤 위치 및 음성 종료 이벤트에 따라 흐름을 분기했습니다. ([PR #71](https://github.com/taenoll/EST-Project02/pull/71))

**최종 통합과 배포 후 수정**  
챕터별 작업을 최종 브랜치로 통합하고, 이후 이미지 경로와 챕터 오류를 수정했습니다. 다수 파일이 변경된 통합 PR은 팀 전체 작업의 집계이며, 전체 코드를 한 사람이 작성했다는 의미는 아닙니다. ([PR #74](https://github.com/taenoll/EST-Project02/pull/74), [PR #75](https://github.com/taenoll/EST-Project02/pull/75))

## 03. 기술 스택

| 기술 | 실제 활용 |
| --- | --- |
| HTML5 / CSS3 | 게임 화면·모달·인벤토리 UI, 미디어 쿼리와 반응형 배치 |
| JavaScript (ES6+) | DOM 조작, 이벤트 처리, 게임 진행 및 퍼즐 로직 |
| ES Modules | 데이터·상태·화면 로직의 모듈화 |
| LocalStorage | 진행 상태 저장 및 이어하기, 데모 회원 정보 저장 |
| HTML Audio API | BGM·효과음·음성 재생 및 타이밍 제어 |
| Git / GitHub | 기능별 브랜치, Pull Request, 병합 및 오류 수정 이력 |

별도의 프레임워크나 빌드 도구 없이 실행하는 정적 웹 프로젝트입니다.

## 04. 팀 전체 주요 기능과 구조

아래는 **팀 프로젝트 전체의 구현 결과**이며, 모든 기능을 한 사람이 담당한 것은 아닙니다.

| 기능 | 구현 방식 |
| --- | --- |
| 오브젝트 조사 | 대상 ID와 데이터 조회, 최초 조사 여부 및 보상 조건 분기 |
| 대사 시스템 | 대사 순차 출력과 완료 콜백, 화면 전환 중 중복 입력 제한 |
| 인벤토리 | 아이템 보유 상태, 추가·조회 및 공통 모달 표시 |
| 퍼즐·힌트 | 숫자 퍼즐 정답 판정, 단계별 힌트 선택 및 기록 |
| 게임 상태 저장 | `gameState`를 JSON으로 저장하고 이어하기에서 화면 복원 |
| 공통 UI | 모달, 메뉴, 챕터 이동 확인 화면과 효과음 연결 |
| 게임 오디오 | BGM, 효과음, 프롤로그 음성 및 ON/OFF 제어 |
| 로그인·회원가입 데모 | 브라우저 LocalStorage만 사용하는 학습용 UI |

### 조사부터 챕터 이동까지의 흐름

```text
조사 대상 클릭
  → 대상 데이터 조회
  → 조사 여부 확인 및 기록
  → 대사 출력 / 아이템 획득
  → 인벤토리·화면 갱신
  → 퍼즐 조건 충족 여부 확인
  → 정답 판정과 보상 처리
  → 이동 확인·효과음 → 다음 챕터
```

### 코드 구조

- `js/data/` — 조사 대상, 아이템, 퍼즐 관련 데이터
- `js/game/` — 조사, 인벤토리, 퍼즐, 힌트, 대사, 메뉴, 오디오 로직
- `js/dom/` — 모달과 각종 UI 렌더링·이벤트 연결
- `js/scenes/` — 프롤로그, 챕터 1~3, 엔딩 화면
- `js/state/` — 공통 진행 상태 및 저장·복원
- `css/` — 공통 및 화면별 스타일
- `assets/` — 이미지·오디오 등 정적 리소스

## 05. 실행 방법

ES Modules를 사용하므로 HTML 파일을 더블 클릭(`file://`)하기보다 **로컬 정적 서버**를 실행해 주세요.

**방법 A — VS Code Live Server**
1. 저장소를 클론하고 VS Code에서 폴더를 엽니다.
2. 루트 `index.html`에서 **Open with Live Server**를 실행합니다.
3. 브라우저에서 게임을 시작합니다.

**방법 B — Python 정적 서버**

```bash
python -m http.server 8000
```

그다음 브라우저에서 `http://localhost:8000`에 접속합니다.

> **데모 인증 관련 주의:** 로그인·회원가입 기능은 서버 인증이 아닌 학습용 기능입니다. 비밀번호를 포함한 정보가 LocalStorage에 저장되므로 **실제 비밀번호나 개인정보를 입력하지 마세요.**

## 06. 팀원과 협업

| GitHub | 주요 담당 범위 |
| --- | --- |
| [taenoll](https://github.com/taenoll) | 초기 구조, 공통 조사·모달·메뉴, CH1 퍼즐·상태·연출, 오디오, 최종 통합·배포 오류 수정 |
| [dusml](https://github.com/dusml) | 인벤토리, 저장·이어하기, 타이틀·프롤로그·엔딩, 로그인 데모 |
| [becca202420](https://github.com/becca202420) | CH2, 아이템 연동, 힌트 및 퍼즐 공통 함수 |
| [gksd222-dev](https://github.com/gksd222-dev) | 대화창, CH3, 챕터 전환 함수, 엔딩 연결 |

담당 범위는 GitHub PR과 기존 프로젝트 문서를 토대로 정리한 **주요 기여 요약**이며 공동 작업·수정 내용이 포함될 수 있습니다.

## 07. 화면 미리보기

아래는 실제 게임에 사용한 **배경 리소스**입니다. 완성된 플레이 UI의 스크린샷과는 구분됩니다.

| CH1 · 병실 | CH2 · 간호사실 |
| --- | --- |
| ![CH1 병실 배경](./assets/images/backgrounds/chapter1-room.png) | ![CH2 간호사실 배경](./assets/images/backgrounds/chapter2-room.png) |

![CH3 원장실 배경](./assets/images/backgrounds/chapter3-room.png)

> **향후 보완:** 실제 플레이 화면·기능 시연 GIF와 접속 가능한 배포 주소가 확인되면 추가할 계획입니다.

## 08. 알려진 한계 및 개선 과제

- LocalStorage 기반 회원 기능은 실제 서버 인증을 대신하지 못합니다.
- 저장 데이터에 대한 형식 검증 및 JSON 파싱 예외 처리를 강화할 수 있습니다.
- 챕터 재시작·이어하기 시 아이템·힌트 상태 복원 규칙을 더 일관되게 정리할 수 있습니다.
- 향후 반응형·접근성 점검과 자동화 테스트를 추가할 수 있습니다.

## 09. 리소스 및 이용 안내

- 폰트: **Cinzel**, **Noto Serif KR** ([Google Fonts](https://fonts.google.com/)).
- 프로젝트에 사용된 이미지와 음원은 **무료 이용이 허용된 외부 리소스**를 활용했으며, 일부 이미지는 **ChatGPT의 이미지 생성 기능**을 통해 제작했습니다. 외부 리소스의 이용 및 출처 표기 조건은 각 제공처의 라이선스를 따릅니다.
- 별도 공개 라이선스가 확인되지 않는 한 저장소의 코드·리소스를 임의로 재배포하거나 상업적으로 재사용할 수 있다고 보장하지 않습니다.
