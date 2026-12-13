---
title: "以為登入壞了，其實是模型、帳號綁定跟備援一起出問題"
date: 2026-12-13
categories: [ai-agent, openclaw]
mermaid: true
---

實測環境：Ubuntu，OpenClaw 2026.12.4 升到 2026.12.10，Node v24.23.0，2026-12-12 深夜到 12-13 凌晨

昨晚我的 OpenClaw 出了一串問題，症狀看起來像登入壞掉，實際上是三個不同的問題疊在一起。這篇把發生原因跟處理方式整理出來，因為每個症狀都很容易誤判，照著表面訊息修會修錯地方。

## 症狀：看起來全是登入問題

事情是這樣開始的：Telegram 私聊裡跳出 OpenAI 裝置代碼登入畫面，叫我輸入一次性代碼。我點了登入按鈕，卻直接進 ChatGPT 首頁，沒有輸入代碼的地方。接著 bot 回了一句：

```
OpenClaw couldn't finish this request. Check the conversation before trying again.
```

同時，每晚 23:55 的 daily-summary 排程已經連續失敗 6 次，錯誤訊息是「Your model provider needs a new login」。

三個症狀都指向登入。但查下去，**OpenAI 登入從頭到尾都是好的**：兩個 OAuth 帳號都沒過期，用量還剩 93%。

## 真因一：預設模型需要更新的 Codex

看 log 才知道真正錯誤：

```
gpt-6.3-astra needs a newer Codex than 0.174.0.
Update your global Codex with "npm i -g @openai/codex", then restart the Gateway.
Or choose another model.
```

預設模型被換成了 `openai/gpt-6.3-astra`，但機器上的 Codex 版本太舊，跑不了這個模型。更麻煩的是備援也沒接住：主模型失敗後切到 Claude 備援，但切換時把 OpenAI 的登入身分一起帶過去，Claude 後端發現是別家的憑證，直接拒絕：

```
CLI backend "claude-cli" cannot use auth profile "openai:<帳號>" owned by "openai"
```

主模型失敗、備援誤用身分，整則訊息就掛了。系統偵測到「provider needs a new login」，把我導去重新登入——但登入根本沒壞，照著做只是浪費時間，還差點把裝置代碼貼到聊天裡（那組代碼在有效期間內等於密碼，不要傳給任何人）。

**處理**：照 log 的建議，更新 Codex 並重啟 Gateway：

```bash
npm i -g @openai/codex
openclaw gateway restart
```

更新前先備份設定檔。更新後傳一句話測試，bot 正常回話，跑的正是 gpt-6.3-astra。

一個插曲：`openclaw models status` 在這段期間一直顯示 `gpt-6.3-astra requires api-key auth`、OpenAI 狀態 missing，看起來像真的缺登入。但那個檢查在 Gateway 執行中讀不到完整的登入狀態，是誤報。**判斷修好沒，以 bot 能不能回話為準，不要只看 status 顯示。**

## 順手升級：2026.12.4 → 2026.12.10

既然問題出在版本跟不上，我決定把 OpenClaw 從 2026.12.4 升到最新穩定版 2026.12.10。12.10 本身是小修補版，幾乎全是 GPT-6.3 Astra 的修正，其中一項就是把內建 Codex runtime 更新到 0.177.3——正是剛剛手動裝的那個版本。升上去之後，這類問題由 OpenClaw 自己處理。

但從 12.4 升到 12.10 會跨過 **2026.12.9 這個大版本**：session compaction 機制重寫、舊的 compaction 設定被移除，升級後要跑 `openclaw doctor --fix` 遷移。而且 12.6 起資料庫格式有變，**升上去想退回舊版，只能還原備份**，不能直接降版；doctor 改過的設定也不會因為退版自動還原。

我的升級順序：

1. **完整備份** `~/.openclaw`（設定＋狀態＋agent 資料），不是只備份設定檔。這次備份 1.6GB。
2. 從 terminal 升級，指定版本，不用 UI 更新：`npm i -g openclaw@2026.12.10`。注意 npm 可能擋 install scripts，OpenClaw 的 postinstall 要放行：`npm install -g --allow-scripts=openclaw openclaw@2026.12.10`。
3. 跑 `openclaw doctor --fix` 做遷移。第一次它進不了維護模式，因為 Gateway 還在跑；把 Gateway 服務停下來再跑就通了。遷移內容是清掉舊的 compaction 設定（`agents.defaults.compaction: Unrecognized key: "mode"` 這個錯誤就是它）。
4. 重啟 Gateway，逐項驗證：版本、skill 數量（升級前 46 個可用，升級後一樣 46）、Telegram／Discord／LINE 三個頻道都 connected、預設模型跟備援沒變、排程還在。
5. 傳一句話給 bot 確認能正常回話，才算完成。

## 真因二：排程記錄的帳號被換過

升級完，daily-summary 還是失敗。查 log，錯誤寫得很清楚：

```
Automation "daily-summary" runs on account openai:default,
which was signed in again or replaced since the job recorded it.
```

排程建立時記錄了它要用哪個帳號執行，後來那個帳號被重新登入或換過，系統為了安全，拒絕用「跟記錄時不一樣的帳號」跑排程。這是刻意的安全設計，不是 bug。

log 附的解法是 `openclaw automations edit <job-id> --model <provider/model>@openai:default`，但我跑了被拒絕，原因是 daily-summary 是 systemEvent 類型、用 main session 執行，模型跟帳號綁定不在排程本身，而在 main session 裡。正確做法是在 Telegram 私聊裡下：

```
/model openai/gpt-6.3-astra@openai:<帳號>
```

這裡有個要想清楚的點：**綁哪個帳號，額度就記在哪個帳號上**。我的機器上有兩個 OpenAI 帳號，排程記錄的是 default 帳號，但我平常聊天用的是另一個帳號，也想讓排程用那個帳號的額度。最後把 main session 綁到我想要的帳號，手動觸發一次排程實測，結果 ok，連續錯誤歸零，不用重建排程。

## 真因三：備援的登入真的過期了

三個問題裡，只有這個是真的登入問題：Claude 備援的 OAuth session 過期且無法自動刷新（401）。這解釋了備援為什麼接不住——除了誤用身分那次，它自己的登入也早就失效了。

處理方式是重新登入：Telegram 私聊送 `/login` 選 Claude，或在機器上跑：

```bash
openclaw models auth login --provider 'claude-cli' --force
```

這步要帳號本人授權，沒辦法代做。主模型正常時用不到備援，所以它一直沒被發現——這正是問題所在。

## 心得

```mermaid
flowchart TB
  symptom["症狀：跳登入畫面、排程失敗<br/>看起來全是登入問題"]
  check_log["先看 log，不要照表面訊息修"]
  cause1["真因一：模型需要更新的 Codex<br/>備援誤用身分接不住"]
  cause2["真因二：排程記錄的帳號被換過<br/>系統拒絕執行"]
  cause3["真因三：備援登入真的過期"]
  symptom --> check_log
  check_log --> cause1
  check_log --> cause2
  check_log --> cause3
```

1. **表面訊息會誤導人，log 不會。**「needs a new login」出現了三次，三次都不是 OpenAI 登入壞掉。動手修之前先看 log 的原文錯誤，它通常連解法都寫好了。
2. **裝置代碼等於密碼。**登入流程跳出一次性代碼時，先確認是自己觸發的；不是自己觸發的立刻取消。代碼不要貼到任何聊天裡。
3. **備援要實測，不要假設它會接。**我的備援同時有兩個問題（誤用身分、登入過期），平常完全看不出來，主模型一壞就一起掛。設定好備援之後，故意讓主模型失敗一次驗證，是值得的。
4. **換模型、換帳號之後，檢查排程綁定。**排程會記錄建立時的帳號，帳號重新登入或更換後它會拒絕執行，而且錯誤訊息只會說「needs a new login」，很容易誤判。
5. **升級前完整備份，升級後逐項驗證。**跨大版本升級有遷移、有資料庫格式變更，退版只能靠備份。驗證清單（版本、skill、頻道、模型、排程、實際對話）跑完才算升級完成。
6. **`models status` 的顯示不一定準。**Gateway 執行中它讀不到完整狀態，會誤報缺登入。以實際對話能不能跑為準。

來源：我自己的實測過程，2026-12-12 深夜到 12-13 凌晨。版本資訊對照 OpenClaw 2026.12.9／12.10 發佈說明核對過。
