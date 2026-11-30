<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=HYPESQUAD%20SELECTOR&fontSize=40&fontColor=00F5D4&desc=%ED%95%9C%20%EB%B2%88%EC%97%90%20%ED%95%98%EC%9A%B0%EC%8A%A4%20%EB%B0%B0%EC%A7%80%20%EC%84%A0%ED%83%9D&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="HYPESQUAD SELECTOR" width="100%" />

# 🏅 Discord HypeSquad House Selector

**브라우저 콘솔에 붙여넣으면, 모달에서 하우스 하나만 누르면 배지가 선택됩니다.**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Discord_API_v9-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="Discord API" />
<img src="https://img.shields.io/badge/UI-모달_오버레이-00F5D4?style=for-the-badge&labelColor=000000" alt="Modal UI" />
<img src="https://img.shields.io/badge/용도-교육·연구-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ 핵심 기능

| 기능 | 설명 |
|---|---|
| 🎨 하우스 3종 선택 | Bravery(용기) · Brilliance(탁월함) · Balance(조화) |
| 🖥️ 디스코드 스타일 모달 | 실제 디스코드 UI 색·버튼을 흉내 낸 오버레이에서 고르기 |
| 🔍 다중 토큰 탐색 | localStorage → iframe → 웹팩 모듈 → 전역 변수 → IndexedDB 순으로 세션 토큰 탐색 |
| 🖱️ 클릭 폴백 | 자동 탐색이 실패하면 "채널을 한 번 클릭"하게 해서 XHR 헤더에서 토큰을 얻습니다 |
| 🌐 한국어 / English | 두 언어 UI |
| ✅ 결과 표시 | 성공(204) · 거부 · 네트워크 오류를 색으로 구분해 표시 |

---

## 🧠 작동 원리

현재 디스코드 클라이언트가 자기 계정으로 **HypeSquad 하우스 선택 API**를 한 번 호출하도록 안내하는 스크립트입니다. 별도 로그인도, 앱 설치도 없습니다.

```mermaid
flowchart TD
    A["스크립트 붙여넣기 및 실행"] --> B["기존 모달 정리 후 오버레이 생성"]
    B --> C["토큰 탐색 시작"]
    C --> D["1. 숨은 iframe 의 localStorage['token']"]
    D -->|"실패"| E["2. 웹팩 모듈에서 getToken / getRawToken"]
    E -->|"실패"| F["3. window 전역 변수 스캔"]
    F -->|"실패"| G["4. IndexedDB keyval-store 의 token"]
    G -->|"실패"| H["5. XHR setRequestHeader 가로채기<br/>사용자가 채널을 한 번 클릭"]
    H --> I{"토큰 확보?"}
    D --> I
    E --> I
    F --> I
    G --> I
    I -->|"아니오"| J["오류 표시 · F5 안내"]
    I -->|"예"| K["토큰 헤더가 채워진 상태로 모달 활성화"]
    K --> L["하우스 버튼 클릭"]
    L --> M["POST discord.com/api/v9/hypesquad/online<br/>house_id: 1 / 2 / 3"]
    M --> N{"응답"}
    N -->|"204 또는 ok"| O["성공 색상 · 2.2초 뒤 모달 닫기"]
    N -->|"4xx · 5xx"| P["서버 오류 코드 표시"]
    N -->|"네트워크 실패"| Q["연결 오류 표시"]
```

### 토큰을 찾는 순서

디스코드는 클라이언트 버전에 따라 토큰을 두는 위치가 다릅니다. 그래서 하나에 기대지 않고 **다섯 경로를 차례로 시도**합니다.

| 순서 | 경로 | 설명 |
|---|---|---|
| 1 | `iframe` + `localStorage['token']` | 같은 출처의 숨은 프레임을 만들어 저장소를 읽습니다 |
| 2 | 웹팩 모듈 | 디스코드 내부 모듈 중 `getToken()` / `getRawToken()`을 가진 것을 찾습니다 |
| 3 | 전역 변수 | `window`를 훑어 이름에 `token`이 들어가고 길이가 50을 넘는 문자열을 찾습니다 |
| 4 | IndexedDB | `keyval-store` → `keyval` 저장소의 `token` 키 |
| 5 | XHR 가로채기 | 사용자가 화면을 한 번 클릭하면 발생하는 요청의 `Authorization` 헤더에서 읽습니다 |

### 안전 장치

- **모달은 항상 사용자가 확인한 뒤에만** 요청을 보냅니다. 자동 제출이 없습니다.
- 토큰은 요청 헤더에만 쓰이고 어디에도 저장·전송되지 않습니다.
- 실패하면 상태 문구로 원인(토큰 없음 / 서버 응답 / 네트워크)을 구분해 보여줍니다.

---

## 🗂️ 구조

```text
discord-hypesquad-selector/
├── discord-hypesquad-selector.js   # 토큰 탐색 + 모달 UI + API 호출 (전체 로직)
└── README.md
```

---

## 🚀 사용법

1. 디스코드를 **브라우저**(discord.com/app)에서 엽니다.
2. 개발자 도구(F12) → **Console** 탭을 엽니다.
3. 처음이라면 콘솔에 `allow_pasting` 안내가 뜰 수 있습니다. 안내대로 `allow pasting`(한국어: `붙여넣기 허용`)을 입력한 뒤 다시 붙여넣습니다.
4. `discord-hypesquad-selector.js` 전체를 복사해 콘솔에 붙여넣고 Enter.
5. 모달이 뜨면 원하는 하우스를 클릭합니다.
6. "토큰 감지" 안내가 나오면 **채널이나 채팅창을 한 번 클릭**하세요. 토큰이 잡히면 모달이 활성화됩니다.

> 이미 하우스를 선택한 계정은 변경이 제한될 수 있습니다. 디스코드 정책상 재선택에 제한이 있는 경우 이 도구로도 바뀌지 않습니다.

---

## ⚠️ 주의

- 이 스크립트는 **교육 및 연구 목적**입니다. 디스코드 이용약관은 클라이언트 자동화·자기 토큰 사용에 제한을 둘 수 있으며, 계정 제재 위험은 사용자에게 있습니다.
- 브라우저 콘솔에서 실행되는 코드는 **그 페이지의 권한**을 그대로 가집니다. 출처를 모르는 스크립트를 붙여넣지 마세요.
- 토큰은 계정 접근 권한과 같습니다. 화면 공유·녹화 중에는 실행하지 마세요.
- 디스코드 클라이언트 구조가 바뀌면 토큰 탐색이 실패할 수 있습니다.

---

## 📄 라이선스 & 면책

- 저작권은 **비가드(Bigad)** 에게 있습니다. 무단 복제·재배포·2차 수정 배포를 금합니다.
- 이 도구의 사용으로 발생하는 계정 제재·데이터 손실 등에 대해 제작자는 책임지지 않습니다.

---

<div align="center">

### 🔗 만든 사람

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · 교육 및 연구 목적</sub>

</div>

<details>
<summary><b>🇺🇸 English</b></summary>

### Discord HypeSquad House Selector

A console script that opens a Discord-styled modal and sets your HypeSquad house (Bravery · Brilliance · Balance) with one click, using your own current session.

**How it works** — it locates the client's session token through five paths in order (hidden-iframe `localStorage`, webpack module `getToken`, global variables, IndexedDB `keyval-store`, and XHR header interception that asks you to click once). With the token found, clicking a house sends `POST https://discord.com/api/v9/hypesquad/online` with `house_id` 1/2/3 and reports 204, a server error, or a network failure by colour. The token is used only in that request header and is never stored.

**Use** — open Discord in the browser, F12 → Console, type `allow pasting` if blocked, paste the whole script, then click a house. If asked, click any channel once so the token can be captured.

> Educational and research purposes only. Automating the client may violate Discord's Terms of Service; reuse of your own token and any account action are your responsibility. Changing an already-assigned house may be restricted by Discord regardless of this tool.

</details>
