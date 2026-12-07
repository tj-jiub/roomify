# roomify — 순수 3D 구조 스캐너 (웹앱)

카메라로 공간을 비추며 걸으면 **벽과 모서리를 읽어 실시간 메쉬와 2D 평면도를 쌓고**,
그 구조를 **3D 와이어프레임**으로 돌려보는 단일 HTML 앱. 사진은 저장하지 않는다.

- 파일: `index.html` (인라인 CSS/JS) + `vendor/` (three.js r160, 3D 뷰어용)
- 배포: **https://tj-jiub.github.io/roomify/?v=4** (GitHub Pages · `main` 루트) — 상세 `DEPLOY.md`
- 실기기: 아이폰 사파리 세로 화면 기준(`100dvh`). `?v=4`로 캐시 구분.

## 화면

| 화면 | 내용 |
| --- | --- |
| 인트로 | "스캔 시작" 버튼 하나. 탭 핸들러 안에서 후면 카메라(`facingMode: environment`)와 `DeviceOrientationEvent`·`DeviceMotionEvent` 권한을 함께 요청 |
| 스캔 | 위 55% 라이브 카메라(`playsinline muted autoplay`) + 실시간 메쉬 캔버스, 아래 45% 종이색(`#f2efe6`) 평면도 |
| 3D | 누적된 평면도 벽 + 바닥 그리드 + 이동 경로. 드래그 회전·핀치 줌, "다시 스캔"으로 복귀 |

- 상단: `SCAN` 상태·경과 시간, `MESH ON/OFF`, `RESET`, `3D VIEW`
- 하단: `WALKED` · `CELLS` · `EDGES`, `1 m` 축척, 빨간 위치/방향 화살표, 시야 부채꼴

## 처리 방식

**엣지/메쉬 (카메라)**
- 프레임마다 `<video>`를 160px 오프스크린 캔버스(세로 영상은 120×160)로 축소해 grayscale → Sobel.
  카메라 영상은 저장하지 않고 이 저해상도 버퍼에서만 분석한다.
- 오버레이 4겹: ① 강한 엣지의 짧은 스티플(수직/수평 방향) ② 8px 셀 삼각 패치 ③ 1px 이상 이어진
  수직·수평 구조선(문틀·바닥선) ④ 저대비 표면의 성긴 점망. 색은 화면 행 기준 깊이 힌트
  (가까운 아래 = mint → 먼 위 = magenta). 밝은 영상 위에서도 읽히도록 어두운 밑선을 깐다.

**평면도 (점유 격자)**
- 방향: `DeviceOrientationEvent`의 compass heading(없으면 alpha, 없으면 광학 흐름).
- 이동: `DeviceMotionEvent` 가속도 크기 편차 피크(≥2.6 m/s², 270ms 간격) → 보폭 0.62m.
  가속도 센서가 아예 없으면 광학 흐름으로 0.32 m/s 천천히 전진.
- 광학 흐름: 중앙 밴드의 프레임 간 수평 시프트(−8..8px) → 자이로가 없을 때 방향 대체.
- 전방 프레임을 44열로 나눠 열별로 바닥-벽 접합선(수평 엣지)을 찾고
  `d = 카메라높이(1.34m)·f / (row − horizon)`로 거리 추정. 중앙값 스무딩 후 그 거리까지 자유 공간을 채운다.
- 격자 0.08m · 256×256(±10m). 자유 공간 경계를 2칸 두께 검은 벽 픽셀로 그려 평면도가 된다.
- `RESET`은 격자·경로·통계를 비우고 시작점으로 되돌린다.

**3D 뷰어**
- 자유 공간 경계 셀을 2.45m 높이의 벽으로 세우고 1m 간격 수직선을 더한 와이어프레임(텍스처 없음).
- 바닥 0.5m 그리드, 이동 경로(주황), 시작점 링. 구조 크기에 맞춰 카메라를 자동 피팅하고
  `OrbitControls`로 회전·확대. 구조가 없으면 안내 문구.

## 한계

- 실제 SLAM·거리 측정이 아니라 **단안 근사**다. 걸음 수·보폭·heading 오차가 누적되고,
  바닥 접합선이 약한 곳(카펫·유리·어두운 곳)에서는 평면도가 덜 채워진다.
- iOS는 권한을 매번 물을 수 있고, 자이로가 없으면 흐름 추정만으로 동작한다.
- 데스크톱 크롬은 카메라·모션 센서가 없어 흐름 기반으로만 움직인다.

## 검증

```bash
python3 -m http.server 8123 --directory apps/roomify
python3 apps/roomify/tests/verify_v4.py        # 인트로→스캔→3D, 콘솔 에러 0, screenshots/v4/
python3 apps/roomify/tests/verify_v4_edges.py  # 작은 화면·카메라 거부
```

- `tests/corridor.y4m` — PIL로 만든 합성 코리도르 영상(360×480, 12fps, 10s).
  Chromium `--use-file-for-fake-video-capture`로 카메라 입력처럼 재생해 실제 장면에서의
  엣지·평면도 동작을 확인한다. 생성: `tests/make_corridor_video.py`
- 스크린샷: `screenshots/v4/`
