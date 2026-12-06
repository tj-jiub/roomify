# roomify — 실시간 3D 공간 캡처 + 스캔 불러오기 (웹앱)

아이폰 사파리에서 여는 웹앱. 두 가지 모드가 있다.

1. **촬영** — 카메라로 방을 한 바퀴 도는 동안 프레임을 360° equirect 파노라마에 실시간으로 투영해 칠하고,
   그 파노라마를 WebGL 구에 입혀 폰을 기울이거나 손가락으로 둘러본다.
2. **스캔 불러오기** — Polycam·RTAB-Map 같은 네이티브 SLAM 스캐너 앱에서 내보낸 **PLY / OBJ / GLB** 파일을
   파일 앱에서 골라 three.js 뷰어로 돌려본다. (앱 스토어 결제·서버 없이 0원 노선)

- 파일: `index.html` (기존 촬영 앱, 인라인 CSS/JS·raw WebGL) + `vendor/` (three.js r160 벤더링)
- 배포됨: **https://tj-jiub.github.io/roomify/** (GitHub Pages, `main` 루트) — 상세는 `DEPLOY.md`

## 구조

| 영역 | 설명 |
| --- | --- |
| 인트로 | 다크 톤, "촬영 시작"(주) + "스캔 불러오기"(보조). 촬영은 카메라·모션 권한을 같은 탭 핸들러에서 요청 |
| 스캔 | `<video>` 전체 화면 프리뷰 + 진행률 링 + 모노 라벨 + 우상단 실시간 미니 3D 프리뷰 |
| 뷰어 | 전체 화면 WebGL 구(반지름 10, 내부에서 봄), 드래그·핀치·자이로, 다시 찍기/이미지 저장/안내 |
| 폴백 | 모션 거부·미지원 → 수동 모드(30°씩 12컷) / 카메라 거부 → 안내 + 재시도 |
| 임포트 뷰어 | 파일 선택(또는 데스크톱 드래그&드롭) → 로딩 % → three.js 씬. 좌상단 파일명·삼각형·버텍스, 우상단 다른 파일/닫기, 하단 "안에서 보기" |

## 스캔 불러오기 모드

- **포맷**: `.ply`(ASCII/Binary LE, 버텍스 컬러, 면 없으면 포인트 클라우드로 표시), `.obj`(지오메트리만, MTL 제외),
  `.glb`(머티리얼/텍스처 포함). 그 외는 "지원하지 않는 형식이에요 — PLY·OBJ·GLB로 내보내 주세요"
- 파일 입력은 `accept=".ply,.obj,.glb,application/octet-stream,*/*"`. iOS 파일 앱이 확장자를 모르는 파일을
  회색으로 막는 경우가 있어 `*/*`를 함께 넣고, 확장자 검사는 JS에서 한다. input은 `display:none` 대신
  화면 밖 1px(`.file-hidden`)로 둔다(iOS의 프로그램 클릭 호환).
- **의존성**: `vendor/three.module.js`(r160) + `GLTFLoader`·`OBJLoader`·`PLYLoader`·`OrbitControls`·`BufferGeometryUtils`.
  `index.html`의 importmap이 `three` → `./vendor/three.module.js`. CDN 없음(MIT 라이선스 헤더 유지).
- **카메라**: 로드 후 bounding sphere 기준 자동 맞춤. 세로 화면에서는 가로 화각이 좁으므로
  `min(세로, 가로)` 화각으로 거리 계산. `minDistance = 반지름×0.008`이라 메시 안쪽까지 들어갈 수 있다.
- **조작**: 한 손가락 회전, 두 손가락 확대/이동(OrbitControls `TOUCH.ROTATE` / `DOLLY_PAN`).
- **표시**: 80MB 초과 파일은 경고 시트 후 계속/취소. 로딩 %는 FileReader 진행률(읽기 82%까지) → PARSING → FITTING.
  손상 파일(좌표 NaN·빈 지오메트리)은 한국어 토스트 후 인트로로 복귀.

## 핵심 수식 (촬영 모드)

- equirect 캔버스 2048×1024. 픽셀 → `lon = x/W*360`, `lat = (0.5 - y/H)*180`
- 프레임 yaw/pitch `y0/p0`에 대해 `dl = wrap180(lon-y0)`, `dp = lat-p0`
- `u = 0.5 + tan(dl)/(2·tan(HFOV/2))`, `v = 0.5 - tan(dp)/(2·tan(VFOV/2))`
- 프레임 화각은 긴 변 기준 `LONG_FOV = 62°` 하나로 계산: `focal = max(w,h)/2 / tan(31°)`,
  `HFOV = 2·atan((w/2)/focal)`, `VFOV = 2·atan((h/2)/focal)` → 세로/가로 프레임 모두 자동 처리
- `|u-0.5|≤0.5`, `|v-0.5|≤0.5`인 픽셀만 샘플. 후면 카메라라 미러링 없음
- 프레임이 겹치면 나중 프레임이 덮어쓴다(페더링 미구현)

## 검증한 것 / 안 한 것

검증(Chromium + 가짜 카메라, Playwright — `tests/import_verify.py`, `tests/verify_v2_scan.py`):
- 기존 촬영: 인트로 → 수동 모드 12컷 → 뷰어 → 저장 모달 → 다시 찍기, 콘솔 에러 0
- 임포트: PLY(버텍스 컬러 방) / OBJ 큐브 / GLB 큐브 / 포인트 클라우드 6만 점 / 97,200삼각형 PLY 로드·렌더,
  ASCII PLY / 97,200삼각형 PLY, 드래그 회전·휠 줌·**두 손가락 핀치**(CDP 터치)·드래그&드롭·"안에서 보기",
  미지원 확장자·80MB 경고·손상 파일 안내. **18/18 PASS**
- 샘플: `samples/` (`tests/make_samples.py`로 생성, 전부 합성). 배포본에는 `room.ply`·`cube.obj`·`cube.glb`만 올라간다
- 배포본 실서버(Chrome, https://tj-jiub.github.io/roomify/?v=2)에서 PLY·GLB 로드와 미지원 형식 안내까지 확인, JS 에러 0
- 스크린샷: `screenshots/` (10~19 임포트, `v2-scan/` 촬영 회귀)

미검증 (아이폰 실기기 필요):
- iOS Safari 파일 앱에서 `.ply`/`.obj`가 선택 가능한지(accept 필터), 큰 파일에서의 메모리 한계
- 실제 Polycam/RTAB-Map export 파일의 좌표 스케일·축·텍스처
- 실제 카메라 프레임 방향과 자이로 추적(기존 촬영 모드와 동일)

## 조정 포인트

- 프레임 화각이 다르게 느껴지면 `LONG_FOV` 값(62°)을 조정
- 캡처 간격/최대 프레임: `STEP_DEG=10`, `MIN_FRAME_GAP=150`, `MAX_FRAMES=60`
- 임포트 경고 기준: `SOFT_MAX = 80MB`, 포인트 크기: `반지름×0.0035`
