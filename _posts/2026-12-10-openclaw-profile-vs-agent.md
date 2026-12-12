---
title: "Profile 跟 Agent 到底差在哪？一台機器、三層架構"
date: 2026-12-10
categories: [ai-agent, openclaw]
mermaid: true
---

實測環境：Ubuntu，OpenClaw 2026.12.4，Node v24.23.0，2026-12-10

這篇的底稿是一段 ChatGPT 對話，我把它整理成文章，順手對照自己的環境核對了一遍。先講清楚分工：觀念說明來自那段對話，指令的部分我有在 OpenClaw 2026.12.4 上實際跑 `--help` 核對過，沒驗過的我會直接寫「未驗證」。文末建議的架構是建議，不是我的現況。

## 一句話區別

- **Profile**：一整套 OpenClaw 執行環境，包括設定、Gateway、Channels、Agents、登入狀態。
- **Agent**：某個 Profile 裡面的一個 AI，有自己的角色、工作目錄、記憶跟模型設定。
- **Auth Profile**：第三個容易搞混的，專管 AI Provider 的登入憑證，例如兩個 ChatGPT／Codex 帳號。

一台機器 → 多個 Profile → 每個 Profile 可以有多個 Agent。官方文件支援單一 Gateway 內的 Multi-Agent Routing，也支援用不同 Profile 跑多個 Gateway。

```mermaid
flowchart TB
  host["同一台 Windows / Linux / macOS 主機<br/>安裝 OpenClaw CLI"]
  subgraph prof_default["Profile: default — Gateway A"]
    d_main["Agent: main<br/>日常助理"]
    d_coding["Agent: coding<br/>程式開發"]
    d_erp["Agent: erp<br/>ERP 顧問"]
  end
  subgraph prof_trader["Profile: trader — Gateway B"]
    t_main["Agent: main<br/>交易協調"]
    t_analyst["Agent: analyst<br/>行情分析"]
    t_risk["Agent: risk<br/>風險檢查"]
  end
  host --> prof_default
  host --> prof_trader
```

示意架構：兩個 Profile、六個 Agent。每個 Profile 有自己的設定與狀態；同一 Profile 中可配置多個 Agent。

這個架構不是要求你一定建立六個 Agent，而是說明兩者的關係。

## Profile 隔離了什麼

| 項目 | 不同 Profile |
| --- | --- |
| openclaw.json 設定 | 分開 |
| Gateway 執行環境 | 分開 |
| Gateway 連接埠 | 可分別指定，同時跑要避開衝突 |
| Agent 清單 | 分開 |
| Agent Workspace | 預設分開 |
| 對話歷史 | 分開 |
| AI Provider 認證狀態 | 預設分開 |
| Discord／Telegram 設定 | 分開 |
| 排程及執行狀態 | 各自管理 |
| 系統檔案及網路存取 | 不保證隔離 |

最重要的一行是最後一項：**Profile 是應用程式層級的隔離，不等於 Docker、VM 或作業系統安全沙箱**。不要把它當成沙箱用。

目錄上，Linux／macOS 的預設 Profile 通常在 `~/.openclaw/`（裡面有 `openclaw.json`、`workspace/`、`agents/`、`state/`），另一個 Profile 會是類似 `.openclaw-trader/` 的目錄。Windows 則在使用者目錄下有對應的 `.openclaw\` 與 `.openclaw-trader\`。如果設了 `OPENCLAW_STATE_DIR` 或 `OPENCLAW_CONFIG_PATH`，位置會不一樣。

為什麼要開多個 Profile？以我的環境為例：日常用的 default Profile 跑個人助理、收 LINE／Discord／Telegram 訊息、做研究跟程式工作，可以頻繁改模型、Skills、工具；交易用的 trader Profile 只跑交易流程，有自己的 Gateway 跟排程、獨立的 API Key、紀錄跟模型設定，權限也可以訂得比較嚴，不受日常那邊的設定變更直接影響。交易要的是穩定、可預測，這點分開是對的。

## Agent 有什麼

Agent 是真正做事的單位。每個 Agent 可以設定自己的角色、模型、工具權限、Workspace、記憶與工作方式。同一個 default Profile 裡面可以有：main（總助理）、coding（程式開發）、erp（ERP 顧問）、research（網路研究）、reviewer（程式碼審查），每個配不同模型也可以，但不是規定。

以一個 Agent 為例，它獨立擁有的東西包括：

- **Workspace**：程式、任務指示、個人化設定、記憶檔案
- **Memory／Context**：`MEMORY.md`、歷史筆記、可載入的工作上下文
- **Session Store**：自己的對話歷史與狀態資料庫
- **Authentication**：Agent 專屬模型登入，也可以共用或繼承認證
- **Tools／Skills／Sandbox**：這個 Agent 能用哪些工具、載入哪些技能、要不要用沙箱

Workspace 裡常見的檔案：

- `AGENTS.md`：工作流程、行為規則、執行指示
- `SOUL.md`：AI 的角色、風格與原則
- `IDENTITY.md`：Agent 的名稱及識別資訊
- `USER.md`：使用者背景與偏好
- `TOOLS.md`：工具環境與使用備註
- `MEMORY.md`：長期記憶
- `memory/`：每日或其他持續記憶檔案

同樣的警告再講一次：**Agent 不等於安全沙箱**。不同 Agent 的 Workspace 雖然分離，但只要有主機檔案存取權限，就可能讀到別的目錄。真的要限制存取，要另外設定 Sandbox 跟 Tools Policy。

## Profile、Agent、Session、Subagent

這四個也很容易混在一起：

| 概念 | 是什麼 | 生命週期 |
| --- | --- | --- |
| Profile | 一套 OpenClaw 執行環境 | 長期 |
| Agent | 一個專門角色或工作單位 | 長期 |
| Session | 某個 Agent 的一次對話上下文 | 可持續或重設 |
| Subagent | 為特定任務派出的子執行單位 | 通常隨任務結束 |

所以不需要為每一次聊天建立 Agent，也不需要為每個 Subagent 建立 Profile。同一 Agent 可以有很多 Session，也可以派出 Subagent 去做研究、開發或審查，再把結果交回來。

## 模型跟帳號

不同 Agent 可以用不同模型，例如 main 配 Gemini、coding 配 Codex、erp 配 Claude。一個 Agent 也可以配 Primary Model 跟 Fallback Models。

但要分清楚：**切換模型不會自動換成另一個 Agent 的記憶、角色或 Workspace；切換 Agent 也不一定換成不同的 AI Provider**。這是兩個不同的操作。

同一家 Provider 有兩個帳號時，Auth Profile 就派上用場。官方支援同一 Provider 多個 Auth Profile，可以用 `auth.order` 設定候選順序，或在 Session 裡指定特定認證。做法有三種：不同 Agent 各自登入、同一 Agent 配多個 Auth Profile、多個使用者共用 Gateway 各自管登入。

不過有一點要特別小心：**設了兩個帳號，不代表帳號 A 的額度用完就一定會自動切到帳號 B**。會不會切，取決於模型失敗轉移、認證輪替、錯誤分類及冷卻規則；額度也不會合併。這點 ChatGPT 的回答裡有寫，我也認同，沒驗證過就不要假設它會自動切。

## 實測指令（2026.12.4 核對過）

以下指令我在 OpenClaw 2026.12.4 上跑 `--help` 核對過，子指令跟參數都存在：

```bash
# 查看兩個 Profile 各有哪些 Agent
openclaw gateway status
openclaw agents list
openclaw --profile trader gateway status
openclaw --profile trader agents list

# 在指定 Profile 新增 Agent
openclaw agents add coding
openclaw --profile trader agents add analyst

# 檢查 Agent 與 Channel 的綁定
openclaw agents list --bindings
openclaw --profile trader agents list --bindings

# 把 Telegram 特定帳號的訊息路由給指定 Agent
openclaw agents bind --agent coding --bind telegram:dev

# 查看模型認證
openclaw models status --agent main
openclaw models auth list --provider openai-codex
```

`openclaw agents --help` 在 2026.12.4 上列出的子指令是：`add`、`bind`、`bindings`、`delete`、`list`、`render-blobster`、`set-identity`、`team`、`unbind`。`agents bind` 的 `--bind telegram:dev` 裡的 `dev`，必須是已經配置好的 Telegram Channel Account ID。

## 怎麼決定：開 Profile 還是加 Agent

- 只是要長期專業角色（Coding、ERP、Research）：在現有 Profile 新增 Agent 就好。
- 需要獨立 Gateway、設定與故障範圍：開新的 Profile。
- 只是暫時執行任務或開另一段對話：用 Session 或 Subagent，不要開 Agent，更不要開 Profile。
- 只是想換另一個模型：改 Agent 的模型設定就好，不需要開 Profile。
- 要用另一個 ChatGPT／Codex 登入帳號：用 Auth Profile。

我自己的做法：交易保持獨立 Profile，因為穩定性要求高，工具權限也另外限制。必要時，交易執行跟一般研究還可以放到不同的系統使用者或 VM，增加安全隔離。

另外，ChatGPT 的回答裡提到，同機兩個 Profile 的 Gateway 基礎連接埠建議至少相隔 120，避免衍生的 Browser／CDP 連接埠衝突，舉例是 default 用 18789、trader 用 19789。**這點我沒驗證過**，先記在這裡。我的 Linux 跟 Windows 各自用 18789 沒衝突，是因為它們是不同主機，不需要改。

## 結論

- 用 **Profile** 區分獨立的執行環境。
- 用 **Agent** 區分專業角色。
- 用 **Session／Subagent** 區分具體任務。
- 用 **Auth Profile** 管理多個 AI 登入帳號。

這樣既能保留交易環境的獨立性，又不需要為每個模型、每項工作都建立新的 Gateway。

來源：一段 ChatGPT 分享對話（標題「說明 Profile 與 Agent」）整理，指令部分以 OpenClaw 2026.12.4 實測 `--help` 核對，未驗證處已在文中標明。
