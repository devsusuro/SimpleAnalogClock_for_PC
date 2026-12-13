# Simple Analog Clock for PC

버전 0.1.19 · Windows, macOS, Linux용 아날로그 데스크톱 시계

Windows x64 배포본은 `Simple Analog Clock for PC.exe`를 실행하면 됩니다. 이 소스에서 직접 빌드하는 방법은 아래에 있습니다.

- Windows에서는 시계 본체가 바탕화면에 떠 있는 동안 작업표시줄에 표시되지 않습니다. 시계를 종료하려면 우클릭 메뉴의 `닫기`를 선택합니다.
- Windows에서는 같은 모니터 안에 시계의 가로와 세로가 각각 절반 넘게 남도록 위치를 제한합니다. 모니터 연결이나 분리로 화면 배치가 바뀌면 필요한 경우 위치를 보정합니다.
- Windows에서 `항상 위`가 켜져 있으면 설정된 간격마다 키보드 포커스를 유지하면서 시계의 창 순서를 다시 적용합니다. `옵션 → 항상 위 새로고침 시간`의 기본값은 30분입니다.

## 소스 빌드

Rust 1.88 이상과 대상 플랫폼의 네이티브 빌드 도구가 필요합니다. Windows에서 MSVC Rust 도구를 사용한다면 Visual Studio의 C++ 빌드 도구와 Windows SDK를 설치합니다. 프로젝트 폴더에서 다음 명령을 실행합니다.

```sh
cargo build --release --locked
```

Windows에서는 `target/release/simple-analog-clock.exe`가 생성됩니다. macOS와 Linux에서는 `target/release/simple-analog-clock`이 생성됩니다.

Clock Sans KR은 Noto Sans KR의 일부 글자를 추려 이름을 바꾼 글꼴입니다. 각 글꼴의 SIL Open Font License는 `assets` 폴더의 `OFL*.txt`에 포함되어 있습니다.
