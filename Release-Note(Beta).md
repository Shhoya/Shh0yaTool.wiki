## Version 1.2
### Bug Fix
- Heap Corruption fix and bug fix

### Update
- `Symbol Parser`
    - 심볼 파싱 기능이 추가되었습니다. 리버서들에게는 클래스 또는 구조체의 각 멤버 오프셋이 매우 중요한 역할을 하기 때문입니다.
- `Live Memory Viewer`
    - `dt`, `setsym` 명령어가 추가되었습니다.
    - `setsym <symbol path> <file path>`
    - `dt <typename> <address>`
- `SSDT Viewer`
    - nt, win32k 의 ssdt viewer 가 추가되었습니다.
- `VMX Feature`
    - VMM 활성화 등 현재 기능은 추가되었으나 안정성 확보를 위해 비활성화 되어 있습니다.

## Version 1.1
### Bug Fix

- 최초 실행 시 심볼 다운로드 지연으로 인한 `Notify Routine List` 또는 `Object Callback List` 를 불러오지 못하던 버그 수정
- `Kernel Device Viewer`
    - 현재 사용되지 않는 기능에 대한 제거(dump)
- `Live Memory Viewer`
    - 텍스트가 선택된 상태에서 명령어를 입력할 경우, 폰트나 컬러가 변경되던 버그 수정
- 일부 폰트가 깨지는 현상을 수정하였습니다.
- Windows 11 호환성이 안정화되었습니다.

### Update
- 편의 기능 업데이트
- Kernel Thread Viewer**(New)**
    - 시스템 스레드에 대한 간략한 요약 정보입니다.
    - 더블 클릭을 통해 해당 스레드의 콜 스택을 추적할 수 있습니다.(가능한 경우)
    - `Reason` 필드의 경우 비공개된 조건에 따라 변경됩니다.

    ![](https://github.com/Shhoya/Shh0yaTool/blob/main/Rsrc/1.1_00.png?raw=true)
- Process Information
    - `User Thread View` 추가되었습니다.(비실시간)
    - 디버거로부터 보호되고 있는 스레드를 확인할 수 있습니다.
    - 심볼 확인이 가능합니다.
    
    ![](https://github.com/Shhoya/Shh0yaTool/blob/main/Rsrc/1.1_01.png?raw=true)
- ObjectCallbacks Viewer
    - 콜백 함수를 제거가 추가되었습니다.
    - 일반적으로 오브젝트 콜백의 경우 드라이버가 언로드 되는 시점에 함께 제거됩니다. 때문에 무분별한 제거는 BSOD를 유발할 수 있습니다.
    
    ![](https://github.com/Shhoya/Shh0yaTool/blob/main/Rsrc/1.1_02.png?raw=true)
- NotifyRoutines Viewer
    - `Process`, `Thread`, `Image` 에 대한 `NotifyRoutine` 제거가 추가되었습니다.
    
- Live Memory Viewer
    - 기존에 다운로드 받는 기본 심볼 정보 외에 실시간으로 심볼을 다운로드 받도록 변경되었습니다.
    - 심볼이 존재하는 경우 다운로드를 시도하며, 다운로드가 완료되면 아래와 같이 심볼이 나타납니다.

    ![](https://github.com/Shhoya/Shh0yaTool/blob/main/Rsrc/1.1_03.png?raw=true)
## Version 1.0
- `Shh0yaEx` 도구를 공개용으로 변경하여 `Shh0yaKit` 이란 이름으로 새롭게 릴리즈 되었습니다.