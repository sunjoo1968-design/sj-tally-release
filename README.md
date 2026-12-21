## SJ-Tally 1.10.0 · SunjooAn

SJ-Manager 0.2.10 이상에서 OBS 33과 허브를 종료한 뒤 버전 확인 → SJ-Tally Hub 업데이트를 누르세요. 최초 설치에도 같은 패키지를 사용합니다. 기존 허브 경로와 설정, 펌웨어 및 배정은 유지합니다. 구형 매니저로 허브만 교체했다면 매니저 업데이트 후 브리지 업데이트를 누르세요.

- 기존 Native 사용 시 브리지가 OBS 내부에서 약 80ms마다 상태를 비교하고 변경 번호와 주기적인 연결 확인 신호를 전송합니다. 장면 전환과 소스 표시 변경은 즉시 조회합니다. 구형 브리지 또는 알림 중단 감지 시 100ms 조회로 복귀합니다. Native 사용 설정은 변경하지 않습니다.
- 장면 100개, 60초 모의 시험에서 1.9.2 대비 대기 요청 600→62건, 표시 변경 30회 시 630→92건입니다. 브리지 알림을 포함한 별도 6초 모의 시험에서 대기 데이터 23,777→3,103바이트, 24회 변경 시 31,158→24,619바이트였습니다. 실제 방송 장비 성능은 별도 점검이 필요합니다.
- 복구 시 OBS와 허브를 종료하고 허브의 SJ-Backup 폴더에서 실행 파일 두 개를, SJ-Manager-Backups의 sj-tally 백업에서 DLL과 data/manifest.json을 각 원래 위치에 복사하세요.

[브리지 소스 및 라이선스](https://github.com/sunjoo1968-design/OBS-tally/tree/obs-link-tally-v1.10.0/source/obs-tally-bridge)

[SJ-Manager 최신판](https://github.com/sunjoo1968-design/sj-manager/releases/latest) · Windows x64 · 라이선스는 ZIP의 licenses 폴더에 있습니다.
