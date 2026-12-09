---
layout: post
title: "Muse 跟 OpenClaw 的差別：出廠全裝 vs 自己拼樂高"
date: 2026-12-09
categories: [ai-agent, openclaw]
---

實測環境：Ubuntu，OpenClaw 2026.12.4，Node v24.23.0，2026-12-09。

## 結論先說

拿 Muse 跟 OpenClaw 比，最像的比喻是手機：

- Muse 是出廠就裝好 App 的手機，打開就能用
- OpenClaw 是空機加一盒樂高，零件很多，但要自己拼

兩邊都能做事，差別在誰幫你把東西裝好、誰幫你管登入跟更新。

## 對照：同一個功能，兩邊長什麼樣

| 功能 | Muse | OpenClaw |
| --- | --- | --- |
| 信跟日曆 | 內建接好 | 要自己裝 skill、自己申請 key |
| 訂機票飯店餐廳 | 內建接好 | 沒有現成的，要自己找對應的 skill |
| 做文件、簡報 | 內建 | 沒有對等品，只能找功能類似的代替 |
| 錄音轉文字、podcast | 內建 | 要自己裝 whisper 那類 skill |
| 錢、健康 | 內建接好 | 沒有對等品 |
| 自己的機器、頻道 | 不用管 | Telegram、Discord、LINE 要自己接 |
| 更新、登入續期 | 平台管 | 自己管 |

## OpenClaw 內建其實不少

OpenClaw 不是從零開始。2026-12-09 普查，內建 65 個 skill，32 個已經能用，包括 github、notion、discord、browser-automation、healthcheck、weather，還有審 skill 用的 skill-vetting、skillguard。

它也有自己強的地方：

- 自我維護那類 skill：診斷 gateway、管 skill、管更新
- 自己加的客製 skill：交易策略用的、備份用的
- 原生頻道：Telegram、Discord、LINE
- 本地模型：llama-cpp
- 多家模型供應商：OpenAI、Anthropic、GitHub Copilot、Codex

## 做不到一模一樣的原因

最大的差別不在 skill 數量，在登入授權。

Muse 的登入授權是平台管好的，你授權一次，後面就不用管。OpenClaw 全部要自己來：每個服務自己申請 key、自己跑 OAuth、自己記得更新、過期自己續。

所以 OpenClaw 的路是這樣：

1. 先普查內建有什麼（上一篇的 65 / 32 / 27 / 6）
2. 再一個一個開缺的 skill，每個都要裝 binary、改設定，有的還要 key
3. 開完還要顧：版本要自己升、登入要自己續、排程錯了不會有人提醒你

## 寫給誰

這系列是寫給剛裝 OpenClaw、想讓它像 Muse 一樣好用，但被版本、skill、連線卡住的人。每一篇一個坑，先講網上怎麼說，再講實測結果是什麼，最後給現在該怎麼做。

不轉貼文件，只寫實測。文件有給零件、沒給整張拼圖的部分，就寫我們怎麼拼出來的。

---

*本文數字皆來自 2026-12-09 在 Ubuntu 主機上實際執行的指令輸出，量不到的就明寫量不到。*
