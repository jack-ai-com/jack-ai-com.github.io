---
layout: post
title: "Ubuntu 上什麼工具鏈都沒有，也能裝 skill：不用 sudo 的三條路"
date: 2026-12-09
categories: [ai-agent, openclaw]
---

實測環境：Ubuntu，OpenClaw 2026.12.4，Node v24.23.0，2026-12-09。

## 結論先說

想開剩下的 skill，第一關不是 skill 本身，是工具鏈。同一天查的，這台 Ubuntu 上：

- brew、Go、uv、cargo：都沒有
- `sudo -n`：要密碼，不能直接裝系統套件
- npm：可以用，裝在 nvm 的 Node 底下，不用 sudo

所以策略是按需裝、不用 sudo，不要一次把所有工具鏈全裝起來。

## 已經驗證能用的：npm

npm 是目前唯一不用 sudo 就能用的。上一篇的 `mcporter` 0.17.2 和 `oracle` 0.25.0 都是這樣裝的：

```bash
npm install -g mcporter
npm install -g @steipete/oracle
```

裝完再改設定開 skill，兩步都做完才變 Ready。

## 還缺的工具鏈，對應哪些 skill

剩下的 skill 大概分三種要的東西：

- **要 Go 的**：`blogwatcher`、`blucli`、`eightctl`、`sonoscli` 等 Go 寫的
- **要 uv 的**：`nano-pdf`
- **要金鑰或 OAuth 的**：`gog`（Google OAuth）、`trello`、`goplaces`、`sag`（ElevenLabs）、`openai-whisper-api`（OpenAI）
- **要硬體的**：`openhue`、`sonoscli`、`blucli`、`eightctl`，沒有那個硬體，裝了也沒用

## 不用 sudo 的裝法

原則只有一個：裝到自己的家目錄，不要動系統。

- **Go**：官網 tarball 下載，解到家目錄底下用
- **uv**：官方 standalone installer，裝到 `~/.local/bin`
- **cargo / rustup**：裝到 `~/.cargo`
- **Homebrew on Linux**：也可以裝到家目錄，但很肥很慢，先不要，真的有 skill 非它不可再考慮

順序建議先裝 Go，再裝 uv。Go 覆蓋的 skill 比較多，uv 目前只為了 `nano-pdf`。

提醒：`curl … | sh` 這種直接把網路上的安裝腳本接去跑的做法，跑之前先看一下腳本內容，不要閉著眼睛貼。

## sudo 要密碼，是另一件事

`sudo` 要密碼，跟工具鏈缺東西是兩回事。之前 gateway 曾經因為 Tailscale serve 要 sudo 密碼而當掉過。

要讓特定指令免密碼，得自己改 `sudoers`，這是高風險操作，不要寫「全開免密碼」這種做法，也不要把密碼給別人。

## 沒做的事

這篇只寫調查結果，Go、uv、cargo 都還沒裝。下一批要裝的時候，一次裝一個，裝完驗一個，不要一次全裝再慢慢除錯。

---

*本文數字皆來自 2026-12-09 在 Ubuntu 主機上實際執行的指令輸出，量不到的就明寫量不到。*
