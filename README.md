# ScreenCap

트레이에 상주하는 Windows 화면 캡처 · 편집 · 녹화 도구입니다.

- **캡처**: 직접 지정(드래그 영역 / 마우스 아래 창·UI 요소 클릭, 휠로 선택 단위 변경), 사각 영역, 창, 단위 영역, 전체 화면, 지정 크기(비율·프리셋), **스크롤 캡처**(웹페이지·앱 창을 자동으로 스크롤하며 이어 붙임, 고정 헤더·사이드바 처리), 지연 캡처, 마지막 영역 다시 캡처
- **화면 녹화**: MP4(시스템 소리·마이크 녹음 가능) / GIF, 일시정지, 마우스 포인터 표시 전환
- **편집**: 펜·형광펜·선·화살표·사각형·원·텍스트·번호·모자이크·흐리게·자르기·선택 복사·스포이트·지우개(원본으로 되돌림), 회전·반전·테두리, 이미지별 실행취소
- **내보내기**: 클립보드 복사, 빠른 저장, 끌어서 탐색기·메신저에 놓기, 최근 캡처 목록

## 설치 / 업데이트

PowerShell에 붙여 넣고 실행합니다. 관리자 권한은 필요 없습니다.

```powershell
irm https://github.com/hankalam/screencap-release/releases/latest/download/install.ps1 | iex
```

- `%LOCALAPPDATA%\Programs\ScreenCap\`에 설치하고 시작 메뉴("ScreenCap"), "설정 → 앱 → 설치된 앱"에 등록합니다. 처음 설치할 때는 Windows 시작 시 자동 실행도 켭니다(트레이 메뉴에서 끌 수 있음).
- 같은 명령을 다시 실행하면 최신 버전으로 업데이트됩니다. 설정·최근 캡처는 유지됩니다.
- 설치 없이 쓰려면 [Releases](https://github.com/hankalam/screencap-release/releases/latest)에서 `ScreenCap.exe`만 받아 실행해도 됩니다. .NET 설치는 필요 없습니다.

## 기본 단축키 (설정에서 변경 가능)

| 단축키 | 기능 |
|---|---|
| Ctrl+Shift+C | 직접 지정 캡처 (선택 화면 위쪽 도구상자에서 캡처 종류·결과를 바꿀 수 있음) |
| Ctrl+Alt+Shift+W | 창 캡처 |
| Ctrl+Alt+Shift+D | 단위 영역 캡처 |
| Ctrl+Alt+Shift+A | 전체 화면 |
| Ctrl+Alt+Shift+F | 지정 크기 |
| Ctrl+Shift+X | 스크롤 캡처 |
| Ctrl+Alt+Shift+R / G | MP4 / GIF 녹화 시작·정지 |

트레이 아이콘 더블클릭 → 뷰어(최근 캡처), 오른쪽 클릭 → 전체 메뉴.

## 필요한 것

- Windows 10/11 (x64)

## 제거

"설정 → 앱 → 설치된 앱"에서 "ScreenCap"을 제거합니다. 설정(`%APPDATA%\ScreenCap\`)과 최근 캡처(`%LOCALAPPDATA%\ScreenCap\`)는 남으며, 필요 없으면 직접 지웁니다. 저장한 캡처 파일(기본 `사진\ScreenCap`)은 지우지 않습니다.

## 참고

- 서명하지 않은 exe입니다. **스마트 앱 컨트롤**이 켜진 PC에서는 실행되지 않을 수 있고, 처음 실행할 때 SmartScreen 경고가 나올 수 있습니다.
- 개인 프로젝트입니다.
