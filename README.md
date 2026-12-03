<div align="center">

<p><b>English</b> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=HYPESQUAD%20SELECTOR&fontSize=40&fontColor=00F5D4&desc=Pick%20a%20HypeSquad%20house%20in%20one%20click&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="HYPESQUAD SELECTOR" width="100%" />

# 🏅 Discord HypeSquad House Selector

**Paste it into the browser console, click one house in the modal, and the badge is set.**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Discord_API_v9-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="Discord API" />
<img src="https://img.shields.io/badge/UI-Modal_overlay-00F5D4?style=for-the-badge&labelColor=000000" alt="Modal UI" />
<img src="https://img.shields.io/badge/Use-Educational-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ What it does

| Feature | Detail |
|---|---|
| 🎨 Three houses | Bravery · Brilliance · Balance |
| 🖥️ Discord-styled modal | An overlay that borrows the real client's colours and buttons |
| 🔍 Five token paths | localStorage → iframe → webpack modules → global variables → IndexedDB, tried in that order |
| 🖱️ Click fallback | If discovery fails, one click on a channel yields the token from the XHR header |
| 🌐 Korean / English | Interface in two languages |
| ✅ Result display | Success (204), rejection and network failure shown in different colours |

---

## 🧠 How it works

The script asks the current Discord client to make one **HypeSquad house selection API call** on your own account. There is no separate login and nothing to install.

```mermaid
flowchart TD
    A["Paste the script and run it"] --> B["Clear any previous modal, build the overlay"]
    B --> C["Start token discovery"]
    C --> D["1. hidden iframe localStorage['token']"]
    D -->|"failed"| E["2. webpack modules: getToken / getRawToken"]
    E -->|"failed"| F["3. scan window globals"]
    F -->|"failed"| G["4. IndexedDB keyval-store token"]
    G -->|"failed"| H["5. intercept XHR setRequestHeader<br/>user clicks a channel once"]
    H --> I{"Token found?"}
    D --> I
    E --> I
    F --> I
    G --> I
    I -->|"no"| J["Show the error · suggest F5"]
    I -->|"yes"| K["Enable the modal with the token header"]
    K --> L["Click a house button"]
    L --> M["POST /api/v9/hypesquad/online<br/>house_id 1 / 2 / 3"]
    M --> N{"Response"}
    N -->|"204 or ok"| O["Success colour · close after 2.2 s"]
    N -->|"4xx · 5xx"| P["Show the server error code"]
    N -->|"network failure"| Q["Show a connection error"]
```

### The order it looks for a token

Discord has kept the session token in different places across client versions, so the script tries **five paths in turn** instead of relying on one.

| Order | Path | Detail |
|---|---|---|
| 1 | `iframe` + `localStorage['token']` | Builds a hidden same-origin frame and reads its storage |
| 2 | Webpack modules | Finds the internal module exposing `getToken()` / `getRawToken()` |
| 3 | Global variables | Scans `window` for a string whose name contains `token` and is longer than 50 characters |
| 4 | IndexedDB | The `token` key in `keyval-store` → `keyval` |
| 5 | XHR interception | Reads the `Authorization` header of the request your first click produces |

### Guard rails

- **The modal only sends after you confirm.** Nothing is submitted automatically.
- The token is used only in the request header; it is never stored or sent anywhere else.
- On failure the status line separates the cause: no token, server response or network.

---

## 🗂️ Structure

```text
discord-hypesquad-selector/
├── discord-hypesquad-selector.js   # token discovery + modal UI + API call (all of it)
└── README.md
```

---

## 🚀 Usage

1. Open Discord **in a browser** (discord.com/app).
2. Open DevTools (F12) → **Console**.
3. On a first visit the console may ask about pasting. Type `allow pasting` and paste again.
4. Copy the whole of `discord-hypesquad-selector.js`, paste it into the console and press Enter.
5. Click the house you want in the modal.
6. If it asks for a token, **click a channel or the message box once**. The modal enables as soon as the token is captured.

> An account that already has a house may be restricted from changing it. If Discord's policy limits re-selection, this tool will not change it either.

---

## ⚠️ Cautions

- This script is for **educational and research purposes**. Discord's Terms of Service may restrict client automation and the use of your own token, and any account action is your responsibility.
- Code run in a browser console has **that page's permissions**. Do not paste scripts from sources you do not trust.
- A token is account access. Do not run this while screen sharing or recording.
- If the client's internal structure changes, token discovery may fail.

---

## 📄 Licence & disclaimer

- Copyright belongs to **비가드 (Bigad)**. Copying, redistribution and redistribution of modified versions are not permitted.
- The author is not responsible for account action or data loss resulting from use of this tool.

---

<div align="center">

### 🔗 Built by

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · educational and research use</sub>

</div>
