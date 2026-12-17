<a name="readme-top"></a>

<div align="center">

# Sahur Maze

**퉁퉁퉁 사후르에게 쫓기며 미로를 빠져나가는 3D 웹 게임**

<img src="https://img.shields.io/badge/Three.js-0.176-000000?logo=threedotjs&logoColor=white" alt="Three.js 0.176">
<img src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" alt="Vite 6">
<img src="https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">

[게임 방법](#게임-방법) | [구현](#구현) | [실행](#실행) | [에셋 출처](#에셋-출처)

</div>

<br>

## 게임 방법

발레리나 카푸치나가 되어, 뒤쫓아 오는 퉁퉁퉁 사후르에게 잡히기 전에 출구를 찾습니다.

| 조작 | 동작 |
|---|---|
| `W` `A` `S` `D` | 이동 |
| 마우스 | 시점 회전 (플레이 중에만 포인터 고정) |
| 왼쪽 `Shift` | 달리기 (스태미나 소모) |

- **시점**: 시작 전에 1인칭과 3인칭 중 하나를 고릅니다.
- **난이도**: 쉬움, 보통, 어려움에 따라 미로 크기와 샛길 수가 달라집니다.
- **스태미나**: 달리면 줄고, 멈추면 천천히 찹니다. 잔량에 따라 바 색이 초록, 주황, 빨강으로 바뀝니다.
- **위험 신호**: 사후르가 가까워지면 화면이 붉어지고 긴장감 있는 음악이 겹쳐 커집니다.

<br>

## 구현

### 매판 새로 만드는 미로

[`generateMaze`](src/main.js)가 판마다 미로를 새로 만듭니다.

1. 두 칸씩 건너뛰는 DFS로 기본 미로를 팝니다. 출발점에서 출구까지 길이 하나뿐인 미로가 됩니다.
2. 출구가 출발점과 이어져 있는지 확인하고, 끊겨 있으면 길을 이어 줍니다.
3. 난이도에 따라 벽을 뚫어 샛길을 더합니다. 쉬움 20%, 보통 8%, 어려움 4%의 확률입니다.
4. 쉬움에서는 막다른 길도 걷어 냅니다.

| 난이도 | 미로 크기 |
|---|---|
| 쉬움 | 25 x 19 |
| 보통 | 35 x 25 |
| 어려움 | 45 x 35 |

### A*로 쫓아오는 적

사후르는 0.2초마다 [`astar`](src/main.js)로 플레이어까지의 최단 경로를 다시 계산하고 그 길을 따라옵니다.

벽을 뚫고 오지 않고 실제 통로를 따라오기 때문에, 샛길로 따돌리는 전략이 통합니다.

### 거리에 따라 커지는 긴장감

플레이어와 적의 거리가 15 이하로 좁혀지면 위험 모드가 켜집니다.

- 가까울수록 빨간 조명과 위험 음악이 함께 세집니다.
- 거리가 18보다 멀어지면 다시 꺼집니다. 켜는 기준과 끄는 기준을 다르게 둬서, 경계에서 깜빡이지 않게 했습니다.
- 음악은 Web Audio API로 재생하고 페이드 인과 페이드 아웃으로 이어 붙입니다.

<br>

## 기술 스택

| 영역 | 선택 | 왜 |
|---|---|---|
| 렌더링 | Three.js | 미로 벽, 그림자, 조명, glTF 캐릭터를 브라우저에서 바로 그립니다 |
| 빌드 | Vite | 설정 없이 ES 모듈로 바로 개발 서버를 띄웁니다 |
| 사운드 | Web Audio API | 거리에 따라 음량을 실시간으로 조절합니다 |

<br>

## 실행

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # dist/ 에 배포용 빌드
```

<br>

## 에셋 출처

두 캐릭터 모델은 [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/) 라이선스입니다.

| 모델 | 작가 | 출처 |
|---|---|---|
| Tung Tung Tung Sahur | [Eks.Art](https://sketchfab.com/Eks.Art) | [Sketchfab](https://sketchfab.com/3d-models/tung-tung-tung-sahur-91ddd9079bd84019ba4a12e01d93a0d6) |
| Ballerina Cappuccina | [yasinselcuk462](https://sketchfab.com/yasinselcuk462) | [Sketchfab](https://sketchfab.com/3d-models/ballerina-cappuccina-d8a64c3b756a4254881ba8a26f00254f) |

<details>
<summary><b>변경 기록</b></summary>

- README 정리 및 기능 목록 보완 (2025-12-02)
- 커밋 날짜 검증용 메모 추가 (2025-12-08)
- 개발 진행 상황 업데이트 (2025-12-20)
- 개발 진행 상황 업데이트 (2025-12-20)
- UI 개선 작업 진행 (2025-12-22)
- 버그 수정 및 최적화 (2025-12-23)
- 성능 개선 작업 (2025-12-24)
- 최종 테스트 및 검증 (2025-12-26)
- 코드 리팩토링 작업 (2025-12-28)
- 문서화 개선 작업 (2025-12-29)
- 최종 점검 완료 (2025-12-30)
- A* 경로 탐색, 렌더 픽셀 비율 소폭 최적화 (2026-05-20)
- 임시 개발 주석 정리 및 코드 가독성 개선 (2026-07-18)
- 스태미나 바 잔량에 따른 색상 피드백 추가 (2026-08-19)
- 스태미나 소모 하한 처리 및 회복 타이머 리셋 (2026-10-08)
- 게임 종료 시 스태미나 바 숨김 처리 (2026-10-10)
- 게임 재시작 입력 초기화 및 탈출 성공 중복 처리 방지 (2026-10-11)
- 미로 난이도 기본값 및 WASD 스크롤 방지 (2026-11-09)
- 창 포커스 해제 시 이동 입력 초기화 (2026-12-02)
- 플레이 중에만 포인터 락이 걸리도록 수정 (2026-12-05)

</details>

<br>

<div align="right"><a href="#readme-top">맨 위로</a></div>
