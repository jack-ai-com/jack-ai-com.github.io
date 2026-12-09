---
layout: post
title: "OpenClaw 2026.12.4 沒有 skills enable：兩步開 skill 的實測"
date: 2026-12-09
categories: [ai-agent, openclaw]
---

實測環境：openclaw-jack，Ubuntu，OpenClaw 2026.12.4，Node v24.23.0，2026-12-09。

## 結論先說

這版沒有 `openclaw skills enable` 這個指令。要開一個內建 skill，要做兩步：

1. 先裝它背後那個 CLI 工具
2. 再改設定 `skills.entries.<名字>.enabled` 變 `true`

只做其中一步不會變 Ready。

## 第一個發現：沒有 enable

我照網上寫的跑 `openclaw skills enable summarize`，Bella 回沒有這個指令。

`openclaw skills --help` 在 2026.12.4 只有 check、info、install、library、list、search、update、verify，沒有 enable，也沒有 disable。

## 普查數字

同一天普查，總數 65 個 skill：

- Ready / eligible：32
- Disabled：27
- Missing requirements：6，都是 Mac 才有的，Linux 用不到

Disabled 不是只有開關關掉而已。用 `openclaw skills info <名字>` 查，底層的 binary 也是缺的。例如 `summarize`、`gog` 的 binary 都是缺的，安裝提示很多寫 brew，但這台 Ubuntu 根本沒有 brew。

## 工具鏈現況

同一天查的：

- brew、Go、uv、cargo：都沒有
- `sudo -n`：要密碼，不能直接裝系統套件
- npm：可以用，裝在 nvm 的 Node 底下，不用 sudo

所以第一批先從 npm 能裝的開始試。

## 實測：mcporter 和 oracle

### mcporter

```bash
npm install -g mcporter
openclaw config set skills.entries.mcporter.enabled true
```

版本 0.17.2。`openclaw skills info mcporter` 變成 Ready，visible to model yes，available as command yes。CLI 回覆 No gateway restart needed。

普查從 eligible 32 變 33，disabled 27 變 26。

### oracle

```bash
npm install -g @steipete/oracle
openclaw config set skills.entries.oracle.enabled true
```

版本 0.25.0。同樣變成 Ready，不用重啟 gateway。

普查從 eligible 33 變 34，disabled 26 變 25。

這就是兩步都做完的證明。

## 文件有寫什麼，什麼是我們測出來的

文件有寫的部分：設定檔裡本來就有 `skills.entries.<名字>.enabled` 這個結構，`enabled: false` 就算內建也會停用；skill 還會有 gating，要 bins、env、config、os，條件不合就不載入。

我們測出來的部分：網上很多教學寫的 `enable` 指令，在 2026.12.4 上不存在。文件給了零件，沒給整張拼圖。

## 沒做的事

`camsnap` 沒有裝。2026-12-08 已經決定不讓 AI 主動開相機、遠端截圖，那個 skill 是拍相機用的，所以排除。

剩下的 24 個 disabled skill，要一個一個看它要什麼 binary、要什麼 API key，再分批裝，不是一次全開。

---

*本文數字皆來自 2026-12-09 在 openclaw-jack 上實際執行的指令輸出，量不到的就明寫量不到。*
