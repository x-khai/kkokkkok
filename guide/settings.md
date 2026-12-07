[← 사용 설명서](index.md)

# ⌨ 단축키 · 설정

## 어디서나 쓰는 단축키

꼭꼭이 켜져 있으면 어떤 프로그램을 쓰고 있든 통해요.

| 단축키 | 하는 일 |
|---|---|
| **Ctrl+Alt+N** | 새 메모 |
| **Ctrl+Alt+H** | 메모 모두 숨기기 · 다시 보이기 |
| **Ctrl+Alt+B** | 다른 창 뒤에 숨은 메모를 모두 앞으로 |
| **Ctrl+Alt+D** | 달력 |
| **Ctrl+Alt+M** | 메모 관리자 (맨 앞에 떠 있으면 닫기) |
| **Ctrl+Alt+A** | 영역 지정 캡처 → 메모에 첨부 |
| **Ctrl+Alt+W** | 창 캡처 |
| **Ctrl+Alt+F** | 전체 화면 캡처 |
| **Ctrl+Alt+S** | 스크롤 캡처 |

## 메모 안에서 쓰는 단축키

| 단축키 | 하는 일 |
|---|---|
| **Ctrl+E** | 편집 모드 ↔ 보기 모드 |
| **Ctrl+F** | 찾기 (**Enter · F3** 다음, **Shift+Enter** 이전, **Esc** 닫기) |
| **Ctrl+N** | 새 메모 |
| **F2** | 제목 바꾸기 |
| **Ctrl+W** | 메모 창 닫기 (파일은 그대로) |
| **Ctrl+L** | 잠긴 메모를 지금 다시 잠그기 |
| **Ctrl+V** | 붙여 넣기 (그림·파일이면 첨부) |
| **Tab · Shift+Tab** | 2칸 들여쓰기 · 내어쓰기 (여러 줄을 고르면 함께) |
| **Enter** | 줄 바꾸기 — 앞 줄의 들여쓰기를 그대로 이어요 |
| **Alt+끌기 · Alt+Shift+화살표** | 세로 블럭 고르기 |

---

## 트레이 메뉴 → 설정

![설정 메뉴](img/tray-settings.png)

| 메뉴 | 하는 일 |
|---|---|
| 설정 파일 직접 편집 | `config.yaml` 을 메모장으로 열어요 |
| 설정 다시 불러오기 | 직접 고친 `config.yaml` 을 바로 반영해요 |
| 메모 동기화 (GitHub·GitLab)… | → [동기화](sync.md) |
| 프로그램 폴더 열기 | 꼭꼭 폴더를 탐색기로 |
| 앱 로그 보기 | 꼭꼭이 남긴 기록. 문제가 생겼을 때 여기서 실마리를 찾아요 |
| 업데이트 확인… | 새 버전 확인과 설치, **개발판도 받기** |
| Windows 시작 시 자동 실행 | 로그인할 때 꼭꼭도 같이 켜기 |

## 설정 파일 config.yaml

꼭꼭 폴더의 `config.yaml` 에 설정이 모여 있어요. 대부분은 화면에서 바꿀 수 있지만, 직접 고치면 조금 더 세밀하게 맞출 수 있어요.
고친 뒤에는 **설정 다시 불러오기**를 눌러 주세요.

명령줄에서도 다시 불러올 수 있어요 (스크립트로 설정을 고친 뒤 등). 꼭꼭이 켜져 있어야 해요.

```
khai-kkokkkok.exe --reload        (Windows — 명령 프롬프트는 start /wait khai-kkokkkok.exe --reload)
./khai-kkokkkok-linux --reload    (리눅스)
```

결과가 한 줄로 나오고, 끝 코드는 0 = 됨 · 1 = 꼭꼭이 실행 중이 아님 · 2 = 설정 파일 오류(지금 설정은 그대로) · 3 = 답이 없음 이에요.

### 기능별 묶음

설정은 기능마다 묶여 있어요 (`general` · `notes` · `capture` · `calendar` · `alarms` · `hosts` · `logTail` · `terminal` · `update` · `hotkeys` · `tasks`).

```yaml
calendar:
  enabled: true
  widget: false
  popup: true
```

> 💡 예전 판의 한 줄짜리 설정(`calendarWidget: true` · `tasksEnabled: false` …)은 꼭꼭이 읽을 때 이 꼴로 옮겨 다시 써요. 옮기기 전 파일은 `config.yaml.bak` 으로 남아요.

### 기능 켜기

처음 설치하면 **메모만** 보여요. 다른 기능은 그 묶음의 `enabled` 를 `true` 로 바꾸고 **설정 다시 불러오기**를 누르면 트레이 메뉴에 생겨요. 다시 숨기려면 `false` 로 바꾸세요.

| 설정 | 켜면 보이는 것 |
|---|---|
| `tasks.enabled` | **실행** 메뉴 — 맡긴 프로그램 띄워 두기 · 예약 실행 (`false` 면 작업도 돌리지 않아요) |
| `calendar.enabled` | **달력** 메뉴 · 바탕화면 달력 · 트레이 달력 · 달력 단축키 |
| `alarms.enabled` | **알람** 메뉴 (메모에 단 알람은 `false` 여도 울려요) |
| `hosts.enabled` | **Hosts 관리** 메뉴 |
| `logTail.enabled` | **Tail로 읽기 (로그)** 메뉴 · 탐색기 오른쪽 메뉴 |
| `terminal.enabled` | **터미널 (SSH · SFTP · Telnet)** 메뉴 |

```yaml
tasks:
  enabled: true
calendar:
  enabled: true
```

> 💡 이 값들이 없던 예전 `config.yaml` 을 쓰고 있었다면 지금처럼 모두 보여요.

### 그 밖의 설정

| 설정 | 뜻 | 기본값 |
|---|---|---|
| `general.startupNotice` | 켤 때 트레이 풍선으로 버전과 오늘 일정 알려 주기 | `true` |
| `notes.enabled` | 포스트잇 메모 기능 | `true` |
| `notes.snapDistance` | 메모 자석이 붙는 거리 (픽셀, 0이면 끔) | `12` |
| `notes.dockBoxes` | 메모 그룹 | `true` |
| `notes.dockMax` | 한 그룹에 한꺼번에 보일 메모 수 | `10` |
| `notes.dockLeftGap` | 한 그룹으로 볼 왼쪽 끝 차이 (픽셀) | `24` |
| `notes.remoteImages` | 메모 속 인터넷 그림을 불러와 보여 주기 | `false` |
| `capture.scrollPartHeight` | 스크롤 캡처 그림 한 장의 최대 높이 (픽셀) — 넘으면 다음 그림으로 이어서 | `30000` |
| `capture.scrollMaxHeight` | 스크롤 캡처로 모두 합쳐 찍는 최대 높이 (픽셀) | `100000` |
| `capture.scrollMaxSeconds` | 스크롤 캡처 한 번의 시간 한도 (초) | `180` |
| `calendar.widget` | 바탕화면 달력 | |
| `calendar.popup` | 트레이 달력 | `true` |
| `logTail.explorerMenu` | 탐색기 · 파일 관리자 오른쪽 메뉴에 **Tail로 읽기** | `true` |
| `update.check` | 새 버전 자동 확인 | `true` |
| `update.dev` | 개발판도 받기 | `false` |
| `tasks.list` | 맡긴 프로그램 목록 → [프로그램 실행 · 예약](run.md) | |
| `hotkeys` | 단축키 바꾸기 (아래) | |

### 단축키 바꾸기

```yaml
hotkeys:
  newNote: "Ctrl+Alt+N"
  toggleNotes: "Ctrl+Alt+H"
  frontNotes: "Ctrl+Alt+B"
  calendar: "Ctrl+Alt+D"
  noteManager: "Ctrl+Alt+M"
  captureRegion: "Ctrl+Alt+A"
  captureWindow: "Ctrl+Alt+W"
  captureFull: "Ctrl+Alt+F"
  captureScroll: "Ctrl+Alt+S"
```

- 빠진 것은 기본값이에요. `""` 로 비우면 그 단축키는 꺼져요.
- 다른 프로그램이 이미 쓰는 조합이면 꼭꼭이 양보해요. 그럴 땐 다른 조합으로 바꿔 주세요.

> 💡 실행설정 창에서 저장하면 꼭꼭이 `config.yaml` 을 새로 써요. 이때 직접 단 주석은 사라지지만, 저장 직전 파일은 `config.yaml.bak` 으로 남겨 두니 안심하세요.

---
[← 동기화](sync.md) · [사용 설명서](index.md) · [다음: 자주 묻는 질문 →](faq.md)
