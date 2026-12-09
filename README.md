# tui helper (project tsuna)

A terminal prompt that lists candidates and a short description under the input line. Choosing a candidate does not run a command. Enter submits that line in the foreground and shows its stdout, stderr, and exit status.

The program UI and Windows command text are English, including on a Korean Windows install.

Download `tui.exe` if you only want to run the program. Python is not required for that file. Building or changing the source needs Python 3.10 or newer and `prompt_toolkit`.

[Run it](#download-the-exe) · [Engineering record](#engineering-record) · [한국어](#한국어)

## What this shows

- Choosing a candidate does not run it. Enter while the menu is open accepts the candidate. The next Enter, with the menu closed, runs that line in the foreground.
- On Windows, cmd is the default shell. A line goes to PowerShell when its command name or its syntax is PowerShell. The submitted text stays as typed. Variables and functions do not last to the next line.
- `cmd.exe`, `powershell.exe`, and `icacls.exe` come from the System32 directory Windows reports. A `SystemRoot` value that points somewhere else is ignored. The installers call that System32 `icacls.exe`.
- The file to download is `tui.exe`. The first run copies it to `%LOCALAPPDATA%\tui_helper` and appends that folder to the user PATH. A new cmd or PowerShell window then starts it with `tui`.
- The release installer downloads from the GitHub releases of `N3skafe/tui_helper` and checks `tui.exe.sha256` when that file is a 64-digit hash. The workflow pins each action to a commit SHA. The exe has no Authenticode signature because there is no certificate.
- `test_completion.py` and `test_execution.py` cover the programmed behavior. The manual checks are in [Engineering record](#engineering-record).

## Download the exe

No clone or Python is required. Download `tui.exe` from the latest release and run it:

https://github.com/N3skafe/tui_helper/releases

cmd, in that folder:

```bat
tui
```

PowerShell, in that folder:

```powershell
.\tui.exe
```

You can also double-click `tui.exe`. The first run copies the program to `%LOCALAPPDATA%\tui_helper\tui.exe`, removes an old `tui.cmd` in that folder, and adds the folder to your user PATH. This window is the program. Close and reopen other terminals, then run `tui` from any folder in both cmd and PowerShell.

The release also includes `tui.exe.sha256`. To install without saving the file yourself, from PowerShell 5.1 or PowerShell 7:

```powershell
iex (New-Object Net.WebClient).DownloadString('https://raw.githubusercontent.com/N3skafe/tui_helper/main/install-release.ps1')
```

That command works after `install-release.ps1` is on the `main` branch. It checks the checksum when the release has one, updates the user PATH, and updates the current PowerShell session.

If you already have this repository, the same installer is:

cmd, in this folder:

```bat
install-release.cmd
```

PowerShell, in this folder:

```powershell
.\install-release.ps1
```

The installer writes `%LOCALAPPDATA%\tui_helper\tui.exe` and removes an old `tui.cmd` shim in that folder so it cannot be selected instead. It does not leave a background process running.

You can still download the files by hand from the latest release:

https://github.com/N3skafe/tui_helper/releases

`tui.exe.sha256` is the SHA-256 of `tui.exe`. To build the exe on a Windows machine instead, install the source setup below and run `.\build.ps1`. The result is `dist\tui.exe`.

## Get the source

Copy or download this project folder, then open a terminal in that folder. Use this path when you want to change the program.

## Setup

Windows:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
```

Linux:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

## Run

In this folder, cmd and PowerShell do not start the program the same way. cmd searches the current folder, so `tui` runs `tui.cmd`. PowerShell does not search the current folder, so the same `tui` is not found. Use `.\tui` there.

cmd, in this folder:

```bat
tui
```

PowerShell, in this folder:

```powershell
.\tui
```

Developers who want the source checkout on PATH, instead of the release exe, register it once. This requires the virtual environment above. It writes `%LOCALAPPDATA%\tui_helper\tui.cmd`, which calls this folder's `tui.cmd`. If `tui.exe` is already in that folder, Windows runs the exe first.

cmd, in this folder:

```bat
install.cmd
```

PowerShell, in this folder:

```powershell
.\install.cmd
```

Close that window and open a new cmd or PowerShell window. Then `tui` works in both. The prompt still opens in the folder where you type `tui`.

You can also start it without installing the command:

```powershell
.\.venv\Scripts\python main.py
```

Linux:

```bash
.venv/bin/python main.py
```

The prompt is the working directory plus `>`. Example: `W:\work> `. `help` prints the commands and keys.

## Keys

- Typing opens a single column of candidates under the line, with a short description on the right. Nothing is executed at this step.
- `Ctrl+Space` opens the menu.
- `Up` / `Down` select a candidate while the menu is open. The selection is highlighted and previewed in the input line. When the menu is closed, they move through history.
- `Tab` inserts the selection and closes the menu. If the menu is closed, `Tab` only opens it. If nothing is selected yet, it inserts the first candidate.
- `Enter` accepts the selection and closes the menu. It does not submit the line. The next `Enter`, with the menu closed, submits the line.
- `Esc` closes the menu and restores text that arrow keys had previewed.
- When the start of the line matches an earlier command, the rest is shown in gray. `Right` accepts that suggestion.
- `Ctrl+C` while typing cancels the line. `Ctrl+C` while a command is running stops that command and returns to the prompt. The program stays open.
- `Ctrl+D` quits even when the line is not empty.

prompt_toolkit is idle after `prompt()` returns the line. The command then owns the terminal. The prompt opens again when the command finishes.

History is stored in `.tui_helper_history` in the home directory. A line that starts with a space is not saved. Passwords typed in a line stay in that file as plain text. If the file cannot be created or written, history stays in memory for this run.

## Commands

| Input | Action |
| --- | --- |
| `help` | Show help. Does not start a shell |
| `clear` | Clear the screen. Does not start a shell |
| `exit` | Quit. Does not start a shell |
| `cd` | Print this process's working directory |
| `cd <dir>` | Change this process's working directory. Later commands, the prompt, and path completion keep it |
| Any other submitted line | Run in the foreground shell described below |

`cd` prints a `cd:` reason and keeps the current directory when the path is missing or is not a directory. `cd` accepts one path. A line such as `cd dir && other` is given to the shell as a whole, and the `cd` inside it does not change this process's directory.

A missing command shows the shell error and `[exit N] command not found`. Other failures show `[exit N]`. A command stopped with Ctrl+C shows `[interrupted]`.

On an empty line the menu is only these eight names: `help`, `clear`, `exit`, `git`, `docker`, `npm`, `cd`, `open`.

On Windows, the first typed word also matches:

- Names from `cmd /c help` (`dir`, `copy`, `cls`, and the rest)
- `exe`, `bat`, `cmd`, and `com` files on `PATH` (`netsh`, `ipconfig`, and the rest)
- PowerShell cmdlets, functions, and aliases (`Get-Process`, and the rest)

One name is kept when several sources share it, in this order: this program, cmd, PATH, PowerShell. Linux does not build the cmd or PowerShell lists.

`git` is followed by the commands from `git help -a`, external git commands, and aliases. That includes `commit`, `push`, `rebase`, and `stash`. A shell alias that starts with `!` is offered as a name and is not run to discover more words. `-` starts that command's options from `git <command> -h`. `log` and `show` also include options that short help omits, such as `--oneline` and `--graph`. Branches, tags, remotes, and paths follow when the command uses them.

Typing only `netsh` or `diskpart` and pressing Enter does not hand the terminal to that program. The prompt becomes `netsh>` or `diskpart>`, and the next words continue there, as in `wlan show drivers` or `list disk`. `exit` returns to the original prompt. A context such as `netsh wlan` changes the prompt to `netsh wlan>`. netsh help is read once per context. `diskpart` needs an administrator to read disks. This program does not open a UAC prompt. `list` without that permission prints `administrator permission is required` and leaves the prompt in place. `list disk` works when `python main.py` is started from an elevated terminal. The script is written under `%LOCALAPPDATA%\tui_helper\scripts`, limited to the current user, and removed when diskpart returns.

A token that starts with `/` or `-`, such as `dir /b` or `sfc /sca`, is read from that command's `/?` help when the program is in System32 or is a cmd builtin. Other names use a fixed list, or nothing. `docker`, `npm`, `cd`, and `open` do not use that list. `sfc` prints its switches only on a real console, so `/SCANNOW`, `/VERIFYONLY`, `/SCANFILE=`, and `/VERIFYFILE=` are stored separately. Completion does not search for similar spellings, and it does not run the command the user is typing. The PowerShell name list is read once, on the first search.

After submit, only `help`, `clear`, `exit`, and `cd` are handled here. Every other line goes to the shell.

`cd` completion lists directories. `open` completion lists files and directories, one level from the current location. A name with a space is quoted in the completed text. An existing `'...'` or `"..."` quote is kept and closed. A `/` or `\` typed by the user is kept; otherwise the operating-system separator is used. Hidden names appear only when the prefix starts with `.`.

## Shell

The submitted line is passed unchanged to a new shell process. The program does not attach to the parent cmd or PowerShell session, and it does not load that session's functions, aliases, doskey macros, AutoRun, or unexported shell variables.

- Windows cmd commands and PATH programs: System32 `cmd.exe /d /s /c` plus the submitted line. System32 comes from Windows. A `SystemRoot` value that points somewhere else is ignored. `/d` skips CMD AutoRun. `/s` keeps quotes that are already inside the line. A line that contains a NUL byte is not started.
- PowerShell-only names, and lines that look like PowerShell (`$var = ...`, `if ($x)`, `[string]$x = ...`, `$_`, `@{`, `function`): System32 `WindowsPowerShell\v1.0\powershell.exe -NoProfile -Command` plus the submitted line. This is not the parent PowerShell session. Variables and functions do not persist across submissions. A trailing backtick does not continue onto the next line.
- Linux: `/bin/sh -c` plus the submitted line, or `/usr/bin/sh -c` when `/bin/sh` is missing. This is not a bash login shell.

The Python process environment, including `PATH`, is passed to the child. Values changed with `set` or `export` disappear when that process exits. The next submission starts a new shell. Use this program's `cd` when the directory should last. A `cd` inside the shell lasts only for that process.

A program that prints nothing, then exits 0, leaves only `[exit 0]` on screen.

## Limits

Commands run in the foreground.

- Full-screen programs such as editors and pagers can leave the terminal in an awkward state.
- There is no job control. `&`, `bg`, `fg`, and background-job tracking are not handled.
- Shell variables, aliases, and functions do not last from one submission to the next.
- The program does not request elevation, and it does not retry a failed command.
- Completion sees simple tokens only. Backslash escapes, nested quotes, `~`, `$variables`, globs, pipes, `&&`, `;`, and redirection are not used to build candidates. The submitted line itself is interpreted by the shell.
- Path completion looks one level deep. It does not search subdirectories recursively.
- A `cd` path that contains a space is written as `cd "my documents"`.

When the menu is wider than the terminal, the library shortens items with `...`. Korean file names and input are supported. The terminal encoding should be UTF-8. If the terminal or an IME captures `Ctrl+Space`, that key does not reach this program.

## Tests

Windows:

```powershell
.\.venv\Scripts\python -m unittest test_completion.py test_execution.py
```

Linux:

```bash
.venv/bin/python -m unittest test_completion.py test_execution.py
```

`test_completion.py` checks candidates, descriptions, order, and the replacement position. `test_execution.py` checks command classification, results, failures, missing commands, a persistent `cd`, and that accepting a completion does not execute it. Neither opens an interactive terminal. Typing in Windows Terminal or a Linux terminal, resizing the window, and Ctrl+C against a real console are not covered by these tests.

## Engineering record

### Problem

One Windows line can contain a cmd builtin, a program on PATH, and PowerShell syntax. The menu has to show candidates before anything runs, and the submitted line has to run only after the menu is closed.

### Checks during implementation

- `ddodiag` prints nothing and exits 0. The screen shows `[exit 0]` because that program produced no output.
- `sfc /?` through a pipe does not list its switches. `/SCANNOW`, `/VERIFYONLY`, `/SCANFILE=`, and `/VERIFYFILE=` are a fixed completion list.
- `git log -h` does not list `--oneline` or `--graph`. Those options are a separate list.
- Passing `diskpart.exe` through cmd quoting damaged the parameters, and diskpart rejects a normal token before it reads a script. The program runs `diskpart.exe /s` on a script file and does not open a UAC prompt. When the process is already elevated, it prints that diskpart will use that permission.
- cmd searches the current folder. PowerShell does not. In this folder, cmd accepts `tui` and PowerShell needs `.\tui`. After the install folder is on the user PATH, a new terminal accepts `tui` in both.
- Korean Windows often uses an OEM code page, and some help text arrives as UTF-16. Decoding tries a UTF-16 BOM, a high ratio of NUL bytes, strict UTF-8, then the console code page. The program UI is set to English.

### Security review

| Check | Change |
| --- | --- |
| An `icacls` earlier on PATH could run during install | Both installers call `icacls.exe` from `[Environment]::SystemDirectory` |
| Environment variables could redirect the release download | The URL is the GitHub release for `N3skafe/tui_helper` |
| The diskpart script was created in the public temp directory before its ACL was narrowed | `%LOCALAPPDATA%\tui_helper\scripts` is limited to the current user first, and the script is removed when diskpart returns |
| A NUL byte inside a line can truncate a Windows command line | The process is not started, and an error is printed |
| `SystemRoot` can point away from the real Windows directory | That value is ignored. System32 comes from Windows |
| Another user could read the history file | The file ACL is the current user. A line that starts with a space is not stored |
| Action tags can move and change what the workflow runs | The workflow pins each action to a commit SHA |
| The installer could not compare the downloaded exe with the release hash | `tui.exe.sha256` is checked when it contains a 64-digit hash |

These checks stayed as designed:

- The cmd form `cmd.exe /d /s /c` kept `echo hello" & echo extra` as one printed line. The second `echo` did not run.
- A PowerShell line that starts with `-nop -c ...` is a command name inside the script. It is handled inside that script.
- Switch help runs System32 `name.exe /?` by its full path. A program of the same name earlier on PATH is left unused for that lookup.
- Git completion uses `git` on PATH and skips a git binary whose directory is the current folder.
- A hash file from the same release shows whether the exe bytes changed. It does not identify the publisher. The exe is unsigned because there is no certificate.
- A double-clicked exe installs the file that was launched. The hash check lives in `install-release.ps1`.
- The program opens no listening port, sends no telemetry, and has no self-update.
- Passwords saved in the history file stay plain text. Limits and the in-app help say so.

### Releases and tests

Published releases are v1.0.0, v1.1.0, and v1.1.1. Each release has `tui.exe` and `tui.exe.sha256`. v1.1.1 is the build published on 2026-11-12. The security changes from 2026-12-09 are on `main` at `8753dcd`. An exe that contains those changes appears on the Releases page when the next release is published.

## License

This project is licensed under the MIT License. See `LICENSE`. You may use, modify, and redistribute it if that copyright notice stays with the copy.

---

# 한국어

tui helper (project tsuna)

입력줄 아래에 후보와 짧은 설명을 보여주는 터미널 프롬프트입니다. 후보를 고르는 동안에는 아무 것도 실행하지 않습니다. Enter로 줄을 제출하면 그 줄만 포그라운드에서 실행하고, stdout, stderr, 종료 상태를 보여 줍니다.

프로그램 화면과 Windows 명령 설명은 한글 Windows에서도 영어입니다.

실행만 할 때는 `tui.exe`를 받으면 됩니다. 그 파일에는 Python이 필요 없습니다. 소스를 빌드하거나 수정할 때만 Python 3.10 이상과 `prompt_toolkit`가 필요합니다.

[실행](#exe-받기) · [구현 기록](#구현-기록) · [English](#tui-helper-project-tsuna)

## 이 프로젝트에서 볼 점

- 후보를 고르는 동안에는 실행하지 않습니다. 메뉴가 열린 Enter는 후보를 확정하고, 메뉴가 닫힌 다음 Enter가 그 줄을 포그라운드에서 실행합니다.
- Windows에서 기본 셸은 cmd입니다. 명령 이름이나 문법이 PowerShell일 때 그 줄을 PowerShell로 보냅니다. 제출한 문장은 그대로 둡니다. 변수와 함수는 다음 줄까지 유지되지 않습니다.
- `cmd.exe`, `powershell.exe`, `icacls.exe`는 Windows가 알려 주는 System32에서 가져옵니다. 다른 곳을 가리키는 `SystemRoot`는 무시합니다. 설치 프로그램은 그 System32의 `icacls.exe`를 호출합니다.
- 받을 파일은 `tui.exe`입니다. 첫 실행이 `%LOCALAPPDATA%\tui_helper`로 복사하고 그 폴더를 사용자 PATH 뒤에 붙입니다. 새 cmd와 PowerShell 창에서는 `tui`로 시작합니다.
- 릴리스 설치는 `N3skafe/tui_helper`의 GitHub 릴리스에서 받고, `tui.exe.sha256`가 64자리 해시일 때 검사합니다. 워크플로의 각 액션은 커밋 SHA에 고정되어 있습니다. 서명 인증서가 없어서 exe에는 Authenticode 서명이 없습니다.
- 프로그램 동작은 `test_completion.py`와 `test_execution.py`가 검사합니다. 직접 확인한 항목은 [구현 기록](#구현-기록)에 있습니다.

## exe 받기

클론이나 Python은 필요 없습니다. 최신 릴리스에서 `tui.exe`를 받아 실행합니다.

https://github.com/N3skafe/tui_helper/releases

cmd, 그 폴더에서:

```bat
tui
```

PowerShell, 그 폴더에서:

```powershell
.\tui.exe
```

`tui.exe`를 두 번 눌러도 됩니다. 첫 실행은 프로그램을 `%LOCALAPPDATA%\tui_helper\tui.exe`로 복사하고, 그 폴더의 예전 `tui.cmd`를 지우고, 사용자 PATH에 그 폴더를 넣습니다. 지금 창이 그 프로그램입니다. 다른 터미널은 닫았다가 다시 연 다음, cmd와 PowerShell 어디서나 `tui`를 실행합니다.

릴리스에는 `tui.exe.sha256`도 있습니다. 파일을 직접 저장하지 않고 설치하려면 PowerShell 5.1 또는 PowerShell 7에서:

```powershell
iex (New-Object Net.WebClient).DownloadString('https://raw.githubusercontent.com/N3skafe/tui_helper/main/install-release.ps1')
```

이 명령은 `install-release.ps1`이 `main` 브랜치에 올라간 뒤에 동작합니다. 릴리스에 체크섬이 있으면 확인하고, 사용자 PATH와 지금 연 PowerShell 세션을 갱신합니다.

이 저장소가 이미 있으면 같은 설치를 이렇게 실행합니다.

cmd, 이 폴더에서:

```bat
install-release.cmd
```

PowerShell, 이 폴더에서:

```powershell
.\install-release.ps1
```

설치는 `%LOCALAPPDATA%\tui_helper\tui.exe`를 쓰고, 그 폴더의 예전 `tui.cmd` 바로 가기는 지워서 실행 파일이 선택되게 합니다. 백그라운드 프로세스는 남기지 않습니다.

파일을 직접 받을 수도 있습니다.

https://github.com/N3skafe/tui_helper/releases

`tui.exe.sha256`은 `tui.exe`의 SHA-256입니다. Windows에서 exe를 직접 만들려면 아래 소스 준비를 마친 뒤 `.\build.ps1`을 실행합니다. 결과는 `dist\tui.exe`입니다.

## 소스 받기

프로그램을 수정하려면 이 프로젝트 폴더를 복사하거나 내려받은 뒤, 그 폴더에서 터미널을 엽니다.

## 준비

Windows:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
```

Linux:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

## 실행

이 폴더에서 cmd와 PowerShell은 시작 방법이 다릅니다. cmd는 현재 폴더를 검색하므로 `tui`가 `tui.cmd`를 실행합니다. PowerShell은 현재 폴더를 검색하지 않으므로 같은 `tui`를 찾지 못합니다. PowerShell에서는 `.\tui`를 사용합니다.

cmd, 이 폴더에서:

```bat
tui
```

PowerShell, 이 폴더에서:

```powershell
.\tui
```

소스를 PATH에 올리고 릴리스 exe 대신 그 소스를 실행하려면 명령을 한 번 등록합니다. 위의 가상환경이 필요합니다. `%LOCALAPPDATA%\tui_helper\tui.cmd`를 만들며, 그 파일은 이 폴더의 `tui.cmd`를 부릅니다. 같은 폴더에 `tui.exe`가 있으면 Windows는 exe를 먼저 실행합니다.

cmd, 이 폴더에서:

```bat
install.cmd
```

PowerShell, 이 폴더에서:

```powershell
.\install.cmd
```

그 창을 닫고 cmd 또는 PowerShell을 새로 엽니다. 그 다음 `tui`는 양쪽에서 동작합니다. 프롬프트는 `tui`를 친 폴더에서 열립니다.

명령을 등록하지 않고 직접 실행할 수도 있습니다.

```powershell
.\.venv\Scripts\python main.py
```

Linux:

```bash
.venv/bin/python main.py
```

프롬프트는 작업 디렉터리와 `>`입니다. 예: `W:\work> `. `help`는 명령과 키를 출력합니다.

## 조작

- 글자를 입력하면 후보가 입력줄 아래 한 열로 열리고, 오른쪽에 짧은 설명이 붙습니다. 이 단계에서는 명령을 실행하지 않습니다.
- `Ctrl+Space`는 목록을 엽니다.
- `Up` / `Down`은 목록이 열려 있으면 후보를 고릅니다. 고른 항목은 강조되고 입력줄에 미리 들어갑니다. 목록이 닫혀 있으면 이전 입력을 오갑니다.
- `Tab`은 고른 후보를 넣고 목록을 닫습니다. 목록이 닫혀 있으면 목록만 엽니다. 아직 고르지 않았으면 첫 후보를 넣습니다.
- `Enter`는 목록이 열려 있으면 후보를 반영하고 목록만 닫습니다. 줄을 실행하지 않습니다. 목록이 닫힌 뒤의 `Enter`가 줄을 제출합니다.
- `Esc`는 목록을 닫고, 화살표로 미리 넣었던 글자를 원래 입력으로 되돌립니다.
- 예전에 실행한 줄과 앞부분이 같으면 나머지가 흐리게 보입니다. `Right`로 그 제안을 받습니다.
- 입력 중 `Ctrl+C`는 그 줄만 취소합니다. 명령이 실행되는 동안의 `Ctrl+C`는 그 명령을 멈추고 프롬프트로 돌아옵니다. 프로그램은 끝나지 않습니다.
- `Ctrl+D`는 줄에 글자가 있어도 프로그램을 끝냅니다.

prompt_toolkit는 `prompt()`가 줄을 돌려준 뒤 멈춰 있습니다. 그 다음에 명령이 터미널을 사용합니다. 명령이 끝나면 프롬프트가 다시 열립니다.

입력 기록은 홈 디렉터리의 `.tui_helper_history`에 저장합니다. 공백으로 시작하는 줄은 저장하지 않습니다. 줄에 친 암호는 그 파일에 평문으로 남습니다. 파일을 만들거나 쓸 수 없으면 이번 실행 동안만 메모리에 둡니다.

## 명령

| 입력 | 동작 |
| --- | --- |
| `help` | 도움말. 셸을 부르지 않음 |
| `clear` | 화면 지우기. 셸을 부르지 않음 |
| `exit` | 종료. 셸을 부르지 않음 |
| `cd` | 이 프로세스의 작업 디렉터리를 출력 |
| `cd <dir>` | 이 프로세스의 작업 디렉터리를 바꿈. 다음 명령, 프롬프트, 경로 완성에 유지됨 |
| 그 외 제출된 줄 | 아래 셸이 포그라운드에서 실행 |

`cd`에 경로가 없거나 디렉터리가 아니면 `cd:`로 이유를 출력하고 현재 디렉터리는 유지합니다. `cd`는 경로 하나만 받습니다. `cd dir && other`처럼 셸 연산자가 있으면 그 줄 전체를 셸에 넘기고, 그 안의 `cd`는 프로세스 디렉터리를 바꾸지 않습니다.

없는 명령은 셸 오류와 `[exit N] command not found`로 알립니다. 다른 실패는 `[exit N]`, Ctrl+C로 멈춘 명령은 `[interrupted]`입니다.

빈 줄에서는 `help`, `clear`, `exit`, `git`, `docker`, `npm`, `cd`, `open`만 나옵니다.

Windows에서 첫 단어를 치면 다음도 앞글자로 맞습니다.

- `cmd /c help`의 명령 (`dir`, `copy`, `cls` 등)
- PATH의 `exe`, `bat`, `cmd`, `com` (`netsh`, `ipconfig` 등)
- PowerShell cmdlet, 함수, 별칭 (`Get-Process` 등)

같은 이름은 이 프로그램, cmd, PATH, PowerShell 순으로 하나만 남습니다. Linux에서는 cmd와 PowerShell 목록을 만들지 않습니다.

`git` 뒤에는 `git help -a`의 명령, 외부 명령, 별칭이 나옵니다. `commit`, `push`, `rebase`, `stash`가 포함됩니다. `!`로 시작하는 셸 별칭은 이름만 완성하고 실행하지 않습니다. `-`는 `git <명령> -h`의 옵션입니다. `log`와 `show`는 그 짧은 도움말에 없는 `--oneline`, `--graph`도 넣습니다. 브랜치, 태그, 원격, 경로는 그 명령이 쓸 때 이어집니다.

`netsh`나 `diskpart`만 입력하고 Enter를 누르면 그 프로그램으로 터미널을 넘기지 않습니다. 프롬프트가 `netsh>` 또는 `diskpart>`로 바뀌고, `wlan show drivers`나 `list disk`처럼 다음 단어가 이어집니다. `exit`로 원래 프롬프트에 돌아옵니다. `netsh wlan`처럼 컨텍스트만 바꾸면 프롬프트가 `netsh wlan>`가 됩니다. netsh 도움말은 단계마다 한 번만 읽습니다. `diskpart`는 디스크를 읽으려면 관리자 권한이 필요합니다. 이 프로그램은 UAC 창을 띄우지 않습니다. 권한 없이 `list`를 치면 `administrator permission is required`를 출력하고 프롬프트는 남습니다. 관리자 터미널에서 `python main.py`를 실행하면 `list disk`가 동작합니다. 스크립트는 `%LOCALAPPDATA%\tui_helper\scripts`에 현재 사용자만 읽도록 만든 뒤, diskpart가 끝나면 지웁니다.

`dir /b`, `sfc /sca`처럼 `/` 또는 `-`로 시작하는 토큰은 그 프로그램이 System32에 있거나 cmd 내장 명령일 때 `/?` 도움말에서 읽습니다. 그 외 이름은 고정 목록만 쓰거나 비워 둡니다. `docker`, `npm`, `cd`, `open`은 이 목록을 쓰지 않습니다. `sfc`는 스위치가 실제 콘솔에만 나와서 `/SCANNOW`, `/VERIFYONLY`, `/SCANFILE=`, `/VERIFYFILE=`를 따로 넣었습니다. 비슷한 글자 검색은 하지 않고, 목록을 만드는 동안 사용자가 친 명령은 실행하지 않습니다. PowerShell 이름 목록은 첫 검색 때 한 번만 읽습니다.

제출하면 `help`, `clear`, `exit`, `cd`만 이 프로그램이 처리합니다. 나머지는 셸로 갑니다.

`cd` 완성은 디렉터리만, `open` 완성은 파일과 디렉터리를 현재 위치에서 한 단계만 보여 줍니다. 이름에 공백이 있으면 완성 결과에 따옴표를 붙입니다. 이미 입력한 `'...'` 또는 `"..."`는 유지하고 닫습니다. 사용자가 친 `/` 또는 `\`는 유지하고, 아니면 운영체제 구분자를 씁니다. 숨김 이름은 접두사가 `.`일 때만 나옵니다.

## 셸

제출된 줄은 고치지 않고 새 셸 프로세스에 넘깁니다. 부모 cmd나 PowerShell 세션에 붙지 않고, 그 세션의 함수, 별칭, doskey, AutoRun, 내보내지 않은 셸 변수를 불러오지 않습니다.

- Windows cmd 명령과 PATH 프로그램: System32 `cmd.exe /d /s /c`와 제출된 줄. System32 경로는 Windows가 알려 줍니다. 다른 곳을 가리키는 `SystemRoot`는 무시합니다. `/d`는 CMD AutoRun을 건너뛰고, `/s`는 줄 안에 있던 따옴표를 유지합니다. NUL 문자가 들어 있는 줄은 시작하지 않습니다.
- PowerShell에만 있는 이름과 PowerShell처럼 보이는 줄(`$var = ...`, `if ($x)`, `[string]$x = ...`, `$_`, `@{`, `function`): System32 `WindowsPowerShell\v1.0\powershell.exe -NoProfile -Command`와 제출된 줄. 부모 PowerShell 세션은 아닙니다. 변수와 함수는 다음 제출까지 유지되지 않습니다. 줄 끝의 백틱은 다음 줄로 이어지지 않습니다.
- Linux: `/bin/sh -c`와 제출된 줄. `/bin/sh`가 없으면 `/usr/bin/sh -c`입니다. bash 로그인 셸이 아닙니다.

Python 프로세스가 가진 환경 변수(`PATH` 등)는 자식에 전달됩니다. 명령 안에서 `set`이나 `export`로 바꾼 값은 그 프로세스가 끝나면 사라집니다. 다음 제출은 새 셸입니다. 디렉터리를 다음 명령까지 유지하려면 이 프로그램의 `cd`를 사용합니다. 셸 안의 `cd`는 그 프로세스 안에서만 적용됩니다.

화면에 아무것도 출력하지 않고 0으로 끝나는 프로그램은 `[exit 0]`만 남깁니다.

## 제한

명령은 포그라운드에서 실행합니다.

- 편집기나 페이저 같은 전체 화면 프로그램은 터미널 상태가 어색하게 남을 수 있습니다.
- 작업 제어는 없습니다. `&`, `bg`, `fg`, 백그라운드 작업 추적을 다루지 않습니다.
- 셸 변수, 별칭, 함수는 제출 사이에 유지되지 않습니다.
- 권한 상승을 요청하지 않고, 실패한 명령을 자동으로 다시 실행하지 않습니다.
- 완성은 단순한 토큰만 봅니다. 백슬래시 이스케이프, 중첩 따옴표, `~`, `$변수`, 글롭, 파이프, `&&`, `;`, 리다이렉션은 후보 계산에 쓰지 않습니다. 제출된 줄 자체는 셸이 해석합니다.
- 경로 완성은 한 단계만 봅니다. 하위 디렉터리를 재귀적으로 찾지 않습니다.
- 공백이 있는 `cd` 경로는 `cd "my documents"`처럼 따옴표로 묶습니다.

메뉴가 터미널 너비보다 넓으면 라이브러리가 항목을 `...`으로 줄입니다. 한국어 파일 이름과 입력은 지원합니다. 터미널 인코딩은 UTF-8이 맞습니다. 터미널이나 IME가 `Ctrl+Space`를 가로채면 그 키는 이 프로그램까지 오지 않습니다.

## 테스트

Windows:

```powershell
.\.venv\Scripts\python -m unittest test_completion.py test_execution.py
```

Linux:

```bash
.venv/bin/python -m unittest test_completion.py test_execution.py
```

`test_completion.py`는 후보, 설명, 순서, 치환 위치를 확인합니다. `test_execution.py`는 명령 분류, 실행 결과, 실패와 없는 명령, `cd` 유지, 완성 수용이 실행되지 않는 것을 확인합니다. 둘 다 대화형 터미널을 열지 않습니다. Windows Terminal이나 Linux 터미널에서 직접 입력하는 동작, 창 크기 변경, 실제 콘솔에서 실행 중 Ctrl+C는 이 테스트로 확인하지 않습니다.

## 구현 기록

### 문제

Windows 한 줄에 cmd 내장 명령, PATH 프로그램, PowerShell 문법이 함께 들어갈 수 있습니다. 메뉴는 실행 전에 후보를 보여주고, 제출된 줄은 메뉴가 닫힌 뒤에 실행합니다.

### 구현하면서 확인한 동작

- `ddodiag`는 출력이 없고 종료 코드가 0입니다. 그 프로그램이 출력하지 않았기 때문에 화면에는 `[exit 0]`만 남습니다.
- `sfc /?`를 파이프로 읽으면 스위치가 나오지 않습니다. `/SCANNOW`, `/VERIFYONLY`, `/SCANFILE=`, `/VERIFYFILE=`는 고정 완성 목록입니다.
- `git log -h`에는 `--oneline`과 `--graph`가 없습니다. 그 옵션은 별도 목록입니다.
- `diskpart.exe`를 cmd 인용으로 넘기면 매개변수가 깨지고, diskpart는 스크립트를 읽기 전에 일반 권한 토큰을 거부합니다. 이 프로그램은 스크립트 파일로 `diskpart.exe /s`를 실행하고 UAC 창을 띄우지 않습니다. 이미 관리자로 실행 중이면 diskpart가 그 권한을 쓴다고 한 줄 출력합니다.
- cmd는 현재 폴더를 검색하고 PowerShell은 검색하지 않습니다. 이 폴더에서 cmd는 `tui`를 받아들이고 PowerShell은 `.\tui`가 필요합니다. 설치 폴더가 사용자 PATH에 있으면 새 터미널의 둘 다 `tui`를 받아들입니다.
- 한글 Windows는 OEM 코드 페이지를 쓰는 경우가 많고, 일부 도움말은 UTF-16으로 옵니다. 디코더는 UTF-16 BOM, 높은 NUL 비율, 엄격한 UTF-8, 콘솔 코드 페이지 순서로 읽습니다. 프로그램 화면은 영어로 고정합니다.

### 보안 점검

| 확인 | 수정 |
| --- | --- |
| PATH 앞의 `icacls`가 설치 중에 실행될 수 있음 | 두 설치 스크립트 모두 `[Environment]::SystemDirectory`의 `icacls.exe`를 호출 |
| 환경 변수로 릴리스 다운로드 주소를 바꿀 수 있음 | 주소는 `N3skafe/tui_helper`의 GitHub 릴리스 |
| diskpart 스크립트가 공용 임시 폴더에 생긴 뒤 권한이 좁혀짐 | `%LOCALAPPDATA%\tui_helper\scripts`를 먼저 현재 사용자 전용으로 잠그고, diskpart가 끝나면 스크립트를 삭제 |
| 줄 중간의 NUL이 Windows 명령줄을 자를 수 있음 | 프로세스를 시작하지 않고 오류를 출력 |
| `SystemRoot`가 실제 Windows 폴더와 다른 곳을 가리킬 수 있음 | 그 값은 무시하고 System32는 Windows에서 가져옴 |
| 다른 사용자가 기록 파일을 읽을 수 있음 | 파일 ACL은 현재 사용자. 공백으로 시작하는 줄은 저장하지 않음 |
| 액션 태그가 움직이면 워크플로가 실행하는 내용이 바뀜 | 워크플로의 각 액션을 커밋 SHA에 고정 |
| 설치 프로그램이 받은 exe와 릴리스 해시를 비교할 수 없음 | `tui.exe.sha256`가 64자리 해시일 때 검사 |

확인 뒤 설계 그대로 둔 항목입니다.

- `cmd.exe /d /s /c`로 `echo hello" & echo extra`를 실행하면 한 줄로 출력됐습니다. 두 번째 `echo`는 실행되지 않았습니다.
- `-nop -c ...`로 시작하는 PowerShell 줄은 스크립트 안의 명령 이름입니다. 그 스크립트 안에서 처리됩니다.
- 스위치 도움말은 System32의 `이름.exe /?`를 전체 경로로 실행합니다. PATH 앞에 있는 같은 이름 프로그램은 이 조회에 쓰지 않습니다.
- git 자동완성은 PATH의 `git`을 쓰고, 현재 폴더에 있는 git 바이너리는 건너뜁니다.
- 같은 릴리스의 해시 파일은 exe 바이트가 바뀌었는지를 보여 줍니다. 게시자를 증명하지는 않습니다. 인증서가 없어서 exe는 서명되어 있지 않습니다.
- 두 번 눌러 실행한 exe는 그 파일 자신을 설치합니다. 해시 검사는 `install-release.ps1`에 있습니다.
- 이 프로그램은 수신 포트를 열지 않고, 원격 측정을 보내지 않으며, 스스로 업데이트하지 않습니다.
- 기록 파일에 저장된 암호는 평문입니다. 제한 사항과 프로그램 도움말에 적어 두었습니다.

### 릴리스와 테스트

공개 릴리스는 v1.0.0, v1.1.0, v1.1.1입니다. 각 릴리스에 `tui.exe`와 `tui.exe.sha256`가 있습니다. v1.1.1은 2026-11-12에 공개된 빌드입니다. 2026-12-09 보안 수정은 `main`의 `8753dcd`에 있습니다. 그 수정이 들어 있는 exe는 다음 릴리스를 공개할 때 Releases 페이지에 올라갑니다.

## 라이선스

이 프로젝트는 MIT License입니다. `LICENSE` 파일을 보세요. 저작권 표시를 남기면 사용, 수정, 재배포할 수 있습니다.
