# 🎮 3D GRAVITY EXTREME (3D 중력 반전 파쿠르)

<img width="1257" height="812" alt="스크린샷 2026-12-23 145344" src="https://github.com/user-attachments/assets/340b943b-0a0e-4995-8d6c-0ec36382e366" />

Three.js와 HTML5 단일 파일로 구현된 **3D 입체 중력 반전 파쿠르 액션 게임**입니다.\
바닥뿐만 아니라 **공중에서도 언제든 무제한으로 중력을 전환**하여 극한의 가시 함정과 미로를 돌파하고, 총 10개의 3D 코스를 정복해 보세요!

---

## ✨ 주요 특징 (Features)

* **⚡ 공중 무제한 중력 전환 (Mid-Air Gravity Flip)**: 바닥에 착지하지 않아도 공중에서 언제든 중력 방향을 반전시켜 공중 부양하듯 정밀하게 장애물을 회피할 수 있습니다.
* **🧊 완전한 3D 입체 환경 (Three.js)**: 네온 발판, 2열 입체 원뿔 가시, 회전하는 3D 포탈, 파티클 이펙트가 어우러진 3D 그래픽을 제공하며, 마우스 드래그로 카메라 시점을 자유롭게 회전할 수 있습니다.
* **🗺️ 총 10단계 코스 & 스페셜 롱 마라톤 스테이지**:
  * **Stage 1 \~ 9**: 입문부터 꼼수 배플 터널, S자 중력 역전 회랑까지 단계별로 높아지는 다양한 기믹
  * **Stage 10 (SPECIAL 4,200px 코스)**: 카메라 스크롤이 적용된 초대형 마라톤 스테이지로, 4개의 테마 구역과 **3개의 중간 체크포인트 크리스탈**이 배치되어 있습니다.
* **👾 글리치 모드 AI (Auto-Clear Glitch Mode)**: `G` 키 또는 상단 버튼으로 활성화하면 내장된 **BFS 격자 길찾기 AI**가 실시간으로 최적 우회 경로(보라색 네온 궤적)를 연산해 모든 스테이지를 자동으로 돌파합니다.
* **🔊 Web Audio API 내장 사운드**: 별도의 외부 오디오 파일 없이 코드만으로 중력 전환, 체크포인트, 클리어, 충돌 효과음을 실시간 합성합니다.
* **📱 PC & 모바일 멀티 플랫폼 지원**: 키보드 조작과 하단 터치 컨트롤러 UI를 모두 지원합니다.

---

## 🕹️ 조작 방법 (Controls)

| 동작 | PC (키보드 / 마우스) | 모바일 / 터치 |
| :--- | :--- | :--- |
| **좌우 이동** | `←` `→` 방향키 또는 `A` / `D` | 하단 `◀` `▶` 버튼 터치 |
| **중력 전환 (지상/공중)** | `Space` / `W` / `↑` | 하단 `⚡ 공중 중력 전환` 버튼 |
| **3D 시점 회전** | 화면 마우스 드래그 | \- |
| **글리치 모드 ON/OFF** | `G` 키 또는 상단 `👾 글리치 모드` 버튼 | 상단 `👾 글리치 모드` 버튼 터치 |
| **현재 스테이지 재시작** | `R` 키 | 상단 스테이지 드롭다운 재선택 |

---

## 🚀 실행 방법 (Getting Started)

별도의 빌드 과정이나 서버 설치 없이 단일 HTML 파일만으로 즉시 실행됩니다.

1. 저장소를 클론하거나 `gravity_parkour.html` 파일을 다운로드합니다.

   ```bash
   git clone https://github.com/your-username/3d-gravity-parkour.git
   ```
2. `gravity_parkour.html` 파일을 크롬(Chrome), 엣지(Edge), 사파리 등 최신 웹 브라우저에서 엽니다.

---

## 🛠️ 기술 스택 (Tech Stack)

* **Core**: HTML5, Vanilla JavaScript (ES6+)
* **3D Rendering**: [Three.js (r128)](https://threejs.org/)
* **Styling**: [Tailwind CSS (CDN)](https://tailwindcss.com/)
* **Audio**: Web Audio API (Procedural Sound Synthesizer)

---

## 📂 프로젝트 구조

```text
├── gravity_parkour.html   # 게임 엔진, 3D 렌더링, 물리, AI, 사운드가 포함된 단일 실행 파일
└── README.md              # 프로젝트 설명 문서
```
