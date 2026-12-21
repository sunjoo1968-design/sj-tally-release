## SJ-Tally 1.11.0 · SunjooAn

OBS 33 Windows x64. 방송 후 OBS와 허브를 종료하고 SJ-Manager 0.2.10 이상에서 버전 확인 → SJ-Tally Hub 업데이트를 누르세요. 허브와 브리지가 각각 1.11.0인지 확인하세요. 0.2.10으로 신규 설치 시 내장된 1.10.0 설치 후 한 번 더 버전 확인과 업데이트가 필요합니다.

- Native 모드에서 리스너에 배정한 장면과 소스를 브리지에 등록합니다. 배정 변경과 재연결 시 자동 갱신합니다. 중첩 장면, 그룹, 공유 소스를 판별하기 위해 현재 송출·미리보기 경로는 계속 확인합니다.
- 집중 감시 중 전체 장면 정기 조회를 생략합니다. 배정 화면에 필요한 목록은 별도로 가져옵니다. 구형 브리지, 미배정 또는 지원 범위를 벗어난 배정에는 기존 조회 방식을 사용합니다. 기존 Native 선택과 리스너 설정, 펌웨어는 유지합니다.
- OBS 33.0.3 라이브러리의 격리 시험에서 장면 300개, 감시 대상 8개, 상태 확인 750회 기준 전체 장면 목록 호출이 750회에서 0회로 감소했습니다. 브리지 응답을 재생한 6초 웹소켓 모의 시험에서 대기 데이터 6,990→2,160바이트, 전환·표시 변경 24회 시 52,836→19,584바이트를 확인했습니다. 실제 방송 전 탈리와 장면 전환을 확인하세요.
- 복구 시 OBS와 허브를 종료하고 SJ-Backup으로 시작하는 허브 백업 폴더의 두 실행 파일과 SJ-Manager-Backups의 sj-tally 백업에 있는 DLL 및 data/manifest.json을 원래 위치에 각각 복사하세요.

[브리지 소스 및 라이선스](https://github.com/sunjoo1968-design/OBS-tally/tree/obs-link-tally-v1.11.0/source/obs-tally-bridge)

[SJ-Manager 최신판](https://github.com/sunjoo1968-design/sj-manager/releases/latest) · Windows x64 · 라이선스는 ZIP의 licenses 폴더에 있습니다.
