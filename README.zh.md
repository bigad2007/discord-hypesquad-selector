<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <b>中文</b></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=HYPESQUAD%20SELECTOR&fontSize=40&fontColor=00F5D4&desc=%E4%B8%80%E6%AC%A1%E7%82%B9%E5%87%BB%E9%80%89%E6%8B%A9%E9%98%B5%E8%90%A5%E5%BE%BD%E7%AB%A0&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="HYPESQUAD SELECTOR" width="100%" />

# 🏅 Discord HypeSquad House Selector

**粘贴到浏览器控制台，在弹窗里点一个阵营，徽章就设置好了。**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Discord_API_v9-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="Discord API" />
<img src="https://img.shields.io/badge/UI-Modal_overlay-00F5D4?style=for-the-badge&labelColor=000000" alt="Modal UI" />
<img src="https://img.shields.io/badge/Use-Educational-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ 功能

| 功能 | 说明 |
|---|---|
| 🎨 三个阵营 | Bravery（勇气）· Brilliance（卓越）· Balance（平衡） |
| 🖥️ Discord 风格弹窗 | 模仿真实客户端配色与按钮的遮罩层中选择 |
| 🔍 五条令牌路径 | 依次尝试 localStorage → iframe → webpack 模块 → 全局变量 → IndexedDB |
| 🖱️ 点击兜底 | 自动查找失败时，让你点一次频道，从 XHR 请求头中取令牌 |
| 🌐 韩语 / English | 双语界面 |
| ✅ 结果提示 | 成功（204）、被拒、网络错误用不同颜色区分 |

---

## 🧠 工作原理

这个脚本让当前的 Discord 客户端用你自己的账号调用一次 **HypeSquad 阵营选择 API**。不需要另外登录，也不用安装任何东西。

```mermaid
flowchart TD
    A["粘贴脚本并运行"] --> B["清理旧弹窗，创建遮罩层"]
    B --> C["开始查找令牌"]
    C --> D["1. 隐藏 iframe 的 localStorage['token']"]
    D -->|"失败"| E["2. webpack 模块 getToken / getRawToken"]
    E -->|"失败"| F["3. 扫描 window 全局变量"]
    F -->|"失败"| G["4. IndexedDB keyval-store 的 token"]
    G -->|"失败"| H["5. 拦截 XHR setRequestHeader<br/>用户点击一次频道"]
    H --> I{"拿到令牌?"}
    D --> I
    E --> I
    F --> I
    G --> I
    I -->|"否"| J["显示错误 · 提示按 F5"]
    I -->|"是"| K["带令牌请求头启用弹窗"]
    K --> L["点击阵营按钮"]
    L --> M["POST /api/v9/hypesquad/online<br/>house_id 1 / 2 / 3"]
    M --> N{"响应"}
    N -->|"204 或 ok"| O["成功颜色 · 2.2 秒后关闭弹窗"]
    N -->|"4xx · 5xx"| P["显示服务器错误码"]
    N -->|"网络失败"| Q["显示连接错误"]
```

### 查找令牌的顺序

Discord 在不同客户端版本里把会话令牌放在不同位置，所以脚本不依赖单一路径，而是**依次尝试五条路径**。

| 顺序 | 路径 | 说明 |
|---|---|---|
| 1 | `iframe` + `localStorage['token']` | 创建同源隐藏框架并读取其存储 |
| 2 | webpack 模块 | 在内部模块中寻找带 `getToken()` / `getRawToken()` 的模块 |
| 3 | 全局变量 | 遍历 `window`，找名字含 `token` 且长度超过 50 的字符串 |
| 4 | IndexedDB | `keyval-store` → `keyval` 存储中的 `token` 键 |
| 5 | 拦截 XHR | 从你点一下页面所产生请求的 `Authorization` 头里读取 |

### 安全措施

- **弹窗只在你确认之后**才发送请求，没有自动提交。
- 令牌只用于请求头，不会被保存或发送到别处。
- 失败时状态文案会区分原因（没有令牌 / 服务器响应 / 网络）。

---

## 🗂️ 结构

```text
discord-hypesquad-selector/
├── discord-hypesquad-selector.js   # 令牌查找 + 弹窗 UI + API 调用（全部逻辑）
└── README.md
```

---

## 🚀 使用方法

1. 在**浏览器**中打开 Discord（discord.com/app）。
2. 打开开发者工具（F12）→ **Console** 标签。
3. 首次粘贴时控制台可能提示 `allow_pasting`，按提示输入 `allow pasting`（中文：`允许粘贴`）后重新粘贴。
4. 复制整个 `discord-hypesquad-selector.js`，粘贴到控制台并回车。
5. 弹窗出现后，点击想要的阵营。
6. 如果提示“检测令牌”，**点一次频道或聊天框**。拿到令牌后弹窗即可使用。

> 已经选过阵营的账号可能无法更改。若 Discord 政策限制了重新选择，这个工具也无法改变。

---

## ⚠️ 注意

- 本脚本用于**教学与研究目的**。Discord 服务条款可能限制客户端自动化与使用自己的令牌，账号受限的风险由使用者承担。
- 在浏览器控制台运行的代码拥有**该页面的权限**。不要粘贴来源不明的脚本。
- 令牌等同于账号访问权限。屏幕共享或录制时不要运行。
- Discord 客户端结构变化时，令牌查找可能失败。

---

## 📄 许可与免责

- 版权归 **비가드 (Bigad)** 所有。禁止擅自复制、再分发以及分发修改后的版本。
- 因使用本工具造成的账号处罚或数据丢失，作者不承担责任。

---

<div align="center">

### 🔗 作者

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · 教学与研究目的</sub>

</div>
