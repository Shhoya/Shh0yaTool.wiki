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
