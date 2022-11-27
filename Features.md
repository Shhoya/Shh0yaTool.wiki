# Features

## Basic Shortcut
기본적으로 각 정보들은 아래의 단축키를 통해 컨트롤 됩니다.
- ESC : 창 종료
- F5 : 정보 새로고침
- Right click : 컨텍스트 메뉴 출력

## Process Information(Shortcut : F2)
프로세스의 전반적인 정보들을 출력합니다. 각 열의 정보는 아래와 같습니다.
- `Object`   : `EPROCESS` Object
- `Name`     : 프로세스 이름
- `LinkName` : 프로세스 파일의 링크 이름
- `Process ID` : 프로세스 ID
- `Base Address` : 프로세스의 기본 주소
- `Arch` : x86 or x64 프로세스
- `Is Hide` : 프로세스 숨김 여부(DKOM, Fake name)
- `Path` : 프로세스의 파일 경로

### Sub-Features
#### Details(Shortcut : Double click)
- CFF Explorer 를 통한 PE 정보를 확인합니다.

#### Modules
- 프로세스에 로드 된 모듈의 정보를 출력합니다.
    - `Module Name`    : 모듈 이름
    - `Module Address` : 모듈의 기본 주소
    - `Module Size`    : 모듈의 이미지 사이즈
    - `Module Path`    : 모듈의 파일 경로
- 모듈에 대한 덤프 기능 제공

#### Threads
- 프로세스 내 스레드 정보를 출력합니다.
    - `Kernel Object` : `ETHREAD` 오브젝트
    - `Thread ID` : 스레드 ID
    - `StartAddress` : 스레드의 시작 주소
    - `HideDebug` : `ThreadHideFromDebugger` 플래그
    - `Symbol` : 시작 주소에 대한 심볼 정보
    - `State` : 스레드의 상태(`KTHREAD STATE`)

#### Memory
- 프로세스 내 메모리 정보를 출력합니다.
    - `BaseAddress` : 메모리 영역의 기본 주소
    - `Type` : 메모리 정보 중 `State` 와 `Type` 에 대한 정보 (MSDN 참조)
    - `Size` : 메모리 영역의 크기
    - `Protection` : 메모리의 현재 보호 수준
    - `Allocated Base` : 할당 된 메모리의 기본 주소
    - `Allocated Size` : 할당 된 메모리의 크기
    - `Allocated Base Protection` : 할당 시 메모리의 보호 수준
- 실행 권한이 존재하는 메모리의 경우 하이라이트 기능이 동작합니다.
- Double Click 시, `HxD` 를 통해 메모리를 확인할 수 있습니다.
- 메모리 덤프와 `Alloc Base` 기준의 덤프가 가능합니다.

#### Memory Scan
- 프로세스 내 메모리에서 특정 바이트 패턴을 검색합니다.
    - `48 8b ?? ??` 와 같은 방식으로 패턴을 검색할 수 있습니다.
    - 하나의 페이징된 영역에서 패턴이 발견되면, 해당 메모리는 더 이상 검색하지 않습니다.
- 메모리의 보호 수준에 따른 스캔
- 패턴 옵션의 경우 중복 불가(바이트, 문자열)

#### VAD List
- `Virtual Address Descriptor` 에 대한 정보를 출력합니다.
    - 해당 컬럼에 대한 정보는 업데이트 예정입니다.
- 기능 업데이트 예정

#### Handle
- 프로세스 내 핸들에 대한 정보를 출력합니다.
    - `Object` : 오브젝트 타입에 대한 오브젝트
    - `Type` : 오브젝트 타입
    - `Name` : 오브젝트의 이름
    - `Handle` : 유저 모드의 핸들 값
    - `Desired Access` : 핸들의 권한
- 핸들의 권한 조작이 가능합니다.

#### Dump
- 각 프로세스, 프로세스 내 모듈 별 덤프가 가능합니다.
- 메모리 내 덤프가 가능합니다.


## Live Memory Viewer(Shortcut : F3)
디버깅만 되지 않을 뿐, windbg와 동일한 기능들로 구성하기 위한 프로젝트입니다.
대부분의 명령은 windbg를 따릅니다.
### Usage
- 10진수는 `0n<n>` 표현식을 이용합니다.
- 16진수는 `0x<n>` 또는 `<n>` 을 사용합니다.
- +,- 계산이 가능합니다. 자세한 내용은 `help` 명령을 통해 확인 가능합니다.
#### help
- 명령어의 도움말입니다.
#### clear
- 출력 창을 모두 지웁니다.

### Memory Read&Write
#### d (Display Memory)
- `d, db <address>`         : BYTE 단위 메모리 읽기
- `dw <address>`            : WORD 단위 메모리 읽기
- `dd <address>`            : DWORD 단위 메모리 읽기
- `dq <address>`            : QWORD 단위 메모리 읽기
- `!d, !dq <address>`       : 물리 메모리 읽기
- `d(~) <address> /p <pid>` : 프로세스 메모리 읽기

#### e (Entrt Value)
- `e, eb <address>` : BYTE 단위 메모리 쓰기
- `ew <address>`    : WORD 단위 메모리 쓰기
- `ed <address>`    : DWORD 단위 메모리 쓰기
- `eq <address>`    : QWORD 단위 메모리 쓰기
- `e(~) <address> /p <pid>` : 프로세스 메모리 쓰기

#### wm(Write Memory)
- `wm <address> <size(hex)>` : <address> 메모리를 <size>만큼 읽어 파일로 저장합니다.

#### memscan(Scan Kernel Memory)
- `memscan <Pattern>` : 최소 8 바이트의 패턴을 이용하여 메모리를 스캔합니다. 현재 고도화 진행 중입니다.
    - ex) memscan 48 83 ?? ?? ?? ?? 4E ?? , `00` 은 포함할 수 없으며 이는 `??` 으로 대체해야 합니다.

### ETC Features
#### u (Unassemble)
- `u <address>`     : 해당 주소의 바이트 코드를 어셈블리 코드로 변환하여 출력합니다.
    - 자동으로 해당 주소의 심볼을 다운로드 받고, 다시 명령어 입력 시 해당 심볼명과 함께 출력됩니다.
- `u <symbol name>` : 해당 심볼에 해당하는 주소의 바이트 코드를 어셈블리 코드로 변환하여 출력합니다.
    - ex) u ExAllocatePool, u ci!CiInitialize ... nt 외의 모듈의 경우 `<modulenaame>!<symbol name>` 형태입니다.

#### dt (Display Type)
- `dt <type name> <address>` : 해당 데이터 타입에 맞춰 주소의 값들을 출력합니다.
    - 모든 타입을 보기 위해선 `Symbol Parser` 를 이용할 수 있습니다. 현재 nt type만 지원하며, 추가 예정입니다.
    - ex) dt _EPROCESS <address>

## Pool Memory Viewer(Shortcut : CTRL+P)
현재 커널에 존재하는 `NonPagedPool` 목록을 출력합니다.
지속적으로 커스텀하고 있으며, 목적은 커널 풀 내의 비정상적인 코드를 감지하는 것 입니다.

## Kernel Device Viewer(Shortcut : CTRL+D)
현재 커널에 존재하는 디바이스 목록을 출력합니다.
`DeviceName` 왼쪽에 화살표를 클릭하거나 더블 클릭하면, 해당 디바이스의 Major function 목록을 확인할 수 있습니다.

## Object Callbacks Viewer(Shortcut : CTRL+O)
현재 커널에 존재하는 모든 오브젝트 콜백을 출력합니다.
컨텍스트 메뉴를 통해 해당 콜백을 삭제 시도를 할 수 있습니다. 각 드라이버의 동작에 따라 BSOD가 유발될 수 있으므로 안전하지 않은 동작입니다.

## Notify Routines Viewer(Shortcut : CTRL+N)
현재 커널에 존재하는 모든(`Process, Thread, Image`) 알림 루틴을 출력합니다.
컨텍스트 메뉴를 통해 해당 알림 루틴을 삭제할 수 있습니다.

## Kernel Thread Viewer(Shortcut : CTRL+T)
현재 커널에 존재하는 모든 시스템 스레드를 출력합니다.
탐지용도로 자세한 내용은 현재 공개 불가입니다.

## Kernel Table List
### System Service Descriptor Table
- nt, win32k 에 존재하는 SSDT 를 모두 출력합니다.
### Hal Dispatch Table
- HalDispatchTable, HalPrivateDispatchTable 을 출력합니다.(현재 Private Table 버그로 인해 사용 불가, 버그 픽스 예정)

## Process Monitor(Shortcut : F4)

작성 중...

