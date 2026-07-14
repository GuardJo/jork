# Jork

Jork는 [Fork](https://git-fork.com/)와 유사한 사용 경험을 목표로 하는 Windows/macOS 데스크톱 Git GUI입니다. 터미널 없이도 Git의 동작을 투명하고 안전하게 사용할 수 있도록 만드는 것이 목표입니다.

> Fork의 상표, 화면, 코드와 비공개 동작을 복제하지 않습니다. 공개된 Git 동작을 기반으로 Jork만의 UI와 구현을 개발합니다.

## 1. 목표와 범위

첫 정식 버전은 다음 기능을 반드시 포함합니다.

- Commit: 파일 및 hunk 단위 stage/unstage, commit, amend
- Push/Pull: remote와 upstream 선택, fetch, push, pull의 merge/rebase/ff-only 정책
- Interactive rebase: pick, reword, edit, squash, fixup, drop, 순서 변경, continue/skip/abort
- Submodules: 상태 확인, init, update, sync, add, deinit, recursive 작업

이후 Fork 수준의 일반적인 기능을 단계적으로 추가합니다.

- 저장소 open/clone/init 및 최근 저장소 관리
- commit graph, branch/tag/remote 탐색과 검색
- branch 생성·전환·삭제, merge, rebase, cherry-pick, revert, reset
- working tree/commit diff, 파일 히스토리, blame
- stash, tag, Git LFS, Git-flow, custom command
- merge conflict 편집과 외부 diff/merge 도구 연동
- SSH/HTTPS 인증, 터미널·IDE·파일 탐색기 열기

GitHub/GitLab의 PR, 이슈, CI 기능은 Git 핵심 기능이 안정된 뒤 별도 연동 모듈로 추가합니다.

## 2. 기술 스택 결정

### 권장안: Electron + React + TypeScript + 시스템 Git CLI

| 영역 | 기술 | 선택 이유 |
| --- | --- | --- |
| Desktop | Electron | Windows/macOS 패키징이 성숙하고 프로세스·파일 시스템 연동이 안정적입니다. |
| UI | React + TypeScript | 복잡한 상태 기반 UI, 가상 스크롤, 유지보수에 적합합니다. |
| Build/Package | Vite + electron-builder | 빠른 개발과 exe/dmg 패키징, 코드 서명 및 업데이트 구성이 가능합니다. |
| 상태/캐시 | Zustand + TanStack Query | UI 상태와 Git 조회 캐시를 분리하고 mutation 후 갱신하기 쉽습니다. |
| Git | 설치된 Git CLI | hooks, signing, credential helper, rebase, submodule과 가장 잘 호환됩니다. |
| App DB | SQLite | 최근 저장소와 UI 설정 등 앱 전용 metadata 저장에 적합합니다. |
| Test | Vitest + Playwright | 단위·통합·실제 데스크톱 사용자 흐름을 검증할 수 있습니다. |

Windows에서는 Git for Windows, macOS에서는 Xcode Command Line Tools 또는 Homebrew Git을 탐지합니다. 앱에 Git을 내장하면 설치는 편하지만 앱 크기, 보안 업데이트, 사용자의 hook/credential 환경 불일치 문제가 있어 초기에는 권장하지 않습니다. Git을 찾지 못한 경우 탐지 경로와 설치 방법을 안내합니다.

### 대안

| 대안 | 장점 | 단점과 판단 |
| --- | --- | --- |
| Tauri + Rust + Web UI | 설치 용량과 메모리 사용량이 작습니다. | Rust bridge 개발 난도가 높습니다. Electron이 실제 성능 기준을 넘을 때 가장 유력한 대안입니다. |
| .NET + Avalonia | Windows 성능과 네이티브 연동이 좋습니다. | 웹 UI 재사용성이 낮습니다. C# 중심 팀이거나 Windows 우선 제품일 때 적합합니다. |
| OS별 Native | 최상의 플랫폼 UX와 성능을 낼 수 있습니다. | 기능 중복과 유지보수 비용 때문에 현재 범위에는 권장하지 않습니다. |

초기에는 Electron이 기능 검증 속도와 Git 호환성 면에서 가장 현실적입니다. 성능은 런타임 교체 전에 pagination, worker parsing, 가상 목록과 캐시로 개선합니다. UI와 Git 서비스 사이에 명확한 IPC 계약을 두면 향후 Tauri로 옮겨도 화면 코드를 대부분 유지할 수 있습니다.

## 3. 전체 아키텍처

```mermaid
flowchart LR
    UI["Renderer: React UI"] -->|"typed IPC"| PRELOAD["Preload: 제한된 API"]
    PRELOAD --> MAIN["Main: application service"]
    MAIN --> QUEUE["Repository command queue"]
    QUEUE --> GIT["System Git CLI"]
    MAIN --> WATCHER["File watcher"]
    MAIN --> DB["SQLite settings/cache"]
    GIT --> REPO["Local repository"]
    WATCHER --> REPO
    MAIN -->|"result/events"| PRELOAD
    PRELOAD --> UI
```

- **Renderer:** 화면과 사용자 입력만 담당합니다. Node.js API나 임의 파일/명령 접근은 허용하지 않습니다.
- **Preload:** `git.status()`, `git.commit()`처럼 타입과 schema가 정해진 최소 API만 노출합니다.
- **Main:** 경로 검증, Git 명령 구성, 저장소별 실행 queue, 인증, file watcher, 앱 설정을 담당합니다.
- **Git service:** 명령과 인자를 분리해 `spawn`하고 stdout/stderr/종료 코드/취소 신호를 공통 형식으로 반환합니다.

Git 출력은 사람이 읽는 문자열 대신 안정적인 machine format을 사용합니다. status는 `--porcelain=v2 -z`, log는 명시적인 구분자, 경로는 NUL 구분 형식을 사용합니다. 앱의 메모리나 DB가 아니라 실제 저장소를 최종 상태로 보고, 작업이 끝날 때마다 관련 query를 갱신합니다.

### 권장 디렉터리 구조

```text
jork/
├─ apps/desktop/
│  ├─ src/main/              # Electron main, IPC, window, updater
│  ├─ src/preload/           # 제한된 renderer API
│  └─ src/renderer/          # React UI
├─ packages/
│  ├─ git-core/              # command, parser, repository state machine
│  ├─ contracts/             # IPC 타입과 validation schema
│  ├─ ui/                    # component와 theme
│  └─ config/                # 공유 TypeScript/ESLint 설정
├─ tests/fixtures/            # 임시 Git 저장소용 fixture
├─ docs/adr/                  # Architecture Decision Record
└─ package.json
```

## 4. 핵심 기능 프로세스

### 저장소 열기

1. 사용자가 폴더를 선택하거나 최근 저장소를 엽니다.
2. main process가 canonical path와 `git rev-parse` 결과로 저장소/worktree를 확인합니다.
3. Git 버전, HEAD, status, remote, submodule을 병렬 조회합니다.
4. log는 첫 page만 표시하고 스크롤할 때 추가 조회합니다.
5. `.git/index`, `HEAD`, refs와 working tree를 감시하고 debounce 후 재조회합니다.

외부 CLI나 IDE가 저장소를 변경할 수 있으므로 mutation 후뿐 아니라 file watcher event에도 실제 Git 상태를 다시 읽습니다.

### Commit

1. `status --porcelain=v2 -z`로 staged, unstaged, untracked, conflict를 분류합니다.
2. 파일 또는 hunk 선택 시 `git add`, `git restore --staged`, `git apply --cached`를 사용합니다.
3. message, author, amend/sign 옵션을 검증하고 `git commit`을 실행합니다.
4. 사용자의 hooks와 signing 설정을 그대로 존중합니다.
5. hook 실패, 빈 commit, signing 오류를 분류해 해결 행동과 함께 표시합니다.
6. 성공 후 status, HEAD, graph를 갱신합니다.

### Push/Pull

1. remote, branch, upstream, ahead/behind를 확인합니다.
2. 최초 push에는 upstream 설정을 명시적으로 확인합니다.
3. pull은 저장소 설정을 기본으로 사용하되 merge/rebase/ff-only 정책을 UI에 표시합니다.
4. 인증은 Git Credential Manager, macOS Keychain, SSH agent 등 Git의 credential helper를 사용합니다. token/password를 앱 DB나 로그에 저장하지 않습니다.
5. stderr progress를 streaming하여 표시하고 작업 취소를 지원합니다.
6. non-fast-forward, 인증, 네트워크, protected branch 오류를 구분해 복구 방법을 제공합니다.

### Interactive rebase

Interactive rebase는 독립된 상태 머신으로 관리합니다.

```mermaid
stateDiagram-v2
    [*] --> Planning
    Planning --> Running: start
    Running --> Conflict: conflict
    Running --> Editing: edit/reword
    Conflict --> Running: continue/skip
    Editing --> Running: continue
    Conflict --> Aborted: abort
    Editing --> Aborted: abort
    Running --> Completed
    Completed --> [*]
    Aborted --> [*]
```

1. 기준 commit/upstream을 선택하고 대상 commit을 나열합니다.
2. action 선택과 drag-and-drop 순서 변경 UI를 제공합니다.
3. dirty tree, detached HEAD, 이미 진행 중인 Git operation을 확인합니다.
4. 임시 sequence editor를 `GIT_SEQUENCE_EDITOR`로 지정해 UI에서 만든 todo를 Git에 전달합니다. message 편집은 `GIT_EDITOR` 보조 프로세스가 앱과 통신합니다.
5. `.git/rebase-merge` 또는 `.git/rebase-apply`와 Git 결과를 읽어 충돌/편집/완료를 판별합니다.
6. conflict 화면에서 base/ours/theirs와 working copy를 보여주고 stage 후 continue/skip/abort를 제공합니다.
7. 앱이 재시작되어도 진행 중 rebase를 탐지해 복구 화면을 제공합니다.

저장소별 rebase는 하나만 허용합니다. rebase 후 강제 push의 기본값은 `--force-with-lease`이며 별도 위험 확인을 거칩니다.

### Submodules

1. `.gitmodules`와 `git submodule status --recursive`로 경로, URL, 초기화 상태, 기록된/current commit을 표시합니다.
2. init/update/sync는 대상과 recursive 여부를 선택하게 합니다.
3. parent가 기록한 gitlink와 submodule의 dirty/ahead 상태를 별도로 보여줍니다.
4. local 변경이 손실될 수 있으면 작업을 중단하고 안내합니다.
5. submodule commit 이동 후 parent의 gitlink 변경을 일반 파일처럼 stage/commit하게 합니다.
6. URL 변경, 인증 실패, 누락 commit, nested submodule 오류를 단계별로 표시합니다.

## 5. 화면 구성

- 상단: fetch/pull/push, 현재 branch, 전역 검색, 실행 중 작업
- 좌측: workspace, local/remote branch, tag, stash, submodule
- 중앙: commit graph 또는 working tree 파일 목록
- 우측: 선택 commit metadata, 변경 파일과 diff
- 하단: 실행 명령, progress, stdout/stderr, 오류와 복구 행동
- 별도 화면: commit, clone, merge, rebase 계획, conflict resolver, 설정

command palette, 키보드 focus/shortcut, light/dark theme을 지원합니다. 색상만으로 상태를 구분하지 않고 한글·공백·긴 경로와 고해상도 화면을 초기부터 테스트합니다.

## 6. 상태와 데이터 원칙

SQLite에는 최근 저장소 path, 창/panel/theme/locale/shortcut 설정, Jork 전용 preference, 선택적 검색 index만 저장합니다. commit, branch, index, remote 등 Git 상태는 복제해 진실의 원천으로 삼지 않습니다. credential과 SSH private key도 저장하지 않습니다.

저장소별 mutation queue로 commit, pull처럼 충돌할 작업을 직렬화합니다. status/log/diff 조회는 병렬화하되 mutation 시작 시 취소하거나 끝난 뒤 재조회합니다. 모든 UI 동작은 `idle/loading/success/error/cancelled` 상태를 명시합니다.

## 7. 보안과 데이터 보호

- renderer sandbox, context isolation, strict Content Security Policy를 켭니다.
- IPC request/response를 schema로 검증하고 범용 shell/파일 IPC를 만들지 않습니다.
- shell 문자열 대신 실행 파일과 인자 배열을 분리합니다.
- 사용자가 선택한 저장소의 canonical path 범위만 허용합니다.
- reset/rebase/force push 전 대상과 영향을 표시하고 확인을 받습니다.
- 위험 작업 전 선택적 safety branch를 만들고 reflog 복구 방법을 안내합니다.
- URL credential, token, 환경 변수를 command log에서 마스킹합니다.
- 서명된 installer/update만 배포하고 Windows/macOS code signing을 적용합니다.
- crash 후 Git lock을 임의 삭제하지 않고 원인과 수동 확인 절차를 안내합니다.

## 8. 성능 전략

- log pagination과 virtual list로 수십만 commit을 한꺼번에 올리지 않습니다.
- diff/graph parsing은 worker thread에서 streaming 처리합니다.
- 중복 query를 합치고 오래된 작업은 취소합니다.
- watcher event storm은 debounce와 batch로 처리합니다.
- 큰 text diff는 크기를 제한하고 binary/LFS 파일을 조기에 식별합니다.
- 시작 시 모든 저장소를 scan하지 않고 마지막 저장소만 지연 복원합니다.

초기 목표는 일반적인 로컬 저장소에서 cold start 3초 이내, status 갱신 500ms 이내, 첫 1,000 commit graph 2초 이내입니다. 100,000 commit/file, 대용량 binary, 느린 network drive fixture로 측정합니다. 최적화 후에도 Chromium 자체 비용이 기준을 계속 넘으면 IPC contract를 유지한 채 Tauri 전환을 검토합니다.

## 9. 구현 로드맵

### Phase 0 — 기술 검증

- Electron/Vite/React와 typed IPC skeleton
- Windows/macOS Git 탐지와 실행
- status/log/diff parser 및 대규모 benchmark
- sequence editor 기반 interactive rebase prototype
- 주요 결정을 `docs/adr/`에 기록

완료 기준: 두 OS에서 저장소 status/graph를 표시하고 테스트 branch rebase가 가능합니다.

### Phase 1 — 탐색과 Commit

- open/clone/init, 최근 저장소
- working tree, stage/unstage, diff
- commit/amend와 hooks/signing 오류
- branch/checkout, commit graph, command log

완료 기준: clone한 저장소에서 변경을 선택해 commit할 수 있습니다.

### Phase 2 — Remote

- remote/upstream 관리와 ahead/behind
- fetch, pull 정책, push, progress/cancel
- SSH/HTTPS credential helper 연동
- network/auth 오류 복구

완료 기준: 두 OS에서 SSH와 HTTPS remote를 동기화할 수 있습니다.

### Phase 3 — Interactive rebase와 충돌

- todo editor, rebase의 모든 action
- conflict resolver와 continue/skip/abort
- safety branch, crash recovery, force-with-lease 안내

완료 기준: action, 충돌, 앱 재시작 복구를 E2E test가 검증합니다.

### Phase 4 — Submodules

- 상태 tree, init/update/sync/add/deinit
- recursive/nested operation progress
- dirty 보호와 parent gitlink commit 흐름

완료 기준: nested submodule fixture의 상태와 parent commit이 정확합니다.

### Phase 5 — 확장 기능과 배포

- stash, tag, merge, cherry-pick, revert, reset, blame, file history
- 외부 도구, LFS, custom command
- 접근성, localization, opt-in diagnostics
- signed installer/update와 사용자 문서

완료 기준: 필수 기능 회귀 test와 성능 목표를 통과한 서명 설치 파일을 배포합니다.

## 10. 테스트 전략

- **Unit:** parser, command builder, path 처리, graph 계산
- **Integration:** 매 test마다 임시 repository/bare remote를 만들고 실제 Git CLI 결과 검증
- **Scenario:** conflict, detached HEAD, shallow clone, worktree, hooks, signing, CRLF, Unicode/공백/긴 경로
- **Submodule:** 미초기화, dirty, nested, URL 변경, remote에 없는 commit
- **E2E:** clone → branch → edit → stage → commit → pull/rebase → push
- **Platform:** Windows 10/11, 최신 및 직전 major macOS에서 CI와 실기기 smoke test
- **Performance:** 대규모 fixture의 start/status/log/diff 시간과 renderer memory 측정

최소 지원 Git 버전을 정하고 최소/최신 버전 matrix를 운영합니다. destructive test는 항상 임시 저장소에서 실행합니다.

## 11. 배포 프로세스

- Windows: NSIS 또는 MSI, x64 우선 및 arm64 검토, Authenticode 서명
- macOS: dmg, universal 또는 arch별 build, Developer ID 서명/notarization
- stable/beta channel과 단계적 rollout
- 업데이트 서명 검증 및 실패 시 현재 버전 유지
- 사용자 동의 시 앱/Git 버전, 종료 코드, 익명 성능 지표만 수집
- 지원용 command log를 내보내기 전에 secret 자동 마스킹

CI 순서는 lint → typecheck → unit/integration → package → smoke test → signing/notarization → release입니다. 인증서와 token은 CI secret store에서만 접근합니다.

## 12. 개발 시작 순서

1. 최소 Git 버전과 OS 지원 범위를 확정합니다.
2. monorepo, Electron security baseline, IPC contract를 만듭니다.
3. 실제 Git CLI 기반 fixture/test harness를 먼저 만듭니다.
4. status/log/diff parser와 repository queue를 구현합니다.
5. 저장소 열기와 commit vertical slice를 완성합니다.
6. 인증을 포함한 push/pull vertical slice를 완성합니다.
7. rebase prototype을 정식 state machine으로 확장합니다.
8. submodule model과 recursive operation을 구현합니다.
9. benchmark/E2E 통과 후 확장 기능을 추가합니다.

첫 ADR에는 Electron 채택, 시스템 Git CLI 채택, credential 저장 금지, IPC 보안 경계를 기록합니다.

## 13. 주요 위험과 대응

| 위험 | 대응 |
| --- | --- |
| Git 출력이 locale/version별로 달라짐 | porcelain/NUL 형식, 고정 locale, Git version matrix를 사용합니다. |
| 인증 prompt로 명령이 멈춤 | askpass/credential helper를 중개하고 timeout/cancel을 제공합니다. |
| rebase 도중 앱 종료 | 시작 시 Git operation directory를 탐지해 복구 화면을 엽니다. |
| 외부 CLI와 동시 작업 | mutation queue와 watcher 재조회로 stale UI를 방지합니다. |
| 대규모 저장소 UI 정지 | streaming worker, pagination, virtualization, cancel을 적용합니다. |
| 데이터 손실 | preview, 확인, safety branch, reflog, `--force-with-lease`를 사용합니다. |
| Electron 공격 표면 | sandbox/CSP/typed IPC, dependency audit, signed update를 release gate로 둡니다. |

## License

[LICENSE](./LICENSE)를 참고하세요.
