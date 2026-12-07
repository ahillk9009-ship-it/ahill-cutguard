# CutGuard 배포 검증 결과

## 0.2.3 — 2026-12-07

보고서 표시만 고친 패치 릴리스입니다. 검사 동작, 보고서 JSON 스키마 `1.0`, 후보 판정과 검토 JSON 형식은 0.2.2와 같습니다. 새로 렌더링하는 HTML 보고서의 상단 버전 표시가 고정 문구 `0.1` 대신 보고서에 기록된 버전을 따르며, 이미 만들어진 보고서 파일은 다시 쓰지 않습니다. 변경은 [PR #2](https://github.com/ahillk9009-ship-it/ahill-cutguard/pull/2)의 `cutguard/report.py` 한 줄입니다.

- 원격 CI, 버전 범프 커밋 `a6d6574`: [tests](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/47739485673)와 [release-check](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/47739485710) 전 작업 성공. release-check의 [windows-gui](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/47739485710/job/146367137376), [browser Ubuntu](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/47739485710/job/146367137342), [browser Windows](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/47739485710/job/146367137282), [package](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/47739485710/job/146367136937) 모두 성공했습니다.
- 로컬(Linux, Python 3.12.16, FFmpeg 9.0.2): `python -m unittest discover -s tests -v` 33개 중 32개 통과, 실패·오류 0. Tkinter가 설치되지 않은 환경이라 GUI 시작 오류 경로 테스트 1개만 생략됐고, 실제 Windows Tk 검증은 위 release-check 작업에서 수행했습니다.
- 데모 재검사: `python -m cutguard scan demo/demo.mp4 --srt demo/demo.srt --out ...` 결과 후보 9개. HTML 상단 `AHILL LAB / CUTGUARD 0.2.3`, `report.json`의 `version` `0.2.3`·`schema_version` `1.0`을 확인했습니다.
- 소스 ZIP은 태그 시점 트리를 `git archive`로 묶어 만들며, 0.2.2 ZIP과 같은 68개 파일 구성입니다.
- 0.2.2에서 남은 한계는 그대로입니다: 실제 편집 영상 정확도 평가와 실제 브라우저 보고서 화면·OS 파일 선택창을 통한 검토 JSON 저장/복원의 수동 검증은 미완료입니다.

## 0.2.2 — 2026-09-17
#  판정 — 2026-09-17

소스 업로드 커밋 `4c05c3fde45c3a1378ad4bb7f71c6469bf44c430`의 GitHub Actions 자동 검증은 모두 통과했습니다. 아래 결과는 해당 커밋의 실행 로그에서 확인했습니다. 이후 커밋은 해당 SHA의 Actions 결과를 별도로 확인해야 합니다.

문서 갱신 커밋 `dd5146b0cd502aa568b5b45f1b63d5445af00a86`의 [tests](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/35208423067)와 [release-check](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/35208423057)도 같은 검증 범위에서 모두 통과했고 로그를 확인했습니다. 원본 데모 추가 이후 최신 커밋의 CI 링크·결과와 병합 상태는 [PR #1](https://github.com/ahillk9009-ship-it/ahill-cutguard/pull/1)에 기록합니다.

메인테이너가 2026-09-17 저장소 공개 전환과 **v0.2.2 공개 알파 릴리스**를 승인했습니다. GitHub에서는 pre-release로 구분하고 소스 ZIP과 검증 범위를 제공합니다. PyPI 배포나 Windows 독립 실행파일은 제공하지 않습니다. 수동 보고서 검증과 현업 정확도 평가가 남아 있으므로 안정판으로 소개하지 않습니다.

원본 데모가 포함된 main `105a0e1b5e67a45a299b07f4248cba46d5b6425c`의 [tests](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/35210307887)와 [release-check](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/35210307928)는 모두 통과했으며 전체 테스트·GUI·두 OS Chromium·패키징 로그를 확인했습니다.

#  원격에서 직접 확인한 결과

| 검증 | 실행 환경·범위 | 결과·근거 |
|---|---|---|
| 핵심 테스트 | Ubuntu/Windows × Python 3.10/3.12, 조합별 28개 | 4개 작업 모두 성공: [tests](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/35207563763) |
| 전체·영상 통합 테스트 | Ubuntu, Python 3.12, FFmpeg 설치 후 unittest 전체 실행 | 33개 통과, 실패·오류·생략 0: 같은 tests의 video 작업 |
| Windows GUI | 실제 Tk 창·컨트롤·이벤트 루프, 한국어 SRT의 작업 스레드 검사, 보고서 생성·열기 요청 | 성공: [windows-gui](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/35207563764/job/105156958317) |
| Chromium | Ubuntu, 필터·판정/메모·실제 JSON 다운로드·새로고침 후 가져오기·다른 보고서 거부·390px 너비·JS 오류 확인 | 성공: [browser Ubuntu](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/35207563764/job/105156958689) |
| Chromium | Windows, 위와 같은 브라우저 검증 | 성공: [browser Windows](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/35207563764/job/105156958545) |
| 패키징 | Ubuntu, wheel·sdist 빌드와 두 파일의 twine check | 모두 성공: [package](https://github.com/ahillk9009-ship-it/ahill-cutguard/actions/runs/35207563764/job/105156958522) |

실패한 작업은 없으므로 검사 코드 수정이나 기존 실행 재시도는 하지 않았습니다. Actions의 Node 런타임 폐기 예정 경고와 MANIFEST 제외 대상 부재 경고는 있었으나 작업은 성공했습니다.

#  원본 데모 추가 시 로컬 검증

- Windows / Python 3.14.6 / FFmpeg 9.0에서 `python -m unittest discover -s tests -v`: 33개 통과, 실패·오류·생략 0. 영상 통합 테스트 5개를 포함합니다.
- 사용자가 첨부한 원본 `demo/demo.mp4`: 2,089,523바이트, Git blob SHA `2b035d0187f9da9fb222e3d36f9e8a04f3706a22` 일치.
- ffprobe: MPEG-4 영상, 640×360, 25fps, 7.000초. FFmpeg 전체 디코딩 오류 0.

#  검증의 한계

후속 Windows 실제 사용 검증에서는 START_WINDOWS.bat을 호출하는 실행파일, 한글 GUI, 실제 영상·SRT·출력 폴더 선택창과 검사 완료를 확인했습니다. 저장된 완료 화면과 새 report.json의 후보 9개를 확인했고, 작업자가 기본 Edge 보고서 창의 자동 생성을 보고했습니다. 입력 영상·SRT 및 기존 보고서 2개의 작업 전후 SHA-256은 일치했습니다. 보고서 내용에 접근하기 전 Computer Use가 현재 URL을 충분히 확인할 수 없다는 보안 제한으로 중단됐습니다. 이 중단은 제품 오류로 확인된 것이 아닙니다. 실제 브라우저 화면·이미지·버튼·잘림 및 네이티브 검토 JSON 저장/불러오기·다른 보고서 거부는 미실행입니다.

- 자동 GUI 검증은 `askdirectory`, 오류 메시지 상자와 `webbrowser.open`을 모킹하며 입력 SRT 경로는 자동 입력합니다. 위 후속 실제 사용 검증과 자동 검증의 범위를 구분합니다.
- 브라우저 검증은 실제 headless Chromium과 파일 다운로드를 사용하지만, 가져오기는 Playwright의 `set_input_files`로 수행합니다. OS 파일 선택창을 직접 조작하지 않습니다. 390px에서 가로 넘침을 검사했으며 전체 화면의 수동 시각 검수나 다른 브라우저 지원을 증명하지 않습니다.
- 자동 GUI·브라우저 smoke 검증은 합성 SRT 기반입니다. Windows FFmpeg 영상 통합은 로컬 전체 테스트에서, GUI 영상 검사 완료는 후속 데모 검증에서 확인했습니다. 실제 편집 영상의 정확도·시간 절감은 측정하지 않았습니다.
- 원격 package 작업은 빌드와 메타데이터를 검사합니다. 소스 폴더 밖 독립 wheel 설치 검증까지 실행하는 작업은 아닙니다.
- 이전 Linux 작업에서 wheel RECORD 해시·크기 확인, 별도 가상환경 설치 후 소스 폴더 밖 CLI 실행과 오류 SRT 4개 탐지를 확인했다는 인계 기록이 있습니다. 이번 세션에서 그 이전 실행을 재현하거나 원본 로그를 재확인한 것은 아닙니다.

#  업로드와 병합 상태

- [PR #1](https://github.com/ahillk9009-ship-it/ahill-cutguard/pull/1): `verify/v0.2.2` → `main`.
- 초기 커밋 `de54a92a0e7b7303ec08641574e4fbd0e9e737fd`와 소스 업로드 커밋 `4c05c3f`의 67개 경로를 보존하고 원본 `demo/demo.mp4`를 추가해 전체 68개 경로를 구성했습니다. 검증 문서 내용은 실제 결과에 맞춰 갱신했습니다.
- 이전 실행 환경 경로에 접근할 수 없어 사용자가 원본 영상을 첨부했습니다. 파일 크기와 Git blob SHA를 확인했으며 다른 영상으로 대체하거나 재생성하지 않았습니다.
- main 통합 조건은 원격 68개 파일·영상 SHA/크기 일치와 최신 tests·release-check 성공입니다. 기존 커밋을 보존하는 merge commit을 사용하며 강제 push나 커밋 삭제는 하지 않습니다. 병합 및 병합 후 main CI의 실제 결과는 PR에 기록합니다.

#  공개 준비 판단

원본 파일 구성과 자동 검증, Windows 실행·선택·검사 완료의 근거를 확보했습니다. 현재까지 확인된 제품 오류는 없지만 미실행 항목이 있으므로 무결함을 의미하지 않습니다. 메인테이너 승인에 따라 제한을 명시한 공개 알파로 배포합니다. 보고서 화면·검토 파일의 수동 검증과 실사용 평가는 남아 있습니다.
