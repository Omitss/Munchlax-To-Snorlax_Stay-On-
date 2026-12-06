# Munchlax To Snorlax_Stay On

> 학습(모델 훈련)을 돌리는 동안 **"컴퓨터 건드리지 말아주세요"** 를 띄워 두는 전체화면 안내 페이지와, 그 페이지에서 쓰는 반복 재생 영상을 보관하는 저장소입니다.
> 페이지를 켜두면 꺼짐방지 기능이 있습니다.


## 🚀 사용법/다운로드

### 방법
1. 원하는 버전을 클릭하면 바로 다운로드됩니다. (파일명을 원하는 이름으로 바꿔도 됩니다)
   - **v3 (경과 시간 타이머 + 일시정지/재생)**
     - 실행 시 마우스 숨김: [index_v3.html](https://github.com/Omitss/Munchlax-To-Snorlax_Stay-On-/releases/latest/download/index_v3.html)
     - 실행 시 마우스 보임: [index_v3_mouse.html](https://github.com/Omitss/Munchlax-To-Snorlax_Stay-On-/releases/latest/download/index_v3_mouse.html)
   - **v2 (기본)**
     - 실행 시 마우스 숨김: [index.html](https://github.com/Omitss/Munchlax-To-Snorlax_Stay-On-/releases/latest/download/index.html)
     - 실행 시 마우스 보임: [index_mouse.html](https://github.com/Omitss/Munchlax-To-Snorlax_Stay-On-/releases/latest/download/index_mouse.html)
2. 더블클릭해서 브라우저(Chrome / Edge 권장)로 엽니다.
3. 화면을 **한 번 클릭** → 전체화면 + 꺼짐 방지 켜짐.
4. 우측 하단이 `꺼짐 방지: 켜짐` 인지 확인하고 자리를 비웁니다.
5. (v3) 첫 클릭부터 제목 아래 `학습 경과 00:00:00` 이 흐릅니다. ⏸/▶ 버튼 또는 `Space` 키로 일시정지/재생할 수 있습니다.

## 🎥 실행 예시

### 실행 예시 v2

<p align="center"><img src="docs/demo_v2.gif" alt="실행 예시 v2" width="640"></p>

### 실행 예시 v3

<p align="center"><img src="docs/demo_v3.gif" alt="실행 예시 v3" width="640"></p>

---

## ⚠️ 고지 (Notice)

- 이 저장소는 **상업적 목적이 아닌, 개인 학습·실습용**으로 만들어졌습니다. 어떠한 수익도 얻지 않으며 판매·배포 목적이 없습니다.
- 영상에 등장하는 캐릭터(먹고자 / 잠만보 — Munchlax / Snorlax)의 모든 권리는 원 저작권자 **© Nintendo / Creatures Inc. / GAME FREAK inc. / The Pokémon Company** 에 있습니다. 이 저장소는 위 권리자와 아무런 관련이 없으며 공식 콘텐츠가 아닙니다.
- **저작권 등 문제가 될 경우, 연락을 받는 즉시 해당 파일 또는 저장소 전체를 삭제하겠습니다.** (GitHub Issue 또는 [@Omitss](https://github.com/Omitss) 로 연락 주세요.)

> This repository is a **non-commercial, personal project**. All character rights belong to their respective owners (© Nintendo / Creatures Inc. / GAME FREAK inc. / The Pokémon Company). This project is not affiliated with or endorsed by them. **If any issue is raised, the content will be removed immediately.**

---

## 📁 구성

```
.
├── index.html            # 안내 화면 - 마우스 커서 숨김 버전 (기본)
├── index_mouse.html      # 안내 화면 - 마우스 커서 보이는 버전
├── index_v3.html         # v3 - 경과 시간 타이머 + 일시정지/재생, 마우스 숨김 (움직이면 3초간 보임)
├── index_v3_mouse.html   # v3 - 경과 시간 타이머 + 일시정지/재생, 마우스 보임
├── .github/workflows/release-html.yml  # HTML이 바뀌면 다운로드용 릴리스 자동 갱신
├── docs/demo_v2.gif      # README 예시 영상 - v2
├── docs/demo_v3.gif      # README 예시 영상 - v3 (타이머)
├── original.html         # 최초 원본 (텍스트만 있는 버전, 영상·꺼짐 방지 없음) — 기록용
└── videos/
    ├── munchlax_black.mp4   # 먹고자 (왼쪽, 작은 영상)
    └── snorlax_black.mp4    # 잠만보 (오른쪽, 큰 영상)
```

## ✨ 기능

- 먹고자 → (데이터 냠냠 화살표) → 잠만보 로 "학습해서 진화 중" 연출
- **화면 꺼짐 방지** (Wake Lock API) — 우측 하단에 상태 표시
- 화면을 한 번 클릭하면 **전체화면** 전환, **더블클릭하면 전체화면 종료** (ESC 키도 가능)
- 마우스 커서 숨김(`index.html`) / 보임(`index_mouse.html`) 두 가지 버전, 텍스트 선택 방지

### v3 추가 기능 (`index_v3.html`, `index_v3_mouse.html`)

- 제목 아래 **`학습 경과 hh:mm:ss`** 표시 — 화면을 처음 클릭한 순간부터 계산
  - 클릭 전에는 `00:00:00` 이 흐리게 표시
  - 더블클릭으로 전체화면을 껐다 다시 켜도 시간은 이어짐 (새로고침 `F5` 하면 처음부터)
- **⏸ / ▶ 버튼** 또는 **`Space` 키**로 일시정지/재생
  - 일시정지하면 숫자가 천천히 깜빡이고, 영상·애니메이션은 계속 재생
  - 버튼은 전체화면 동작과 분리되어 있어, 빠르게 두 번 눌러도 전체화면이 꺼지지 않음
- 마우스 숨김 버전도 **마우스를 움직이면 커서가 3초간 보여서** 버튼을 누를 수 있음

## 🎬 영상은 어떻게 불러오나요? (GitHub에서만)

영상은 PC에 따로 둘 필요 없이, 이 저장소의 `videos/` 폴더에 있는 파일을 **jsDelivr CDN** 으로 바로 불러옵니다.

```html
<video class="mon" autoplay loop muted playsinline
       src="https://cdn.jsdelivr.net/gh/Omitss/Munchlax-To-Snorlax_Stay-On-@main/videos/snorlax_black.mp4"></video>
```

## 🔧 참고 / 문제 해결

- **영상이 안 나와요** → 인터넷 연결을 확인하고 `Ctrl + F5` 로 새로고침하세요. 학교·회사 네트워크에서 `cdn.jsdelivr.net` 이 막혀 있는지도 확인해 주세요.
- **꺼짐 방지: 실패** → 화면을 한 번 클릭하세요. (브라우저가 사용자 동작 후에만 허용하는 경우가 있습니다) 그래도 안 되면 Windows 전원 설정에서 화면 끄기 시간을 늘려 주세요.

## 📜 License

코드(`index.html`)는 자유롭게 참고하셔도 됩니다. 단, **영상 및 캐릭터는 원 저작권자의 소유**이며 재배포·상업적 이용을 허용하지 않습니다.
