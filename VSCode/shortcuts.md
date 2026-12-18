# VS Code Keyboard Shortcuts Cheat Sheet

실무에서 가장 자주 쓰이는 **VS Code 기본 필수 단축키**와 [`keybindings.json`](./keybindings.json)에 정의한 **인기 커스텀 단축키** 정리입니다. *(Windows 기준)*

---

## 1. 기본 필수 단축키 (Built-in)

### 탐색 · 검색
| 단축키 | 동작 |
|---|---|
| `Ctrl + P` | 파일 빠른 열기 (Quick Open) |
| `Ctrl + Shift + P` / `F1` | 명령 팔레트 열기 |
| `Ctrl + Shift + O` | 현재 파일 내 심볼(함수·클래스·헤딩) 이동 |
| `Ctrl + T` | 워크스페이스 전체 심볼 검색 |
| `Ctrl + G` | 특정 줄 번호로 이동 |
| `Ctrl + Shift + F` / `H` | 전체 파일 검색 / 바꾸기 |
| `Alt + ←` / `→` | 이전 / 다음 커서 위치로 이동 |
| `F12` / `Alt + F12` | 정의로 이동 / 정의 미리보기(Peek) |
| `Shift + F12` | 모든 참조(References) 보기 |
| `Ctrl + Shift + M` | 문제(Problems: 에러·경고) 패널 열기 |

### 편집 · 멀티 커서 · 리팩토링
| 단축키 | 동작 |
|---|---|
| `Ctrl + D` | 같은 단어 하나씩 추가 선택 (`Ctrl + K, Ctrl + D`로 건너뛰기) |
| `Ctrl + Shift + L` | 현재 단어 모든 일치 항목 동시 선택 |
| `Ctrl + Alt + ↑` / `↓` | 위 / 아래 줄에 멀티 커서 추가 |
| `Alt + ↑` / `↓` | 현재 줄(또는 선택 블록) 위·아래 이동 |
| `Shift + Alt + ↑` / `↓` | 현재 줄 위·아래 복제 |
| `Ctrl + Shift + K` | 현재 줄 삭제 |
| `Ctrl + Enter` / `Ctrl + Shift + Enter` | 아래 / 위에 빈 줄 삽입 |
| `Shift + Alt + →` / `←` | 구문 단위 선택 영역 확장 / 축소 (Smart Select) |
| `Ctrl + /` / `Shift + Alt + A` | 줄 주석 / 블록 주석 토글 |
| `Ctrl + .` | 빠른 수정 (Quick Fix, auto-import, 리팩토링) |
| `F2` | 심볼 이름 일괄 변경 (Rename Symbol) |
| `Shift + Alt + F` | 문서 포매팅 |
| `Shift + Alt + O` | 미사용 import 정리 (Organize Imports) |

### 창 · 탭 · 패널
| 단축키 | 동작 |
|---|---|
| `Ctrl + B` | 왼쪽 사이드바 토글 |
| `Ctrl + Shift + E` / `G` / `D` | 탐색기 / 소스 제어(Git) / 디버그 뷰 포커스 |
| `Ctrl + J` / ``Ctrl + ` `` | 하단 패널 토글 / 통합 터미널 토글 |
| `Ctrl + \` | 에디터 화면 분할 |
| `Ctrl + 1` / `2` / `3` | 분할된 에디터 그룹 간 포커스 이동 |
| `Ctrl + Alt + ←` / `→` | 현재 탭을 왼쪽 / 오른쪽 분할 창으로 이동 |
| `Ctrl + W` / `Ctrl + Shift + T` | 현재 탭 닫기 / 닫은 탭 다시 열기 |
| `Ctrl + Tab` | 최근 사용한 탭 전환 |
| `Ctrl + K, Z` | Zen Mode 토글 (`Esc` 두 번으로 종료) |

---

## 2. 커스텀 단축키 ([`keybindings.json`](./keybindings.json))

기본 단축키와 Bash/WSL 터미널 핵심 키(`Ctrl+C/D/R/W/U/L`)에 충돌하지 않도록 구성한 인기 커스텀 모음입니다.

### 포커스 · 패널 · 창
| 단축키 | 조건 | 동작 |
|---|---|---|
| ``Alt + ` `` | 전역 | 터미널을 닫지 않고 **에디터 ↔ 터미널 포커스만 왕복** |
| `Ctrl + Alt + J` | 전역 | 하단 패널(터미널/출력) **최대화 / 복원 토글** |
| `Ctrl + Alt + E` | 에디터 | 현재 편집 중인 파일을 **사이드바 탐색기에서 위치 표시** |
| `Ctrl + Alt + W` | 전역 | 현재 탭을 제외한 **나머지 탭 모두 닫기** |
| `Ctrl + Alt + R` | 전역 | VS Code 창 리로드 (`Reload Window`) |

### 터미널 탭 관리
| 단축키 | 조건 | 동작 |
|---|---|---|
| `Ctrl + Shift + T` | 터미널 | 새 터미널 탭 열기 |
| `Ctrl + Shift + W` | 터미널 | 현재 터미널 탭 닫기 |
| `Alt + ←` / `→` | 터미널 | 이전 / 다음 터미널 탭 전환 |

### 편집 · 목록 이동
| 단축키 | 조건 | 동작 |
|---|---|---|
| `Ctrl + Alt + U` / `L` | 에디터 | 선택 텍스트 **대문자 / 소문자** 변환 |
| `Ctrl + Alt + S` | 텍스트 선택 | 선택한 줄 **오름차순 정렬** |
| `Alt + J` / `K` | 자동완성 · Quick Open | 화살표 키 없이 아래 / 위 항목 이동 |

### 탐색기 키보드 전용 파일 조작 *(Vim / Neo-tree 스타일)*
| 단축키 | 조건 | 동작 |
|---|---|---|
| `a` / `Shift + A` | 탐색기 포커스 | 새 파일 / 새 폴더 생성 |
| `r` / `d` | 탐색기 포커스 | 이름 변경 / 삭제 |
| `c` / `x` / `v` | 탐색기 포커스 | 복사 / 잘라내기 / 붙여넣기 |
| `Esc` | 탐색기 포커스 | 에디터로 즉시 복귀 |

> 탐색기에서 문자를 쳐서 파일을 필터링하는 기능을 선호한다면 [`keybindings.json`](./keybindings.json)의 6번 블록만 주석 처리하면 됩니다.

---

## 3. 적용 방법

1. VS Code에서 `Ctrl + Shift + P` → `Preferences: Open Keyboard Shortcuts (JSON)` 실행
2. [`keybindings.json`](./keybindings.json) 내용을 붙여넣고 저장 (모든 프로필에 공통 적용하거나 프로필별로 관리 가능)
