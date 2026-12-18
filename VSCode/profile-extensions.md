# VS Code 프로필별 확장 프로그램 목록

- 기준일: 2026-12-15
- 대상 프로필: `Default`, `Dev: Python`, `Dev: C/C++`, `Dev: Web`

## 1. 프로필별 구성 현황

| 프로필 | 주요 용도 | 테마 | 주요 개발 환경 |
|:---:|---|:---:|---|
| `Default` | 문서 편집, Obsidian, 일반 설정 파일 | Night Owl | 주: Windows / 보조: WSL |
| `Dev: Python` | Python 개발 | Winter is Coming<br>(Dark Blue) | WSL |
| `Dev: Web` | JavaScript, TypeScript, Vue, React 개발 | Tokyo Night | WSL |
| `Dev: C/C++` | C/C++ 개발 | Night Owl | Windows, Visual Studio |

## 2. 전체 확장 프로그램 설치 목록

Windows의 프로필별 등록 목록을 기준으로 집계한다.

| 구분 | 확장 프로그램 | 필수 | 선택 | `Default` | `Dev: Python` | `Dev: Web` | `Dev: C/C++` | 용도 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| UI | Night Owl | O | - | O | O | O | O | 색상 테마 |
| UI | Winter is Coming Theme | O | - | O | O | O | O | 색상 테마 |
| UI | Tokyo Night | O | - | O | O | O | O | 색상 테마 |
| UI | Material Icon Theme | O | - | O | O | O | O | 파일 및 폴더 아이콘 |
| Editor | Error Lens | O | - | O | O | O | O | 오류 및 경고 인라인 표시 |
| Editor | Code Spell Checker | O | - | O | O | O | O | 문서 및 소스 코드 철자 검사 |
| Editor | EditorConfig | O | - | - | O | O | O | 프로젝트별 편집 규칙 적용 |
| Editor | Markdown All in One | O | - | O | O | O | O | Markdown 편집 및 미리보기 지원 |
| Editor | Todo Tree | O | - | - | O | O | O | TODO, FIXME 등 작업 주석 탐색 |
| Editor | Bookmarks | - | O | O | O | O | O | 편집 위치 북마크 및 이동 |
| Editor | Project Manager | - | O | O | O | O | O | 프로젝트 등록 및 전환 |
| Remote | WSL | O | - | O | O | O | O | WSL 원격 개발 환경 연결 |
| AI | Google Antigravity | - | O | O | O | O | O | AI 기반 개발 지원 |
| AI | Codex – OpenAI’s coding agent | - | O | O | O | O | O | AI 기반 개발 지원 |
| AI | Claude Code for VS Code | - | O | O | O | O | O | AI 기반 개발 지원 |
| Lang | Python | O | - | - | O | - | - | Python 실행 및 개발 환경 연동 |
| Lang | Pylance | O | - | - | O | - | - | Python 언어 지원 및 타입 분석 |
| Lang | Python Environments | O | - | - | O | - | - | 가상환경 및 패키지 관리 |
| Lang | Python Debugger | O | - | - | O | - | - | Python 디버깅 |
| Lang | Even Better TOML | O | - | - | O | - | - | TOML 편집, 검증 및 포매팅 |
| Lang | C/C++ | O | - | - | - | - | O | IntelliSense, 코드 포매팅 및 디버깅 |
| Lang | CMake Tools | - | O | - | - | - | O | CMake 구성, 빌드 및 디버깅 지원 |
| Lint/Fmt | Ruff | O | - | - | O | - | - | Python 포매팅 및 린트 |
| Lint/Fmt | ESLint | O | - | - | - | O | - | JavaScript/TypeScript 등 린트 및 자동 수정 |
| Lint/Fmt | Prettier - Code formatter | O | - | - | - | O | - | 웹 소스 코드 및 설정 파일 포매팅 |
| Doc | autoDocstring | O | - | - | O | - | - | Python Docstring 생성 |
| Doc | Doxygen Documentation Generator | O | - | - | - | - | O | Doxygen 주석 생성 |
| | **합계** | - | - | **13** | **22** | **17** | **18** | |

## 3. 추가 확장 프로그램 목록

| 구분 | 확장 프로그램 | 필수 | 선택 | `Default` | `Dev: Python` | `Dev: Web` | `Dev: C/C++` | 용도 | 비고 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---|:---|
| Editor | Compare Folders | - | - | - | - | - | - | 두 폴더 간 파일 구조 및 내용 비교 | |
| Editor | Markdown Preview Mermaid Support | - | - | - | - | - | - | 기본 Markdown 미리보기에 Mermaid 렌더링 추가 | 경량이며 기본 미리보기와 호환 (Enhanced와 중복 주의) |
| Remote | Remote-SSH | - | - | - | - | - | - | SSH 기반 원격 서버 접속 및 개발 | 원격 서버 내 VS Code Server 설치 공간 필요 |
| Remote | Remote-Tunnels | - | - | - | - | - | - | 포트포워딩 없이 원격 머신 터널 연결 | GitHub/MS 계정 인증 및 호스트 실행 필요 |
| Container | Container Tools | - | - | - | - | - | - | 컨테이너·이미지 관리 및 Dockerfile 지원 | 구 Docker 확장 대체, 로컬 Docker/Podman CLI 필요 |
| Container | Dev Containers | - | - | - | - | - | - | 컨테이너 내부를 개발 환경으로 열어 작업 | Docker 필요, 프로젝트별 `.devcontainer` 설정 권장 |
| Git | GitHub Pull Requests | - | - | - | - | - | - | 에디터 내 GitHub PR·이슈 조회 및 리뷰 | GitHub 계정 인증 필요 |
| Lang | PowerShell | - | - | - | - | - | - | PowerShell 자동 완성·PSScriptAnalyzer 린트·디버깅 | 무거움(전용 터미널 세션 기동), `.ps1` 본격 작성·디버깅 필요 시에만 `Default`(local)에 예외 설치 |
| Lang | YAML | - | - | - | - | - | - | YAML 스키마 검증 및 자동 완성 | Docker Compose·CI 설정 작성 시 유용 |
| Lang | Jupyter | - | - | - | O | - | - | `.ipynb` 노트북 편집·셀 실행 및 변수 탐색 | Python 전용, 무거워 미사용 시 비활성화 권장 |
| Lang | Tailwind CSS IntelliSense | - | - | - | - | O | - | Tailwind 클래스 자동 완성·린트·색상 미리보기 | Tailwind 설정 파일 또는 CSS `@import` 인식 필요 |
| Lang | Vue (Official) | - | - | - | - | O | - | Vue SFC 언어 지원 및 타입 체크 | Vue 프로젝트 전용 (구 Volar) |
| Lint/Fmt | Markdownlint | - | - | - | - | - | - | Markdown 문법 및 스타일 린트 검사 | 룰 셋팅 조정 필요 |
| | | - | - | - | - | - | - | | |

## 4. 설치가 불필요한 확장 프로그램

| 구분 | 확장 프로그램 | 기능 | 사유 |
|:---:|:---:|:---|:---|
| UI | Vscode-Icons | 파일 및 폴더 아이콘 | Material Icon Theme 사용 중 (택1 중복) |
| Editor | indent-rainbow | 들여쓰기 단계별 색상 강조 | VS Code 기본 들여쓰기 가이드(`editor.guides.indentation`)로 대체 |
| Editor | Guides | 들여쓰기·괄호 가이드선 표시 | VS Code 기본 가이드(`editor.guides.*`)로 완전 대체 (지원 종료) |
| Editor | Bracket Pair Colorizer | 중첩 괄호 짝별 색상 구분 표시 | VS Code 기본 내장 기능(`editor.bracketPairColorization`)으로 완전 대체 (지원 종료) |
| Editor | Highlight Matching Tag | 커서 위치의 HTML/JSX 짝 태그 강조 표시 | VS Code 기본 태그 강조·`editor.linkedEditing`·괄호 가이드로 대체 가능 |
| Editor | Auto Close Tag | HTML/XML 닫는 태그 자동 추가 | VS Code 기본 내장 기능(`*.autoClosingTags`)으로 대체 |
| Editor | Auto Rename Tag | 여는/닫는 HTML/JSX 태그명 동시 수정 | VS Code 기본 내장 기능( `editor.linkedEditing`)으로 대체 |
| Editor | Trailing Spaces | 줄 끝 공백 강조 및 제거 | `files.trimTrailingWhitespace`·`editor.renderWhitespace`로 대체 |
| Editor | Partial Diff | 클립보드·선택 영역 Diff 비교 | VS Code 기본 클립보드 비교(`Compare Active File with Clipboard`)로 대체 |
| Editor | Path Intellisense | 파일 경로 자동 완성 | JS/TS·HTML·CSS 등은 VS Code 기본 경로 자동 완성으로 대체 |
| Editor | Regex Previewer | 정규표현식 매칭 결과 실시간 테스트 | JS 엔진 기준이라 타 언어 문법 차이 있음 (`Ctrl+F` 정규식·웹 도구 대체) |
| Editor | Turbo Console Log | 단축키로 `console.log` 빠른 삽입·주석·제거 | User Snippets·디버거로 대체 가능 (커밋 전 로그 잔류 위험) |
| Editor | Markdown Preview Enhanced | 수식·다이어그램·내보내기 등 확장 미리보기 | 무겁고 Markdown All in One·Obsidian과 중복 (`Mermaid Support`로 충분) |
| Editor | Live Preview | 정적 HTML 내장 서버 실시간 미리보기 | Vite·React·Vue 등 프레임워크 HMR 환경에서는 불필요 |
| Sync | Settings Sync | 계정 기반 설정·확장 동기화 | VS Code 기본 내장 Settings Sync로 완전 대체 |
| Git | Git Blame | 현재 줄 Git Blame 표시 | VS Code 기본 내장 기능(`git.blame.*`)으로 완전 대체 |
| Git | Git Graph | Git 브랜치·커밋 이력 그래프 시각화 | VS Code 기본 SCM Graph 사용 중 (`scm.graph.pageSize`, 업데이트 중단) |
| Container | Docker | 컨테이너·이미지 관리 및 Dockerfile 지원 | Container Tools 확장으로 통합·대체 (CLI로도 충분) |
| Lang | Auto Import | TS/TSX 심볼 자동 import 탐색 및 삽입 | VS Code 기본 TS/JS Auto Import 기능으로 대체 (구형 확장) |
| Lang | npm Intellisense | import 구문에서 `package.json` 패키지 자동 완성 | VS Code 기본 JS/TS 모듈 자동 완성으로 대체 |
| Lang | Vetur | Vue 2 언어 지원 및 구문 강조 | Vue (Official) 확장(구 Volar)으로 대체 (구형 확장) |
| Lang | CSS Peek | HTML 클래스·ID에서 CSS 정의로 바로 이동 | React/Vue 컴포넌트·Tailwind 위주 환경에선 활용도 낮음 |
| Lang | HTML CSS Support | HTML 내 CSS 클래스·ID 자동 완성 | 컴포넌트·Tailwind 중심 환경에선 활용도 낮음 (Tailwind IntelliSense와 중복) |
| Lang | JavaScript (ES6) code snippets | ES6/JS/TS 단축 문법 코드 스니펫 제공 | VS Code 기본 완성·AI 도구로 충분 (자동 완성 목록만 길어짐) |
| Lint/Fmt | Beautify | JS/CSS/HTML 코드 포매팅 | Prettier로 대체 (지원 종료) |
| Lint/Fmt | TSLint | TypeScript 정적 분석 및 린트 | ESLint로 통합·대체 (지원 종료) |
| Lint/Fmt | Black / Flake8 / isort | Python 포매팅·린트·import 정렬 | `Dev: Python` 프로필의 Ruff 하나로 통합 대체 |
| Doc | JSDoc Generator | JS/TS 함수·클래스용 JSDoc 주석 생성 | VS Code 기본 `/**` 자동 완성 및 AI 도구로 대체 가능 |
| | | | |

## 5. 확장 프로그램 관리 원칙

- 공통 확장은 필요한 프로필에서 공유하고, 설정은 Default의 공통 적용 목록에서 관리한다. 설치 공유 여부와 설정 공유 여부는 별개로 확인한다.
- 언어별 개발 도구는 해당 프로필에서 관리한다.
- 테마 확장은 여러 프로필에 설치하더라도 실제 선택한 테마는 프로필 별로 유지한다.
- EditorConfig와 Todo Tree는 개발 프로필에서 활용하고, 프로젝트별 편집 규칙은 `.editorconfig`에서 관리한다.
- 신규 확장 설치 또는 제거 시 이 문서의 프로필별 목록과 비교표를 함께 갱신한다.
- 설치 예정 또는 확인되지 않은 확장은 실제 설치 목록에 포함하지 않는다.
