# Munchlax To Snorlax_Stay On

> 학습(모델 훈련)을 돌리는 동안 **"컴퓨터 건드리지 말아주세요"** 를 띄워 두는 전체화면 안내 페이지와, 그 페이지에서 쓰는 반복 재생 영상을 보관하는 저장소입니다.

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

## 🎬 영상은 어떻게 불러오나요? (로컬 → 온라인 자동 전환)

`<video>` 안에 `<source>` 를 2개 넣어 두었습니다. 브라우저는 위에서부터 시도하고, 실패하면 다음 걸로 넘어갑니다.

```html
<video class="mon" autoplay loop muted playsinline>
  <source src="ETC/잠만보_black.mp4" type="video/mp4">   <!-- 1순위: 내 PC의 ETC 폴더 -->
  <source src="https://cdn.jsdelivr.net/gh/Omitss/Munchlax-To-Snorlax_Stay-On-@main/videos/snorlax_black.mp4" type="video/mp4"> <!-- 2순위: 온라인 -->
</video>
```

비유하자면 **"서랍(ETC)부터 열어 보고, 없으면 배달(jsDelivr) 시키기"** 입니다.
그래서 `ETC` 폴더가 있으면 인터넷 없이도 재생되고, 없으면 이 저장소의 영상을 자동으로 받아 재생합니다.

## 🚀 사용법

### 방법 A. 파일 하나만 들고 다니기 (가장 간단)
1. 원하는 버전을 다운로드합니다. (원하는 이름으로 바꿔도 됩니다)
   - 마우스 숨김: [index.html](https://raw.githubusercontent.com/Omitss/Munchlax-To-Snorlax_Stay-On-/main/index.html)
   - 마우스 보임: [index_mouse.html](https://raw.githubusercontent.com/Omitss/Munchlax-To-Snorlax_Stay-On-/main/index_mouse.html)
   - 링크를 연 뒤 `Ctrl + S` 로 저장하세요.
2. 더블클릭해서 브라우저(Chrome / Edge 권장)로 엽니다.
3. 화면을 **한 번 클릭** → 전체화면 + 꺼짐 방지 켜짐.
4. 우측 하단이 `꺼짐 방지: 켜짐` 인지 확인하고 자리를 비웁니다.

> 이 경우 영상은 인터넷에서 불러오므로 **인터넷 연결이 필요**합니다.

### 방법 B. 오프라인 PC에서 쓰기
1. `index.html` 과 같은 위치에 `ETC` 폴더를 만듭니다.
2. `videos/` 의 영상을 받아 아래 이름으로 넣습니다.
   - `ETC/먹고자_black.mp4`
   - `ETC/잠만보_black.mp4`
3. `index.html` 을 엽니다. → 인터넷 없이 로컬 영상으로 재생됩니다.

### 방법 C. 내 HTML에 영상만 가져다 쓰기
아래 주소를 `<video>` / `<source>` 의 `src` 에 그대로 넣으면 됩니다.

| 영상 | 주소 |
|---|---|
| 먹고자 | `https://cdn.jsdelivr.net/gh/Omitss/Munchlax-To-Snorlax_Stay-On-@main/videos/munchlax_black.mp4` |
| 잠만보 | `https://cdn.jsdelivr.net/gh/Omitss/Munchlax-To-Snorlax_Stay-On-@main/videos/snorlax_black.mp4` |

## 🔧 참고 / 문제 해결

- **영상이 안 나와요** → 인터넷 연결 확인, 또는 방법 B로 `ETC` 폴더 사용.
- **영상을 교체했는데 예전 영상이 나와요** → jsDelivr 캐시 때문입니다. 주소의 `@main` 을 커밋 해시(예: `@3fe1d83`)로 바꾸거나 `https://purge.jsdelivr.net/gh/Omitss/Munchlax-To-Snorlax_Stay-On-@main/videos/snorlax_black.mp4` 를 한 번 열어 캐시를 비우세요.
- **꺼짐 방지: 실패** → 화면을 한 번 클릭하세요. (브라우저가 사용자 동작 후에만 허용하는 경우가 있습니다) 그래도 안 되면 Windows 전원 설정에서 화면 끄기 시간을 늘려 주세요.
- jsDelivr는 파일당 약 **20MB** 제한이 있으니, 영상은 짧게·작게 압축해서 올리는 걸 권장합니다.
  ```bash
  ffmpeg -i 원본.mp4 -vf "scale=480:-2" -an -c:v libx264 -crf 30 -movflags +faststart snorlax_black.mp4
  ```

## 📜 License

코드(`index.html`)는 자유롭게 참고하셔도 됩니다. 단, **영상 및 캐릭터는 원 저작권자의 소유**이며 재배포·상업적 이용을 허용하지 않습니다.
