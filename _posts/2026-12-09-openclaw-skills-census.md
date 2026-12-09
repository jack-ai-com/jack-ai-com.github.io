---
layout: post
title: "先別急著裝：把 65 個 skill 普查一次，27 個關著、6 個根本裝不了"
date: 2026-12-09
categories: [ai-agent, openclaw]
---

實測環境：Ubuntu，OpenClaw 2026.12.4，Node v24.23.0，2026-12-09。

## 結論先說

裝 OpenClaw 之前，先普查一次它到底帶了什麼。同一天查了兩次，數字一樣：

- 總數：65 個 skill
- Ready / 能用的：32 個
- Disabled / 關著的：27 個
- Missing requirements / 缺東西的：6 個

先看這張地圖，再決定要裝什麼，比一個一個亂裝省很多時間。

## 已經能用的 32 個

Ready 的不用再選，已經能用了。代表性的有：

- github、gh-issues、notion、discord
- browser-automation、canvas、diagram-maker、visualize
- healthcheck、weather、clawhub、control-ui
- skill-creator、skill-vetting、skillguard、soul-guardian

另外還有兩個自己加的 workspace skill：一個是交易策略用的，一個是備份用的。這兩個是客製的，不是內建的。

## 關著的 27 個：不是壞掉，是沒開

Disabled 最容易誤會。看到「關著」會以為只是開關沒開，實際上很多是底層工具也沒裝，要兩步才開得起來。上一篇寫的那個兩步流程，就是在處理這一群。

關著但關鍵的有：

- `gog`：Gmail、日曆、Drive，Google 那套
- `himalaya`：IMAP 收信
- `trello`、`obsidian`、`1password`
- `spotify-player`、`mcporter`、`oracle`

`mcporter` 和 `oracle` 在普查之後已經用兩步開起來了。開完之後普查數字從 Ready 32 變 34，Disabled 27 變 25。

## 缺東西的 6 個：Linux 上裝不了

這 6 個不是開關問題，是缺 Mac 才有的東西，在 Linux 上是缺件：

- apple-notes、apple-reminders、bear-notes
- gemini、peekaboo、things-mac

不用花時間在這一群，換機器才有意義。

## 最缺的三類

對照另一邊出廠就裝好的助理，最缺的是這三類：

1. **信跟日曆**：Gmail、Outlook、日曆
2. **訂東西**：機票、飯店、餐廳、買東西
3. **做文件**：文件、簡報、podcast、錄音轉文字

這些不是 OpenClaw 沒有，是要自己找對應的 skill、自己申請 key、自己接起來。內建那 65 個裡面沒有現成的答案。

## 普查怎麼跑

指令就兩個：

```bash
openclaw skills list
openclaw skills check
```

`list` 看有哪些，`check` 看每個是 Ready、Disabled 還是缺東西。`skills info <名字>` 可以再往下看它缺哪個 binary、缺哪個環境變數。

建議裝之前先跑一次，裝完再跑一次，對一下數字有沒有真的變。只看「裝好了」不夠，要看到 Ready 才算。

---

*本文數字皆來自 2026-12-09 在 Ubuntu 主機上實際執行的指令輸出，量不到的就明寫量不到。*
