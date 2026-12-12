---
title: "Telegram 下令被擋？OpenClaw 的 owner 權限是什麼、怎麼設定"
date: 2026-12-12
categories: [ai-agent, openclaw]
mermaid: true
---

實測環境：OpenClaw 2026.12.3（Control UI 中文介面），2026-12-12

我遇到一個問題：在 Telegram 私聊裡叫 agent 合併一個 PR，它拒絕了。不是 CI 沒過，是它說我缺「操作者寫入權限」，給了兩個做法：從 Control UI 下令，或把我的 Telegram 身分加進 `commands.ownerAllowFrom`。

我當下冒出一串問題：Gateway 管理員、owner、Telegram 身分、Gateway owner 權限、Gateway 使用的 GitHub 身分，這些到底是什麼？設定在哪一層？Control UI 裡找不到 Config 怎麼辦？這篇把我問的、查到的、實際操作的路徑整理出來，給同樣卡住的人。很多人不會下命令，所以 UI 路徑寫在前面，命令放後面當備案。

## 先講結論：合併要過兩道門

一道是 OpenClaw 的：**誰有資格下令**。一道是 GitHub 的：**執行合併的帳號有沒有權限**，加上分支保護規則（CI 全綠、審查通過）。我卡住的是第一道。

```mermaid
flowchart TB
  layer1["第一層：下令的身分<br/>Telegram / Control UI<br/>要過 owner 這關"]
  layer2["第二層：Gateway 所在機器的作業系統帳號<br/>agent 用這個帳號跑指令"]
  layer3["第三層：那台機器登入的 GitHub 帳號<br/>要過 GitHub 分支保護這關"]
  layer1 --> layer2 --> layer3
```

## 名詞解釋

把一台跑 OpenClaw 的機器想成一棟大樓，Gateway 是總機兼管理室，agent 是在裡面工作的員工。

**Gateway** 是 OpenClaw 的核心程序，一個 Profile 一個。它收 Telegram、Discord、Control UI 傳來的訊息，轉給 agent，再執行工具。所有指令先經過它，它決定要不要受理。

**Gateway 管理員** 不是 OpenClaw 裡面的職稱，是能碰到那台機器、改 `openclaw.json` 設定檔、重啟 Gateway 的人。agent 說「請 Gateway 管理員改設定」，意思就是這件事它自己不能做，要機器主人去改。

**Telegram 身分**：OpenClaw 認的是「身分」，不是「人」。你在 Telegram 上的身分長得像 `telegram:123456789`（後面是你的 Telegram 用戶 ID），在 Discord、Control UI 登入又是另外的身分。權限綁在身分上，所以同一個你，從 Control UI 下令可以、從 Telegram 下令不行，是因為兩個身分的權限不一樣。

**owner 跟一般聊天權限的差別**，這是最容易混的地方。OpenClaw 有兩層：

- `channels.telegram.allowFrom`（配對）：允許你跟 bot 聊天。私聊能講話、問事情，就是有這一層。
- `commands.ownerAllowFrom`（owner）：認你是「老闆」，可以下操作者指令。合併 PR 這種會改東西的寫入操作，只接受 owner 下的令。

所以被擋的原因不是 agent 不認識你，是你的 Telegram 身分只被登記成「可以聊天的客人」，還沒被登記成「老闆」。**配對成功不等於是 owner。**

**Gateway owner 權限** 是那個 Gateway 裡的最高權限，不只是「可以合併 PR」。owner 可以下所有操作者指令，包括改設定、批准危險操作。等於給你的 Telegram 身分一把整棟大樓的總鑰匙，而不是某一間房間的鑰匙。而且鑰匙綁在 Telegram 帳號上，帳號被盜，對方就能用 owner 身分命令那個 Gateway。加之前要想清楚這一點。

**那從 Control UI 下令為什麼不用登記？** Control UI 是 Gateway 自己提供的管理介面，連線時要帶 Gateway token（或 Tailscale 身分）通過認證。文件寫得很清楚：owner-only 指令要求下令者是 owner，**或是**持有 `operator.admin` 權限的內部通道——Control UI 就是那個內部通道，天生是操作者等級。反過來說，Gateway token 就等於總鑰匙，誰拿到誰就是操作者，不能外流。

## 這些設定在哪一層？

`allowFrom` 跟 `commands.ownerAllowFrom` 都是 **Profile 層級**的設定，寫在該 Profile 的 `openclaw.json` 裡，由那個 Profile 的 Gateway 執行，不是某個 agent 自己的設定：

- `channels.<頻道>.allowFrom`：每個頻道各自一份，管誰可以跟 bot 聊天。
- `commands.allowFrom`：管誰可以用一般指令，可以分頻道設。
- `commands.ownerAllowFrom`：管誰是 owner，一個名單管整個 Profile，不分頻道、不分 agent。

一個 Profile 有一份設定檔、跑一個 Gateway 程序。改了 owner 名單，影響的是整個 Profile 裡所有 agent 跟頻道。

## UI 操作路徑（不用下命令）

文件裡說 Control UI 有 Config 頁面可以改設定檔，但我這版（2026.12.3）的介面重新排過，設定選單裡沒有獨立的 Config 項目，長這樣：

![設定選單](/assets/img/openclaw-owner/settings-menu.png)
_設定選單：偏好設定、連線、代理 & 工具，沒有 Config 項目。_

先講語言，因為中文選單跟文件對照很痛苦：**設定 > 偏好設定 > 外觀**，往下捲到「語言與文字」，第一項「語言」可以切換成英文。

![語言設定](/assets/img/openclaw-owner/language.png)
_語言設定在「外觀」頁面下半部。_

owner 設定藏在這裡：**設定 > 代理 & 工具 > 自動化**，往下捲到「進階設定」，最下面有兩項長得很像，不要點錯：

- 「指令提權存取規則」是 `commands.allowFrom`，管誰可以用一般指令，**不是** owner。
- 「指令擁有者」才是 `commands.ownerAllowFrom`。

![指令擁有者設定](/assets/img/openclaw-owner/owner-setting.png)
_「指令擁有者」在自動化頁面的進階設定最下方。_

操作步驟：

1. 點「指令擁有者」右邊的「新增」。
2. 輸入 `telegram:<你的用戶 ID>`，前綴 `telegram:` 要一起打。用戶 ID 可以問 agent，或用 Telegram 的 userinfobot 查。
3. 清單裡本來就有的條目留著不要刪，只新增這一條。
4. 存檔／套用。如果跳出要重啟 Gateway 的提示，確認重啟，挑 agent 沒在跑排程、你也沒在跟它對話的時候做。重啟期間 agent 會短暫離線。
5. 回 Telegram 私聊，先下一個無害的 owner-only 指令測試身分有沒有被認，確認沒被擋，再下真正要做的指令。

想收回權限，回到同一頁把這條刪掉就行。

## 命令做法（備案）

會用 Terminal 的話，在 Gateway 那台機器上先看現有條目：

```bash
openclaw --profile <你的profile> config get commands.ownerAllowFrom
```

再寫入。注意 `config set` 是整段取代，所以要把原有條目加上新的一起寫回去，不能只寫新的一條：

```bash
openclaw --profile <你的profile> config set commands.ownerAllowFrom '["原有條目", "telegram:123456789"]'
```

寫入後如果下令還是被擋，重啟 Gateway：

```bash
openclaw --profile <你的profile> gateway restart
```

聊天裡的 `/config` 指令也能改設定，但它預設是關的（`commands.config: false`），而且本身就是 owner-only，所以不能拿它來把自己變成 owner。

## 第三層：Gateway 使用的 GitHub 身分

這一層不屬於 OpenClaw 的 Profile／Gateway／agent 任何一個，它綁的是**那台機器的作業系統帳號**。agent 執行合併時，是用那個帳號在跑指令，它用哪個 GitHub 身分，取決於那台機器上登入了什麼：`gh` CLI 登入的帳號、git 存的憑證、SSH key。

這跟在同一台主機上用 Claude Code、Codex 是一樣的：它們各自有 AI 供應商的登入，但碰 GitHub 時，大家共用同一套憑證。誰在那台機器上登入了 GitHub，所有工具就都是那個身分。想確認目前用哪個帳號，在那台機器跑 `gh auth status`。

可以綁不一樣，由輕到重：

- **給單一 agent 專屬 token**：在 agent 設定裡給環境變數 `GH_TOKEN`，那個 agent 跑 `gh` 時就用這個 token，其他工具不受影響。
- **用 fine-grained token 限縮範圍**：只給單一 repo、只給需要的權限。就算 token 外洩，影響也只有那個 repo。
- **不同 Profile 用不同作業系統帳號跑**：隔離最徹底，設定維護也最麻煩。
- `gh auth switch` 切換帳號是全域的，一切換整台機器的工具都跟著換，不適合拿來做隔離。

我的建議：agent 如果要負責合併 PR，它的 GitHub 身分最好是專用帳號或專用 token，只給需要的 repo 權限，不要用你本人的帳號。理由跟 owner 那題相同——agent 的權限範圍應該剛好夠用就好，不要多。

## 結論

- Telegram 私聊能聊天，不代表是 owner；配對（`allowFrom`）跟 owner（`commands.ownerAllowFrom`）是兩層。
- Control UI 連線天生是操作者等級，不用登記 owner，但 Gateway token 等於總鑰匙。
- owner 設定在 UI 的「設定 > 代理 & 工具 > 自動化 > 進階設定 > 指令擁有者」，不用下命令也能改。
- 把 Telegram 加成 owner 之前想清楚：那是整個 Gateway 的最高權限，不只合併 PR。
- GitHub 身分綁的是機器帳號，跟 Claude Code、Codex 共用同一套憑證；要隔離就給 agent 專屬 token。

來源：我自己的實測過程（OpenClaw 2026.12.3），owner 與 Control UI 的權限定義對照 OpenClaw 官方文件（slash commands 與 control-ui 兩篇）核對過。介面位置是這版的實況，之後版本可能再改。
