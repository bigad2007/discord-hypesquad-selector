<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <b>日本語</b> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=HYPESQUAD%20SELECTOR&fontSize=40&fontColor=00F5D4&desc=%E3%83%AF%E3%83%B3%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%81%A7%E3%83%8F%E3%82%A6%E3%82%B9%E3%83%90%E3%83%83%E3%82%B8%E3%82%92%E9%81%B8%E6%8A%9E&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="HYPESQUAD SELECTOR" width="100%" />

# 🏅 Discord HypeSquad House Selector

**ブラウザのコンソールに貼り付け、モーダルでハウスを1つ押すだけでバッジが設定されます。**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Discord_API_v9-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="Discord API" />
<img src="https://img.shields.io/badge/UI-Modal_overlay-00F5D4?style=for-the-badge&labelColor=000000" alt="Modal UI" />
<img src="https://img.shields.io/badge/Use-Educational-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ できること

| 機能 | 内容 |
|---|---|
| 🎨 ハウス3種 | Bravery (勇気) · Brilliance (卓越) · Balance (調和) |
| 🖥️ Discord 風モーダル | 実際のクライアントの配色とボタンを模したオーバーレイで選ぶ |
| 🔍 5つのトークン経路 | localStorage → iframe → webpack モジュール → グローバル変数 → IndexedDB の順に探索 |
| 🖱️ クリックのフォールバック | 自動探索に失敗したら、チャンネルを1回クリックさせて XHR ヘッダーからトークンを取得 |
| 🌐 韓国語 / English | 2言語の UI |
| ✅ 結果表示 | 成功 (204) · 拒否 · ネットワークエラーを色で区別して表示 |

---

## 🧠 しくみ

現在の Discord クライアントに、自分自身のアカウントで **HypeSquad ハウス選択 API** を1回呼ばせるスクリプトです。別のログインもアプリのインストールもありません。

```mermaid
flowchart TD
    A["スクリプトを貼り付けて実行"] --> B["既存のモーダルを片付けてオーバーレイを生成"]
    B --> C["トークン探索を開始"]
    C --> D["1. 隠し iframe の localStorage['token']"]
    D -->|"失敗"| E["2. webpack モジュールの getToken / getRawToken"]
    E -->|"失敗"| F["3. window のグローバル変数を走査"]
    F -->|"失敗"| G["4. IndexedDB keyval-store の token"]
    G -->|"失敗"| H["5. XHR setRequestHeader を横取り<br/>ユーザーがチャンネルを1回クリック"]
    H --> I{"トークンを取得?"}
    D --> I
    E --> I
    F --> I
    G --> I
    I -->|"いいえ"| J["エラー表示 · F5 を案内"]
    I -->|"はい"| K["トークンヘッダー入りでモーダルを有効化"]
    K --> L["ハウスボタンをクリック"]
    L --> M["POST /api/v9/hypesquad/online<br/>house_id 1 / 2 / 3"]
    M --> N{"応答"}
    N -->|"204 または ok"| O["成功色 · 2.2秒後にモーダルを閉じる"]
    N -->|"4xx · 5xx"| P["サーバーのエラーコードを表示"]
    N -->|"ネットワーク失敗"| Q["接続エラーを表示"]
```

### トークンを探す順番

Discord はクライアントのバージョンによってトークンの置き場所が変わります。そのため1つに頼らず、**5つの経路を順に試します**。

| 順番 | 経路 | 説明 |
|---|---|---|
| 1 | `iframe` + `localStorage['token']` | 同一オリジンの隠しフレームを作ってストレージを読む |
| 2 | webpack モジュール | 内部モジュールから `getToken()` / `getRawToken()` を持つものを探す |
| 3 | グローバル変数 | `window` を走査し、名前に `token` を含み50文字を超える文字列を探す |
| 4 | IndexedDB | `keyval-store` → `keyval` ストアの `token` キー |
| 5 | XHR の横取り | 画面を1回クリックしたときのリクエストの `Authorization` ヘッダーから読む |

### 安全装置

- **モーダルは必ずユーザーが確認してから**リクエストを送ります。自動送信はありません。
- トークンはリクエストヘッダーにだけ使われ、どこにも保存・送信されません。
- 失敗すると、原因 (トークンなし / サーバー応答 / ネットワーク) を状態文言で区別して表示します。

---

## 🗂️ 構成

```text
discord-hypesquad-selector/
├── discord-hypesquad-selector.js   # トークン探索 + モーダル UI + API 呼び出し (全ロジック)
└── README.md
```

---

## 🚀 使い方

1. Discord を**ブラウザ**で開きます (discord.com/app)。
2. 開発者ツール (F12) → **Console** タブを開きます。
3. 初回はコンソールに `allow_pasting` の案内が出ることがあります。案内どおり `allow pasting`(日本語: `貼り付けを許可`) を入力してから貼り付け直します。
4. `discord-hypesquad-selector.js` 全体をコピーしてコンソールに貼り付け、Enter。
5. モーダルが出たら、好きなハウスをクリックします。
6. 「トークン検出」の案内が出たら、**チャンネルかチャット欄を1回クリック**してください。トークンが取れるとモーダルが有効になります。

> すでにハウスを選択済みのアカウントは変更が制限される場合があります。Discord のポリシー上、再選択に制限がある場合はこのツールでも変わりません。

---

## ⚠️ 注意

- このスクリプトは**教育および研究目的**です。Discord の利用規約はクライアントの自動化や自分のトークンの利用に制限を設けることがあり、アカウント制裁のリスクは利用者にあります。
- ブラウザのコンソールで動くコードは**そのページの権限**をそのまま持ちます。出所のわからないスクリプトを貼り付けないでください。
- トークンはアカウントへのアクセス権と同じです。画面共有・録画中には実行しないでください。
- Discord クライアントの構造が変わると、トークン探索が失敗することがあります。

---

## 📄 ライセンス & 免責

- 著作権は **비가드 (Bigad)** にあります。無断の複製・再配布・二次改変版の配布を禁じます。
- このツールの使用によって生じるアカウント制裁やデータ損失について、制作者は責任を負いません。

---

<div align="center">

### 🔗 作った人

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · 教育および研究目的</sub>

</div>
