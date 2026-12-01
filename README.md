# THE WITNESS

> 기억의 조각을 모아, 사건의 진실을 밝혀라.

**Point & Click · 미스터리 방탈출 웹게임 · 4인 팀 프로젝트**


![THE WITNESS 타이틀 배경](./assets/images/backgrounds/title-bg.png)


**🎮 [THE WITNESS 플레이하기](https://taenoll.github.io/EST-Project02/)**

[📂 GitHub 저장소](https://github.com/taenoll/EST-Project02) · [👩‍💻 개인 개발 기여](./docs/taenoll-contribution.md) · [🔀 최종 통합 PR #74](https://github.com/taenoll/EST-Project02/pull/74)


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

> 프로젝트 전체의 구현 결과와 개인 담당 범위를 구분해 소개합니다. 팀원별 주요 역할을 먼저 살펴보고, 자세한 개인 작업 기록은 별도 문서로 확인할 수 있습니다.

## 02. 팀 구성 및 역할

4인 팀이 챕터별 화면과 공통 기능을 나누어 개발하고, GitHub 브랜치와 Pull Request로 코드를 통합했습니다.

| 팀원 (GitHub) | 주요 담당 범위 |
| --- | --- |
| [taenoll](https://github.com/taenoll) | 초기 구조 구성, 조사·공통 모달·메뉴, CH1 퍼즐·상태·연출, 오디오, 최종 통합·배포 오류 수정 |
| [dusml](https://github.com/dusml) | 인벤토리, 상태 저장·이어하기, 타이틀·프롤로그·엔딩 화면, 로그인·회원가입 데모 |
| [becca202420](https://github.com/becca202420) | CH2, 아이템 연동, 힌트 및 퍼즐 공통 함수 |
| [gksd222-dev](https://github.com/gksd222-dev) | 대화창, CH3, 챕터 전환 함수, 엔딩 연결 |

위 표는 GitHub PR 및 기존 프로젝트 문서에 기반한 **주요 담당 범위**로, 공동 수정·통합 작업이 포함될 수 있습니다.

## 03. 팀 전체 주요 기능과 구조

아래는 **4인 팀 전체의 구현 결과**이며, 모든 기능을 한 사람이 담당했다는 의미가 아닙니다.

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

## 04. 기술 스택

| 기술 | 실제 활용 |
| --- | --- |
| HTML5 / CSS3 | 게임 화면·모달·인벤토리 UI, 미디어 쿼리와 반응형 배치 |
| JavaScript (ES6+) | DOM 조작, 이벤트 처리, 게임 진행 및 퍼즐 로직 |
| ES Modules | 데이터·상태·화면 로직의 모듈화 |
| LocalStorage | 진행 상태 저장 및 이어하기, 데모 회원 정보 저장 |
| HTML Audio API | BGM·효과음·음성 재생 및 타이밍 제어 |
| Git / GitHub | 기능별 브랜치, Pull Request, 병합 및 오류 수정 이력 |

별도의 프레임워크나 빌드 도구 없이 실행하는 정적 웹 프로젝트입니다.

## 05. 개인 기여 요약 — [taenoll](https://github.com/taenoll)

프로젝트의 초기 구조 구성부터 **공통 조사·모달 시스템, CH1 게임 진행 및 퍼즐, 오디오 연동, 최종 통합과 배포 후 안정화**를 담당했습니다.

- **공통 시스템·모듈화:** 조사 함수와 공통 모달 구현, 공통 모듈 `import` 구조 정리 ([PR #7](https://github.com/taenoll/EST-Project02/pull/7), [#8](https://github.com/taenoll/EST-Project02/pull/8), [#16](https://github.com/taenoll/EST-Project02/pull/16))
- **CH1 상호작용:** 조사 UI, 퍼즐 진행, 숫자 다이얼 UI, 인트로·힌트 상태 관리 ([PR #39](https://github.com/taenoll/EST-Project02/pull/39), [#41](https://github.com/taenoll/EST-Project02/pull/41), [#54](https://github.com/taenoll/EST-Project02/pull/54))
- **오디오·문제 해결·통합:** 이벤트 중복 방지, 화면 전환·음성 재생 타이밍 수정, 최종 브랜치 통합 및 배포 오류 수정 ([PR #69](https://github.com/taenoll/EST-Project02/pull/69), [#71](https://github.com/taenoll/EST-Project02/pull/71), [#74](https://github.com/taenoll/EST-Project02/pull/74), [#75](https://github.com/taenoll/EST-Project02/pull/75))

**PR 기록:** 팀 전체 77건 중 **32건 작성**, 이 중 **27건 병합**. PR 건수는 팀 전체 코드 작성량이나 개발 기여 비율을 뜻하지 않습니다.

**➡️ [개인 담당 기능·트러블슈팅·PR 기록 자세히 보기](./docs/taenoll-contribution.md)**

## 06. 실행 방법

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
