# 작업·검증 이력 (2026-10-29 ~ 11-02)

끝낸 계획과 지난 검증 기록이다. 현재 상태는 [작업 현황](STATUS.md), 최신 검증은 [VERIFICATION.md](../VERIFICATION.md)에 있다. 그 이전 기록은 [2026-10 이력](2026-10-history.md)에 있다.

## 끝낸 작업

### 완료한 작업 (2026-10-29 ~ 10-30)

모든 구조 변경은 판정 동작을 바꾸지 않는 것을 원칙으로 했고, Windows PATH 수정만 의도한 동작 변경이다.

| 영역 | 내용 | 커밋 |
| --- | --- | --- |
| 안전망 | 노드 프롬프트 28종과 복구 메시지, CLI 4종의 인자·환경을 골든으로 고정. 기존 시나리오가 닿지 않던 정지 경로 2곳의 세션 상태 전체를 특성 테스트로 고정 | `67d62fd`, `e9fa7bd` |
| 버그 수정 | Windows에서 부모 환경 변수가 `Path`일 때 CLI 자식의 PATH가 node 폴더로 고정되던 결함 | `9f6f4b7` |
| 포맷 | Prettier 도입, 포맷 전후 구문 트리 동일성 검사, blame 제외 등록, `verify:platform`에 `format:check` 추가 | `c797ed0`, `d6315cd`, `30db678` |
| 런타임 구조 | `GraphRuntime.execute()`를 단계별 메서드로 분해(약 840행 → 약 110행). 정지는 `halt()`에서 부수효과를 명시. CLI별 자동화 결정을 `run_policy.ts`로 분리 | `0fa08ec` |
| 테스트 안정화 | Windows 타이밍 의존 테스트 3종 수정. 73개 서버 시나리오를 분야별 파일 4개와 공통 harness로 분할 | `7aa1bd1`, `0ddbcc4` |
| 사용성 | 실행 전 프로그램 I/O 격리 범위 안내, 연결이 없을 때 처음 실행 안내 | `f69ef8f`, `89b1650` |
| 정리 | 미사용 코드(`path_utils`, `assertSafeSessionId`, `mergeReceipts`)와 은퇴한 ignore·패키지 항목 제거. 머신 경로가 든 개발 기록을 npm 패키지에서 제외 | `fb722bb` |
| 문서 | `ARCHITECTURE.md` 신설, README·실행 조건·자율 실행·검증 기록 갱신 | `49417cb` |

2026-10-31 (브랜치 `harden/verification-gaps`, 통합 계획 0·1단계):

| 영역 | 내용 | 커밋 |
| --- | --- | --- |
| 결함 수정 | `shellMutation`이 `bash -lc 'rm x'` 등 셸 래퍼, `eval`, `{ }`, `<( )`, `xargs`, `find -delete`, `git clean`의 쓰기를 보지 못하던 결함. 셸 판정표를 먼저 고정하고 `mutation` 열의 해당 행만 변경 | `4581ccc`, `8a31c7f` |
| 안전망 | posix 호출 골든, VM 없는 프로그램 I/O 분기 골든(호출 골든 줄 커버리지 71.91% → 97.94%), 프롬프트 골든 누락 사례(줄 커버리지 100%) | `f68512c`, `f332f70` |
| VM 게이트 | 런타임 상태 판별(`ready`/`missing`/`stale`)과 `verify:vm`, Seatbelt 테스트 전제 조건. 오래된 런타임이면 실행 화면 안내도 표시된다 | `4fe97ba` |
| 실제 회귀 | 고정 시나리오 `test/real-cli/slugify`와 `scripts/real-cli-regression.js` | `319e080`, `57905e8` |

2026-10-31 (브랜치 `stage2/small-corrections`, 통합 계획 2단계):

| 영역 | 내용 | 커밋 |
| --- | --- | --- |
| 계획 오판 | 계획에 인용된 정규식(`/[^a-z0-9]+/g`, `/slugify\(/`)을 대상 밖 경로로 판정해 재작성시키던 결함. 알려진 파일 루트와 `FILE_ACCESS`는 그대로 경로로 본다 | `af805df` |
| 읽기 증거 | `&&`·`;` 읽기 묶음과 `echo`·`printf` 구분자를 인정. 종료 코드는 마지막 `;` 뒤만 증명하므로 그 앞의 읽기는 실제로 읽을 수 있는 일반 파일일 때만 인정한다. 파이프·리디렉션·다른 명령이 섞이면 인정하지 않는다 | `8f160c4` |
| VM 오류 | 대상 프로젝트가 앱 설치 폴더 안에 있으면 `errno 30` 대신 원인을 알린다. 모델 호출 전에 멈추는 것은 같다 | `3368c0d` |

2026-10-31 (브랜치 `stage3/shared-rules`, 통합 계획 3단계):

| 영역 | 내용 | 커밋 |
| --- | --- | --- |
| 역할 | 역할 집합을 `shared/node_roles.ts`로 이동. `completion`의 `invocation` 의존 제거 | `d41672d` |
| 도우미 | `obj`·`isObj`·`sha`를 `values.ts`로 통합. `node_test_worker`는 배열도 순회하고 Kilo 플러그인 코드는 CLI 프로세스 안에서 실행되므로 자체 사본을 유지한다 | `5ca7f4e` |
| 성공 판정 | `commandSucceeded` 하나로 통합. PASS 경로의 환경 오류 예외 2곳은 앞선 게이트에서 이미 걸러지므로 동작 변화 없이 제거 | `0008744`, `0f45daf` |
| 경로 포함 | `isWithin` 하나로 통합. `verification_sources`만 의도한 변경으로, Windows에서 대소문자만 다른 경로를 같은 폴더로 인정한다. 심볼릭 링크 검사는 유지하고 테스트를 추가했다 | `6ebd8bb`, `de35b8c` |
| 셸 파서 | 인용·이스케이프 처리를 `shell_scan.ts`로 통합. 판단 규칙은 파서별 유지. 판정표 diff 0, 무작위 명령 40만 개에서 이전 파서와 결과 동일 | `592b358` |
| 격리 오류 | 프로세스 내부 판정을 `IoUnavailable` 타입으로 변경. 메시지의 문자열 표식은 프로세스 경계를 위해 유지 | `6ba3c95` |

2026-10-31 (브랜치 `stage4/judge-and-runtime`, 통합 계획 4단계):

| 영역 | 내용 | 비고 |
| --- | --- | --- |
| 도달 불가 분기 | `failure`의 고아 프로세스 분기 제거. `classifyFailure`는 유지 | 정지 경로 표와 특성 테스트 주석 수정 |
| 판정 | `validateCompletion`을 옵션 객체와 순서 있는 게이트 13개로 분리. 복잡도 102 → 15 미만 | 무작위 입력 30만 건에서 이전 판정과 결과 동일 |
| 실행 루프 | `GraphRuntime.run`을 소유자 복구, 모델 재조회, 자동 복구 갱신, 방문 루프, 종단 판정으로 분리. 복잡도 79 → 15 미만 | 서버 시나리오와 특성 테스트 통과 |
| 상태 쓰기 | `status` 직접 쓰기를 `settle`로 통합(`GraphRuntime` 안). `Completion \| null \| undefined`를 `stopped`·`completed`·`undecided`로 교체 | `session_transitions.ts`의 상태 전이 함수는 그대로 |

2026-10-31 (브랜치 `stage5/invocation-prompt-supervisor`, 통합 계획 5단계):

| 영역 | 내용 | 비고 |
| --- | --- | --- |
| 호출 | `invocation.ts`를 Codex, Claude, OpenCode·Kilo 공용, Kilo 격리 모듈로 분리. `__dirname` 경로 때문에 `src/core`에 평면 배치 | 호출 골든 diff 0 |
| 프롬프트 | `buildNodePrompt`를 순서 있는 섹션 함수 10개(`prompt_sections.ts`)로, 복구 메시지를 `prompt_recovery.ts`로 분리. 문자열은 다시 감싸지 않았다 | 프롬프트 골든 diff 0 |
| 정책 재판단 | `buildInvocation`의 `c.type === "kilo"` 분기는 `run_policy`로 옮기지 않는다. 그 분기는 정책 판단이 아니라 해당 CLI만 지원하는 호출 형식이며, `prompt.ts`는 CLI 종류를 받지 않는다 | 변경 없음 |
| 감독기 | 특성 테스트 8개를 먼저 추가한 뒤 `ProcessSupervisor.run`(632행)을 `SupervisedAttempt`와 `BoundedRawLog`로 분해. `run`은 100행 미만 | 기존 감독기 테스트 수정 없음 |
| 계획 오판 | G4에서 발견: 사용 예시의 `// 결과` 주석을 대상 밖 경로로 판정해 Claude 실행이 멈췄다. 주석 표식은 경로로 보지 않고, `FILE_ACCESS`와 표식 뒤의 경로는 그대로 본다 | `c783530` |
| G4 | Claude Haiku(`claude-haiku-4-5-20251001`) 225초 `SUCCESS`, Kilo 무료 모델 225초 `SUCCESS`(VM 명령 26/26 정상, 격리 이탈 0). Kilo 실행은 주석 표식 수정 전 커밋에서 했으며 그 수정은 Kilo 경로의 판정을 좁히지 않는다 | 이전에 Kilo는 최종 승인에서 35분 제한으로 멈췄다 |

2026-10-31 (브랜치 `stage6/data-model-and-ui`, 통합 계획 6단계):

| 영역 | 내용 | 비고 |
| --- | --- | --- |
| 세션 스키마 | `programIoAudit`, `scopeAudit`을 값이 있을 때만 검사 | 저장된 실제 세션 6개(감사가 있는 시도 18개) 읽기 확인 |
| 그래프 검증 | 플래그를 표로 검사하고 오류를 항목별로 분리. 저장 시 알려진 플래그만 남긴다 | 저장 순서 유지 |
| 실행 진단 | `authoredNodeTests`에 `verificationContract`가 없으면 서버에서 차단 | 의도한 변경. 화면에서만 맞추던 규칙이며, 이 조합으로 저장된 그래프는 시작 전에 진단이 뜬다 |
| 공통화 | 기본 노드(`defaultNode`, 간격은 인자)와 자율 기본 플래그(`autonomousDefaults`) | |
| 파일 분리 | `resilience.ts`를 `file_lock`, `session_ownership`, `control_queue`로, `GraphInspector`를 `NodeInspector`·`GraphSettings`로, `useGraphEditor`를 `useGraphDraft`·`graphLibraryActions`·`graphNodeActions`로 분리 | 저장 필드 이름 유지 |
| 문서 | [용어·제한값 사전](../GLOSSARY.md) 추가, `VERIFICATION.md`를 최신 기록과 [이력](2026-10-history.md)으로 분리하고 머신 경로 제거 | |

2026-10-31 (브랜치 `stage7/usability`, 통합 계획 7단계):

| 과제 | 결과 |
| --- | --- |
| 화면 전환 지연 | 메뉴에 마우스를 올리거나 포커스하면 해당 화면을 미리 불러온다. 초기 번들 제한 E2E는 그대로 통과 |
| CLI 찾기 | **설치된 CLI 찾기** 버튼을 눌렀을 때만 CLI 4종을 PATH에서 찾아 경로를 보여 준다. 링크를 따라간 버전별 경로가 아니라 PATH 항목을 제안해 CLI를 업데이트해도 연결이 깨지지 않는다. CLI를 실행하지 않고, 등록은 항목별로 직접 누른다. 자동 스캔 없음 원칙 유지 |
| 캔버스 휠 | 현재 동작을 유지하고 과제 종료 |

통합 계획은 이 단계로 끝났다.

### 후속 계획 (2026-10-31 ~ 11-01, 완료)

프로젝트 재분석에서 나온 약점을 고쳤다. 단계마다 PR을 만들어 CI 통과 후 병합했다. 라이선스는 MIT로 정했고, Codex는 G4 제외를 유지했다.

| 단계 | 내용 | 결과 | PR |
| --- | --- | --- | --- |
| 0 | 문서 갱신, CI 중복 실행 제거 | 완료 | #25 |
| 1 | 서버와 화면이 있는 고정 시나리오로 기본 자율 프리셋을 실제 모델로 실행 | Claude·Kilo `SUCCESS`. 드러난 결함은 [VERIFICATION.md](../VERIFICATION.md)에 기록 | #29 |
| 2 | 제어 큐 ack 실패, 재시작 복구, 잠금 가드 회수 | 완료 | #26 |
| 3 | 읽기 전용 역할의 숨은 파일 변경 판정 | 완료 | #27 |
| 4 | `MutationTracker.observe`, `evidenceGates`, `judge` 분해 | `observe` 복잡도 9, 게이트와 `judge` 15 이하, `runtime.ts` 1,200행 미만. 무작위 40만 건에서 이전과 결과 동일 | #30 |
| 5 | VM 테스트의 PR 강제, 실제 CLI 최종 재실행 | [작업 현황](STATUS.md)의 남은 위험 참고 | #28, #31~#45 |

### 남은 항목 수정 계획 (2026-11-02, 완료)

Claude 기준 계획 뒤에 남은 항목을 모두 다뤘다. 설계 결정으로 이전 버전 호환을 없앴고, 마이그레이션은 두지 않았다.

| 단계 | 내용 | 결과 | PR |
| --- | --- | --- | --- |
| 호환 제거 | 세션 `stateVersion` 4, 필수 필드와 플래그 강제 | 읽을 수 없는 세션과 그래프는 목록에서 빠지고 파일은 남는다 | #55, #60 |
| 1 | `localhost`, 등록 시 모델 조회, 백그라운드 명령 표시, `npm audit` | 완료. audit 0건 | #56 |
| 2 | 샌드박스의 긴 테스트 | 터미널·`ps` 거부를 처리. 샌드박스를 켠 중간 규모 과제 3회 모두 `SUCCESS` | #56 |
| 3 | 검증 강화 | 어댑터 사전 검사, 약한 테스트 안내 | #57 |
| 4 | 코드 정리 | 큰 파일 3개 분해, 테스트 3개씩 동시 실행으로 Windows CI 6~7분(목표 6분 이하는 일부만 충족) | #57, #58 |
| 5 | 구조 변경 | 플래그 3개 제거, `src/core` 6개 폴더 | #58, #61 |
| 6 | 작은 기능 | 금액 한도, 화면 영어 지원 | #58 |
| 7 | 병렬 | 구현 노드의 병렬 작업 | #59 |
| 8 | 격리 | Claude 명령 VM 실행, Linux Podman | #60 |
| 9 | 다른 CLI와 최종 표본 | 표본 10회 모두 `SUCCESS`. Codex·Kilo 일부 통과, OpenCode 미검증. [VERIFICATION.md](../VERIFICATION.md) 참고 | #62 |

계획과 달라진 것:

- **병렬 범위.** 노드 전체가 아니라 구현 노드의 작업만 병렬이다. 그 뒤의 일반 시도가 판정받으므로 기존 검증 순서를 건드리지 않는다.
- **하지 않은 것.** 저장 필드 이름 변경(바꿀 이름을 찾지 못함), CLI fixture 3종 통합(역할이 다름), 샌드박스 밖 검사 옵션(격리를 약화시키고 필요가 없어짐), Windows 격리(호스팅 실행기에서 검증할 수 없음).
- **영어 범위.** 화면과 `README.en.md`만이다. 실행 중 사유, 프롬프트, `docs/`는 한국어다.
- **표본 수.** 시나리오별 10회 계획을 5회로 줄였다. 작은 시나리오 1회의 보고 비용이 약 $5~6이다([VERIFICATION.md](../VERIFICATION.md#최종-표본)의 기록).

### Claude 기준 완료 계획 (2026-11-02, 완료)

다른 CLI 검증을 범위에서 빼고 Claude 통과만을 완료 기준으로 정한 계획이다. Codex·OpenCode·Kilo 검증과 VM 게이트의 자기 신고는 범위에서 뺐다.

| 단계 | 내용 | 결과 | PR |
| --- | --- | --- | --- |
| 1 | 산출물과 쓰지 않는 VM 이미지 정리 | 완료 | |
| 2 | 테스트 안정화 | Windows·macOS 전체 테스트 각 5회, 실패 0건. 저장 쓰기 실패가 워커를 죽이던 결함을 찾아 수정 | #50, #51 |
| 3 | `main` 브랜치 보호 | 필수 검사 5개, 관리자 포함, PR 필수, 강제 푸시·삭제 금지 | |
| 4 | 앱의 Claude 권한 경로 | 앱이 도구 허용 목록과 샌드박스 설정을 넘긴다. 회귀 스크립트의 임시 래퍼 제거 | #52 |
| 5 | 화면에서 실제 실행 | ask 모드에서 수동 개입 없이 `SUCCESS`, 콘솔 오류 0건 | |
| 6 | 중간 규모 프로젝트 실행 | 7번째 시도에서 샌드박스를 끄고 `SUCCESS`. 드러난 결함은 #53에서 수정. 샌드박스를 켠 실행은 그 뒤 해결([VERIFICATION.md](../VERIFICATION.md)) | #53 |
| 7 | 최종 표본과 문서 | 두 시나리오 표본 모두 `SUCCESS`. [VERIFICATION.md](../VERIFICATION.md) 참고 | #62 |

## 검증 기록

### 셸 변경 판정 수정·검증 공백 보강과 실제 회귀 — 2026-10-31

브랜치 `harden/verification-gaps`, 검증 커밋 `57905e8`, macOS 26.6.2 arm64 / 공식 Node 24.22.2. 이 브랜치는 원격 CI를 실행하지 않았다.

`shellMutation`만 `canonicalCommand`를 거치지 않아 `bash -lc 'rm x'`를 파일 변경으로 보지 못했다. 먼저 73개 입력의 판정표(`shell_judgment.test.ts`)로 현재 동작을 고정했고, 수정 후 달라진 값은 `mutation` 열의 의도한 행뿐이다. `node -e`, `python -c` 같은 인터프리터 코드와 `xargs -I {} sh -c '...'`는 알려진 한계로 표에 남겼다.

| 검사 | 결과 |
| --- | --- |
| `verify:platform` | 10단계 통과. 단위 340개 중 338 통과·0 실패·Windows 전용 2 건너뜀, tooling 10/10, 실행기, pack:check 86파일, pack:smoke, audit high 이상 0건 |
| `verify:browser` | Chromium 25/25 (이전 실행은 Node 25.2.1에서도 25/25) |
| `verify:vm` | Apple container 1.6.0에서 16/16, 건너뜀 0. 런타임을 가리면 실패하는 것도 확인 |
| 호출 골든 | posix 16개 생성, 임시 경로와 환경 변수를 바꿔도 동일. 줄 커버리지 71.91% → 97.94%. Ubuntu 일치는 미확인 |
| Homebrew Node 25.2.1 | Seatbelt 8개를 사유와 함께 건너뜀. 실패 0 |

`npm audit`은 운영 의존성에 moderate 3건(`@fastify/static` → `glob` → `minimatch`)을 보고한다. 기준이 high라 통과한다.

#### 실제 CLI 회귀 (`test/real-cli/slugify`)

실제 모델을 호출했다. Codex는 범위에서 제외했다.

| 실행 | 모델 | 결과 |
| --- | --- | --- |
| Claude Code 2.1.223 | `claude-haiku-4-5-20251001` | 145초, 수동 개입 없이 자연 **SUCCESS**. 계획 재시도 1회 외 모든 역할 1회 통과, 읽기 전용 역할 오탐 없음 |
| Kilo 7.4.23 + VM | `kilo/kilo-auto/free` | 35분 시간 제한으로 중지 **STOPPED / NOT_SUCCESS**. 계획~검토는 통과했고 최종 승인에서 반복 실패. 서명 VM 명령 25/25 완료, 미래핑·미확정·서명 오류 0, 컨테이너 전부 삭제 |

첫 Kilo 실행은 대상을 저장소 안에 두어 VM 마운트가 실패했고, 모델 호출 전에 `BLOCKED`로 멈췄다(스크립트 수정 `57905e8`). 세션 종료 후 관련 프로세스와 VM 잔류는 없었다.

두 실행에서 드러난 제품 문제는 STATUS.md 2단계에 올렸다. 자율 계획의 외부 경로 검사가 정규식을 경로로 오판했고, 최종 승인 모델의 `cat a; echo x; cat b`는 읽기 증거로 인정되지 않아 같은 실패를 반복했다.

### 통합 계획 2~5단계 후 실제 CLI 재실행 — 2026-10-31

macOS 26 arm64, 공식 Node 24.22.2. 고정 시나리오 `test/real-cli/slugify`, 결과는 `artifacts/real-cli/`(저장소에 포함하지 않음).

| 실행 | 결과 |
| --- | --- |
| Claude Haiku 1차 (`c9b9a74`) | `PAUSED`, 130초. 계획의 사용 예시 `// → "hello-world"`를 대상 밖 경로로 오판해 계획 단계에서 3회 반려 |
| Claude Haiku 2차 (`c783530`, 주석 표식 수정) | `SUCCESS`, 225초, 수동 개입 없음 |
| Kilo 무료 모델 (`c9b9a74`) | `SUCCESS`, 225초. VM 명령 26/26 완료, 미래핑·미확정·잘못된 receipt 0, 컨테이너 모두 삭제 |

이전 기준선과 비교: Kilo는 35분 제한으로 최종 승인에서 멈췄고, 2단계의 읽기 묶음 인정 후 처음으로 `SUCCESS`에 도달했다. Codex는 범위에서 제외했다.

### 통합 계획 6·7단계와 앱 실행기 — 2026-10-31

macOS 26 arm64, 공식 Node 24.22.2. 6·7단계 이후 실제 모델은 호출하지 않았으며, 코드 변경 후의 실제 CLI 재실행은 후속 계획에서 한다.

| 검사 대상 | 결과 |
| --- | --- |
| 6단계 (`stage6/data-model-and-ui`) | 저장된 실제 세션 6개, 감사가 있는 시도 18개를 새 스키마로 읽음. Windows CI에서 드러난 첫 출력 1초 제한은 Windows만 3초로 수정 |
| 7단계 (`stage7/usability`) | `verify:platform`: 단위 360개 중 358 통과·0 실패·Windows 전용 2 건너뜀. `verify:browser` 27/27, `verify:vm` 17/17. CLI 찾기는 실제 앱에서 버전별 경로를 제안하는 문제를 발견해 PATH 항목을 제안하도록 고쳤고, 수정 후에는 서버 테스트로 확인 |
| 앱 실행기 (PR #24) | `verify:platform` 통과(실행기 5/5), `verify:browser` 27/27, `verify:vm` 17/17, CI 8/8. 실제 앱을 열어 실행기와 서버 프로세스가 공식 Node로 시작하고 앱 종료 후 포트가 닫히는 것을 확인 |

### 기본 자율 프리셋의 실제 실행 — 2026-10-31

고정 시나리오 `test/real-cli/tiny-web`, 프리셋 플래그를 그대로 두고 실행했다. 처음으로 브라우저 검증까지 포함한 실제 모델 실행이다. 계약에 `npm test`를 넣은 실행이 없어 자체 Node 테스트 경로(`nodeTests`)는 이 시나리오에서 아직 지나가지 않았다.

| 실행 | 결과 | 드러난 문제와 처리 |
| --- | --- | --- |
| Claude 1차 | `PAUSED`, 380초 | Claude가 신뢰하지 않은 임시 폴더에서 허용 목록을 무시해 쓰기가 거부됐다. 원인이 "`[PHASE_DONE]` 필요"로 표시되던 것을 고쳐 거부된 파일을 알리고 대기한다. 회귀 스크립트는 허용 목록을 CLI 인자로 넘긴다 |
| Claude 2차 | `PAUSED`, 250초 | 계약 예시에 웹 필수 항목이 없고 검사기가 한 번에 하나씩만 알려 시도를 모두 썼다. 예시를 완전하게 하고 빠진 항목과 정확한 명령을 한 번에 알린다 |
| Claude 3차 | `WAITING_USER`, 235초 | 거부된 Bash까지 쓰기 거부로 세어 불필요하게 멈췄다. 파일 도구만 세도록 좁혔다 |
| Claude 4차 | `PAUSED`, 720초 | 구현 역할이 띄운 서버가 CLI 종료 후 살아남아 포트 3000을 잡았고, 테스트 6회가 `EADDRINUSE`로 실패했다. 소유 프로세스 보호가 켜진 그래프는 CLI가 남긴 프로세스를 종료한다 |
| Claude 5차 | `WAITING_USER`, 195초 | Claude Code의 Bash 샌드박스가 Chromium 시작을 막았고 앱은 환경 제약으로 바르게 분류했다. 회귀 스크립트에서 플랫폼 브라우저 명령만 샌드박스 밖으로 뺐다. 사용자 설정은 바꾸지 않았다 |
| **Claude Haiku 6차** (`232f49f`) | **`SUCCESS`, 205초** | 수동 개입 없이 모든 역할이 첫 시도에 통과. 인수 검사와 실제 Chromium 브라우저 검사 종료 코드 0 |
| **Kilo 무료 모델** (`232f49f`) | **`SUCCESS`, 535초** | 수동 개입 없음. VM 명령 65/65, 미래핑·미확정·잘못된 receipt 0, 컨테이너 모두 삭제. 테스트 준비 실패 1회와 검토 읽기 증거 보완 1회는 자동 수정 |

### 후속 계획 최종 재실행 — 2026-11-01

기준은 `main` `d114582`이다. 그 뒤 #41(테스트 설정)과 #42(플랫폼 중단 판정)가 병합됐고, `f1a89b8`의 CI는 모두 성공했다. 로컬(macOS 26 arm64, 공식 Node 24.22.2) 결과는 다음과 같다.

| 검사 | 결과 |
| --- | --- |
| `verify:platform` | 도구 12/12, 단위 381개 중 379 통과·0 실패·Windows 전용 2 건너뜀, 실행기 5/5 |
| `verify:browser` | 27/27 |
| `verify:vm` | 17/17, 건너뜀 0 |

실제 모델 실행의 시나리오 `tiny-web-tests`는 `tiny-web` 목표에 "npm test runs the project's own node tests"를 더한 것으로, 통과하려면 `verify-browser`와 `verify-node-tests`가 모두 실행되어야 한다. Claude 결과는 #37을 포함한 코드(`bd10d0a`)와 #39까지 합친 최종 코드(`3775bdf`)의 실행을 합한 것이다. 둘 사이의 차이는 테스트 코드(#38)와 경로 검사의 문맥 판별(#39)뿐이다.

| 모델 | `tiny-web` | `tiny-web-tests` |
| --- | --- | --- |
| Claude Haiku | **`SUCCESS`, 2회 모두**, 240초·290초 | **5회 중 4회 `SUCCESS`, 495~765초.** 실패한 1회는 잠긴 어댑터를 수정해 `BLOCKED`(926초) |
| Kilo 무료 모델 | **`SUCCESS`, 165초** (최종 코드). VM 명령 28/28 정상, 미래핑·미확정·잘못된 receipt 0, 컨테이너 모두 삭제. 이전 시도 3회는 무료 사용량 제한으로 정지 | 통과 못함. 최종 코드 3회: 구현 단계 시간 예산 소진 `PAUSED`(2186초, VM 명령 50/50), 어댑터 오류 후 `BLOCKED`(1160초, 아래 참고), 무료 사용량 제한 `PAUSED`(580초, VM 명령 20/20). `f1a89b8`에서 3회 더 시도했지만 모두 무료 사용량 제한으로 `PAUSED`(VM 명령 전부 정상) |

**실제 모델이 `nodeTests` 경로를 처음으로 끝까지 통과했다.** 성공한 실행에서 `npm test`, `verify-node-tests`, 인수 검사, `verify-browser`의 종료 코드가 모두 0이었고, 넣은 결함은 필수 케이스 `behavior:boundary`의 assertion이 잡았다. 다만 표본은 5회이고 1회는 실패했다.

Kilo는 `nodeTests` 경로를 통과한 적이 없다. 무료 모델로 시도한 결과이며, 유효한 `nodeTests` 계약까지는 작성했다. G4의 Kilo 기준(격리 이탈 0건)은 아래 한 건을 포함해 충족했다.

Kilo의 `BLOCKED` 1회는 잘못된 receipt 2건으로 집계됐지만 격리 이탈은 아니다. 모델이 `ls -la`와 `find . -type f | sort`를 동시에 실행했고, 테스트 역할 정책이 `find`를 거부하며 CLI를 종료했다. VM 안의 `ls -la`는 시작 receipt만 남기고 VM과 함께 정리되어 "종료 서명 없는 VM"과 "호출 기록 없는 receipt"로 세어졌다. 증거가 실제로 불완전하므로 안전한 쪽으로 멈춘 것이다. #42가 플랫폼이 끝낸 명령을 `interruptedCommands`로 구분하도록 고쳤다. #42 코드의 실제 Kilo `tiny-web`은 `SUCCESS`(460초, VM 명령 47/47)였지만 이 경로가 실제 모델에서 다시 발생하지는 않아, 그 경로는 실제 VM과 가짜 CLI로만 검증됐다. 이후 [플랫폼 중단과 VM receipt 구분](#플랫폼-중단과-vm-receipt-구분--2026-11-01)에서 이 경우를 구분했다.

이 재실행에서 드러나 고친 문제:

| 문제 | 처리 |
| --- | --- |
| 계획의 "fetch `/`", "serves index.html on `/` with 200"을 파일시스템 루트 접근으로 판정해 계획을 거부 | 이런 문맥의 맨 `/`를 라우트로 인정(#32, #39). 이름 있는 경로, 명시적 `FILE_ACCESS`, 알려진 파일 루트는 계속 보고한다 |
| **거짓 성공.** 목표가 `npm test`를 요구했는데 모델이 계약에서 빼고, 리뷰가 `package.json`만 읽고 승인해 `npm test`를 한 번도 실행하지 않은 채 `SUCCESS` | 필수 요구사항이 `npm test`를 명시하면 그 검사가 없는 계약의 잠금을 거부(#33) |
| 계약 오류가 "version/보호 파일/검사 목록"으로 뭉쳐 모델이 시도 8번을 소진 | 항목별 문구로 분리(#34) |
| 모델이 `nodeTests`의 두 검사를 잘못 연결하고 고치지 못함 | 예시 계약에 완전한 구성을 넣고 오류에 정확한 명령을 명시(#35) |
| **복구 불가.** 잘못된 `browser.json`이 잠긴 뒤 고치려다 `BLOCKED` | 잠금 시점에 검증해 잠기기 전에 거부(#37) |
| 어댑터가 `relativeProductionFile` 키를 그대로 반환 | 맵의 형태와 동작하는 예시를 프롬프트에 표시. 예시는 테스트가 실제 검증기로 실행한다(#37) |
| 결함을 하위 테스트에서 잡았는데 "감지 못함"을 반복 | 규칙은 유지하고, 오류에 실패한 케이스와 조건을 명시(#37) |
| 회귀 스크립트가 자동 복구를 재개하지 않아 3903초 대기 | 코디네이터 모니터를 시작(#36) |
| Windows PTY 테스트 간헐 실패 | #31의 진단(픽스처 종료 시점)은 불충분했고 같은 실패가 다시 났다. 측정 결과 winpty 60회 중 1회, 제품이 쓰는 ConPTY 120회 중 0회, 240회 모두 비밀값 유출 0. 제품과 같은 전송 방식으로 시험하도록 변경(#38). 차이가 1건뿐이라 확정적이지는 않다 |
| macOS 실행기 테스트의 패키지 설치 대기 초과 | 제한 상향(#38) |

처음에 의심한 Bash 도구 시간 제한은 원인이 아니었다. 재현한 실행에서 `verify-node-tests`는 약 20초 만에 끝났고, 실패 사유는 위 표의 계약과 어댑터 문제였다. `exit unknown`은 Claude Bash가 `Exit code 1`로 실패한 실행에서도 표시되는 것을 확인했다. 실패한 호출의 종료 코드가 영수증에 남지 않는 것으로, 실패 판정 자체는 맞지만 문구는 원인을 가린다. 고치지 않고 남겨 둔다.

디스크 여유가 0에 가까워진 시점에 Claude 실행의 워커가 죽어 `PAUSED`가 된 일이 한 번 있었다. 모니터는 lease 만료 후 바르게 멈췄고 자식 프로세스도 남지 않았다. 산출물에 `ENOSPC` 기록은 없어 원인은 추정이다.

### 플랫폼 중단과 VM receipt 구분 — 2026-11-01

테스트 역할의 Kilo가 `ls -la`와 거부되는 `find`를 동시에 실행하면, 정책 중단으로 끊긴 `ls -la`의 서명된 시작 기록 때문에 `invalidReceipts: 2`로 `BLOCKED`가 됐다. 위험과 조건은 [실행 구조](../ARCHITECTURE.md#플랫폼이-끝낸-vm-명령)에 있다. macOS 26 arm64, 공식 Node 24.22.2, Apple container 1.6.0.

| 검사 | 결과 |
| --- | --- |
| `verify:platform` | 10단계 통과. 단위 409개 중 407 통과·0 실패·Windows 전용 2 건너뜀, 도구 12/12 |
| `verify:vm` | 45/45, 건너뜀 0 (하위 사례 15개와 이번에 추가한 실제 VM 시나리오 5개 포함) |
| `verify:browser` | 실행하지 않음. 화면 코드 변경 없음 |
| 실제 모델 | 실행하지 않음 |

실제 VM 시나리오: 브로커가 VM 실행 중 또는 생성 중에 강제 종료된 경우, 브로커가 살아남아 VM을 직접 지운 경우, 플랫폼 중단 없이 VM이 남은 경우(계속 무효), 병렬 `ls -la`와 거부된 `find`로 CLI를 끝낸 경우. 중단 뒤에는 VM이 남지 않고, 늦게 시작한 브로커는 VM 없이 125로 끝나며, 끊긴 명령의 늦은 쓰기도 일어나지 않았다.

안전 조건을 빌드 결과에서 하나씩 빼 보았고(중단 표시 무시, VM 클라이언트 대기 생략, CLI 종료 미확인 허용, 시작 시각 검사 생략, 모르는 VM 허용), 다섯 경우 모두 테스트가 실패했다.

실행 중 드러난 것: 시작 기록 직후에는 VM이 아직 목록에 없다. 그래서 목록만 비었다고 믿지 않고 `container run` 클라이언트가 끝날 때까지 기다린다.

### Claude Haiku 5.5 실제 실행 — 2026-11-01

Kilo 무료 모델의 사용량 제한이 계속되어, `tiny-web-tests`를 Kilo 대신 `claude-haiku-5-5`로 실행했다. 모델 별칭 `haiku`를 `ANTHROPIC_DEFAULT_HAIKU_MODEL`로 고정했고, 응답 모델이 `claude-haiku-5-5`임을 시도 기록에서 확인했다.

| 코드 | `tiny-web` | `tiny-web-tests` (`nodeTests` 포함) |
| --- | --- | --- |
| `cb6a105` | 1회 `PAUSED` | 3회 중 2회 `SUCCESS` |
| `4264b83` (#44) | **3회 모두 `SUCCESS`**, 315~530초 | 3회 중 2회 `SUCCESS` |
| `9657dc8` (#45, 최종) | 재실행 안 함 | **3회 모두 `SUCCESS`**, 470~590초 |

`SUCCESS`인 실행은 모두 `npm test`, `verify-node-tests`, 인수 검사, `verify-browser`의 종료 코드가 0이고, 검증기 보고서가 `allPassed: true`이며, 넣은 결함을 필수 케이스의 assertion이 잡았다.

멈춘 실행에서 드러나 고친 문제:

| 문제 | 처리 |
| --- | --- |
| 맨 `AGENT_REPORT` 아래의 목록을 JSON으로 읽어 정상 완료를 3회 거부 | 목록은 요약으로 간주. `verdict: BLOCKED`를 말하면 계속 거부(#44) |
| `Invalid own Node scope/...`가 틀린 항목을 말하지 않아 모델이 `BLOCKED`를 보고 | 범위 오류를 항목별로 표시. 판정 기준은 그대로(#44) |
| "requests `/no-such-page`", "`/nope` returns 404"를 외부 경로로 판정해 계획 거부 | HTTP 문맥으로 인정. 알려진 파일 루트와 `FILE_ACCESS`는 계속 보고(#45) |

**이 결과의 범위:** 프로그램 I/O 격리는 Kilo 경로에서만 동작하므로 Claude 실행은 VM을 쓰지 않는다. Haiku 5.5의 통과는 자율 프리셋과 `nodeTests` 경로를 증명할 뿐 VM 격리를 증명하지 않는다. VM 경로의 실제 모델 증거는 Kilo의 `tiny-web` `SUCCESS`와 위의 VM 명령 기록이다. Kilo 무료 모델이 `nodeTests`를 통과한 적은 여전히 없다.
