# Aether Orbits — Web Clone

**GIF 한 장만 보고 만든 웹 클론 / A web clone built from nothing but a GIF**

[🔴 Live demo](https://civilian7.github.io/aether-orbits-web/) · [원본 프로젝트 / Original project](https://github.com/omonien/AetherOrbits)

![Clone running in the browser](docs/clone-desktop.png)

---

## 한국어

### 이게 뭔가요

Delphi FMX + Skia로 만든 게임 루프 데모 [AetherOrbits](https://github.com/omonien/AetherOrbits)의
**동작 클론**입니다. 순수 HTML + JavaScript + Canvas 2D로 작성했고, 파일은 `index.html` 하나뿐입니다.
빌드 도구도, 의존성도, 프레임워크도 없습니다.

### 왜 만들었나요

원본 프로젝트는 "하나의 소스로 Windows · macOS · 모바일에서 모두 돌아간다"는 점을
FMX 프레임워크의 강점으로 내세웁니다. 이 저장소는 그 주장이 **2026년에는 더 이상 프레임워크의
우수성을 입증하는 근거가 되지 못한다**는 것을 보여주기 위한 실험입니다.

작업 조건은 다음과 같았습니다.

- 입력물은 **원본 데모를 녹화한 GIF 파일 한 개뿐**이었습니다 ([docs/original-fmx-demo.gif](docs/original-fmx-demo.gif)).
- **원본 소스 코드는 보지 않았습니다.** 저장소를 열어보지도, 클론하지도 않았습니다.
- Claude(Claude Code)가 GIF에서 프레임을 추출해 화면 구성·물리 거동·HUD 항목을 역으로 분석하고,
  구현하고, 브라우저에서 검증하고, 이 저장소를 만들어 게시하기까지 **10분 내에** 끝냈습니다.

즉 한때 "크로스 플랫폼"이 프레임워크를 선택할 결정적 이유였다면, 지금은 웹 표준 위에서
누구나(심지어 원본 코드 없이도) 수십 분 안에 같은 결과에 도달합니다. 데모 하나가 특정 프레임워크의
기술적 우위를 증명하던 시대는 지났다는 것이 이 저장소의 요지입니다.

### 재현한 기능

| 항목 | 구현 방식 |
|---|---|
| 궤도를 도는 5개의 발광 orb | 기울어진 타원 궤도를 각자 다른 각속도로 공전 |
| 다층 헤일로 + 코어 하이라이트 | 링 3겹과 소프트 글로우를 텍스처로 프리렌더 후 가산 합성 |
| 중앙 성운 글로우 | 방사형 그라디언트 스프라이트를 완만하게 맥동 |
| 파티클 트레일 | orb마다 초당 7개 방출, 수명 1.6~3.4초, 화면당 80~110개 유지 |
| Preferred FPS (30 / 60 / 120) | 누적 타이머 기반 프레임 페이싱으로 rAF 프레임을 선택적으로 스킵 |
| HUD 계측 | FPS, 프레임 시간, CPU 추정치, 파티클 수, 시뮬레이션 경과, 플랫폼, 백엔드 |
| 원 소스 멀티 플랫폼 | 데스크톱 · 모바일 · 태블릿 반응형 (같은 파일 하나) |

### 성능

넓은 반투명 영역을 매 프레임 채우는 것이 병목이라, 성운 · 헤일로 · 파티클은
**축소 해상도 레이어에 그린 뒤 확대 합성**(블룸 패스)합니다. 코어와 HUD만 원본 해상도로 그립니다.
여기에 측정된 FPS에 따라 글로우 레이어 배율을 0.30x~0.60x 사이에서 자동 조절합니다.

측정 결과(헤드리스 Chrome, 1120×490 캔버스): **37fps → 59fps**. 120 모드에서는 해당 환경의
rAF 상한인 75fps까지 도달합니다.

### 실행 방법

`index.html`을 브라우저에서 열면 끝입니다. 설치 과정은 없습니다.

### HUD의 CPU 값에 대하여

웹에서는 실제 OS CPU 사용률을 읽을 수 없습니다. HUD의 `CPU≈` 값은 **프레임 예산 대비
실제 렌더링에 쓰인 시간의 비율**로 계산한 추정치이며, 그래서 원본과 달리 `≈` 기호를 붙였습니다.
`navigator.hardwareConcurrency`로 코어 수를 얻어 전체 대비 비율도 함께 표시합니다.

### 크레딧

원본 [AetherOrbits](https://github.com/omonien/AetherOrbits)는 [Olaf Monien](https://github.com/omonien)의
작품입니다. `docs/original-fmx-demo.gif`는 비교 목적으로 포함한 원본 데모 녹화본이며 저작권은 원저자에게 있습니다.
이 저장소는 원본 코드를 일절 포함하거나 참조하지 않았습니다.

---

## English

### What is this

A **behavioral clone** of [AetherOrbits](https://github.com/omonien/AetherOrbits), a game-loop demo
built with Delphi FMX + Skia. This version is plain HTML + JavaScript + Canvas 2D in a single
`index.html`. No build step, no dependencies, no framework.

### Why it exists

The original project showcases "one source, running on Windows, macOS and mobile" as evidence of
the FMX framework's strength. This repository is an experiment showing that in 2026, **that claim no
longer demonstrates anything special about a framework.**

The constraints were:

- The only input was **a single GIF recording of the original demo**
  ([docs/original-fmx-demo.gif](docs/original-fmx-demo.gif)).
- **The original source code was never read.** The repository was never opened or cloned.
- Claude (Claude Code) extracted frames from the GIF, reverse-engineered the layout, motion and HUD,
  implemented it, verified it in a real browser, and created and published this repository —
  **in under 10 minutes.**

Cross-platform reach used to be the decisive argument for picking a framework. Today the same result
is reachable on web standards in minutes, without even seeing the original code. A single demo no
longer proves a framework's technical superiority — that is the whole point of this repo.

### What was reproduced

| Feature | Implementation |
|---|---|
| Five glowing orbs on orbits | Tilted elliptical orbits, each with its own angular velocity |
| Layered halos + core highlight | Three rings plus a soft glow pre-baked into textures, composited additively |
| Central nebula glow | Radial-gradient sprite with a slow pulse |
| Particle trails | 7 particles/second per orb, 1.6–3.4 s lifetime, 80–110 alive on screen |
| Preferred FPS (30 / 60 / 120) | Accumulator-based frame pacing that selectively skips rAF frames |
| HUD telemetry | FPS, frame time, estimated CPU, particle count, sim time, platform, backend |
| One source, many platforms | Responsive on desktop, mobile and tablet — the same single file |

### Performance

Filling large translucent areas every frame was the bottleneck, so the nebula, halos and particles
are rendered into a **reduced-resolution layer and upscaled** (a bloom pass); only the cores and HUD
are drawn at full resolution. The glow layer scale then adapts between 0.30x and 0.60x based on
measured FPS.

Measured (headless Chrome, 1120×490 canvas): **37fps → 59fps**. In 120 mode it reaches 75fps, the
rAF ceiling of that environment.

### Running it

Open `index.html` in a browser. That is the entire setup.

### About the CPU readout

Browsers cannot read real OS CPU usage. The HUD's `CPU≈` value is an estimate derived from
**render time versus frame budget**, which is why it carries a `≈` sign unlike the original.
Core count comes from `navigator.hardwareConcurrency`.

### Credits

The original [AetherOrbits](https://github.com/omonien/AetherOrbits) is the work of
[Olaf Monien](https://github.com/omonien). `docs/original-fmx-demo.gif` is a recording of that demo,
included for comparison; its copyright belongs to the original author. No original code is included
or was consulted here.

---

<p align="center">
  <img src="docs/clone-mobile.png" width="320" alt="Same file running on a phone-sized viewport">
</p>

## License

MIT — see [LICENSE](LICENSE).
