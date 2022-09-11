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
- 