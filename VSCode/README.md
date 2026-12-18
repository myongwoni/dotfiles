# VS Code Profiles Configuration

`Default` 프로필을 공통 기반으로 삼고, 작업 유형에 따라 `Dev: Python`, `Dev: Web`, `Dev: C/C++` 프로필을 분리한 VS Code 설정 저장소입니다.

## 1. 프로필 구성

| 파일 | VS Code 프로필 | 용도 | 주 실행 환경 | 핵심 도구 및 저장 정책 |
|---|---|---|---|---|
| `default.json` | `Default` | 공통 기반, 문서·Obsidian, Docker/YAML | `local` (간헐적 `WSL`) | Night Owl · `onFocusChange` · Markdown All in One |
| `python.json` | `Dev: Python` | Python 개발 | `WSL` | Winter is Coming (Dark Blue) · `onFocusChange` · Ruff, Pylance, Even Better TOML |
| `web.json` | `Dev: Web` | JS/TS, React, Vue 개발 | `WSL` | Tokyo Night · `afterDelay` (HMR용) · Prettier, ESLint |
| `c.json` | `Dev: C/C++` | C/C++ 개발 | `local` | Night Owl · `onFocusChange` · Microsoft C/C++, CMake Tools, Doxygen |

> 상세 확장 프로그램 목록과 `local` / `WSL` 설치 현황은 [`profile-extensions.md`](./profile-extensions.md), 단축키 설정과 치트시트는 [`keybindings.json`](./keybindings.json) · [`shortcuts.md`](./shortcuts.md)에서 관리합니다.

---

## 2. 설정 공유 및 계층 구조

설정의 중복을 없애고 관리 위치를 명확히 하기 위해 **4단계 계층**으로 분리합니다.

1. **공통 기반 (`default.json`)**
   - `workbench.settings.applyToAllProfiles`에 공통 키(UI, 폰트, 파일 위생, 터미널, Git, 공통 확장 정책 등)를 등록하여 모든 프로필에 공유합니다.
   - 기기별 차이(`editor.fontSize`, `terminal.integrated.fontSize`, OS별 기본 터미널)와 `WSL` 확장은 `settingsSync.ignoredSettings` / `settingsSync.ignoredExtensions`로 동기화에서 제외합니다.
2. **프로필 전용 (`python.json`, `web.json`, `c.json`)**
   - `Default`에서 공유하지 않는 **테마, 자동 저장 방식, Rulers, 언어별 포매터·린터, 검색/감시 제외(`search.exclude`, `files.watcherExclude`)**만 정의합니다.
3. **원격 환경 (`WSL` Remote Settings)**
   - `WSL`의 Machine 설정은 프로필 구분 없이 전역 적용되므로 배포판별 경로나 기본 셸 등 환경 차이만 두고, 언어·저장 정책은 작성하지 않습니다.
4. **프로젝트 (`Workspace` & 도구 설정 파일)**
   - 포매팅·린트·빌드 규칙은 가능한 한 프로젝트 표준 파일(`pyproject.toml`, `.prettierrc`, `.clang-format`, `CMakePresets.json`, `.editorconfig`)에 두어 IDE와 CLI/CI 결과를 일치시킵니다.

---

## 3. 적용 방법

1. 기존 VS Code 프로필을 백업한 뒤, Settings Sync 사용 중이라면 일시 중지합니다.
2. `Default` 프로필로 전환 → `Ctrl+Shift+P` → `Preferences: Open User Settings (JSON)`에 `default.json` 내용을 적용합니다.
3. `Dev: Python`, `Dev: Web`, `Dev: C/C++` 프로필을 각각 선택해 해당 `.json` 파일을 동일하게 적용합니다.
4. `Ctrl+Shift+P` → `Preferences: Open Keyboard Shortcuts (JSON)`에 [`keybindings.json`](./keybindings.json) 내용을 적용합니다.
5. `WSL` 환경에서 여는 프로필은 원격 창 Extensions 화면(`WSL - Installed`)에서 언어 서버·포매터 등 Workspace 확장의 원격 설치 상태를 확인합니다.
6. 동작 확인 후 Settings Sync를 다시 활성화합니다.

---

## 4. 유지보수 원칙

- **배치 기준:** 새 설정 추가 시 `Application → Default 공통(applyToAllProfiles) → 프로필 전용 → Remote → Workspace → 도구 설정 파일` 순으로 최소 범위를 선택합니다.
- **기본값 생략:** VS Code 및 확장의 기본값과 동일한 설정은 불필요하게 반복하지 않습니다. (특히 User `[언어]` 블록의 기본값은 프로젝트 최상위 설정을 덮어쓸 수 있으므로 지양합니다.)
- **제외 정책 구분:** 검색 제외(`search.exclude`), 파일 감시 제외(`files.watcherExclude`), 탐색기 숨김(`files.exclude`)은 목적이 다르므로 혼동하지 않습니다.
- **확장 관리:** 동일 역할 확장(예: `Ruff`와 `Black`/`Flake8`, `Microsoft C/C++`와 `Clangd`)의 중복 활성화를 피하고, 확장 변경 시 `vscode-profile-extensions.md`를 함께 갱신합니다.
- **변경 이력:** 설정 파일을 수정할 때는 기존 키 순서를 임의로 재정렬하지 않아 diff 비교가 쉽도록 유지합니다.
