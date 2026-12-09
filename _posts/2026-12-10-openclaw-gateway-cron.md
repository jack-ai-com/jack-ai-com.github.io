---
layout: post
title: "每天 23:55 的 daily-summary 錯兩次了：排程報錯不會有人提醒你"
date: 2026-12-10
categories: [ai-agent, openclaw]
---

實測環境：Ubuntu，OpenClaw 2026.12.4，Node v24.23.0，2026-12-09。

## 結論先說

OpenClaw 不會主動提醒你排程錯了。2026-12-09 普查，兩個排程一好一壞：

- `daily-summary`：每天 23:55，error，已經錯 2 次
- `Memory Dreaming`：每天 03:00，ok

不去看，你不會知道 daily-summary 已經連錯兩次了。

## Gateway 的狀態

同一天檢查，gateway 2026.12.4 還在跑，綁在本機 127.0.0.1:18789，Tailscale serve 模式，dashboard 只限本機。

但 12/7 gateway 連續當掉幾次，原因是 Tailscale serve 要 sudo 密碼，非互動式 sudo 拿不到密碼就失敗了。現在跑著，但 service 還有兩個提醒：

- service 的 PATH 裡有版本管理器
- 關機等待只有 5 秒，建議設 90 秒或更長

## 模型跟節點

同一天檢查的模型：

- 預設：`openai/gpt-6.2-sol`
- 備援：`anthropic/claude-opus-5-5`、`github-copilot/claude-sonnet-4.6`、`github-copilot/gpt-5.3-codex`
- 小任務：`openai/gpt-6-luna`，備援 `anthropic/claude-sonnet-5`

OpenAI 登入當時還能用，8 天後到期。手機節點：配對 2 台、0 台連線中，iPhone 配對好但斷線。

## 跟出廠全裝的助理差在哪

這篇其實就是差別的縮影。出廠全裝的助理，版本有人升、登入有人續、排程錯了有人提醒。OpenClaw 是你要自己顧的：版本你要升、登入你要續、skill 你要一個一個開、排程錯了也不會有人提醒你。

`openclaw doctor` 可以看狀態，養成習慣定期跑一次，不要等到要用才發現 gateway 已經不在了。

## 沒做的事

daily-summary 為什麼錯兩次，還沒去查。這篇只寫普查看到的狀態，原因等查了再寫，不先猜。

---

*本文數字皆來自 2026-12-09 在 Ubuntu 主機上實際執行的指令輸出，量不到的就明寫量不到。*
