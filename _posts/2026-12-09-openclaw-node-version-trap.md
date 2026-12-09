---
layout: post
title: "Gateway 明明升了，terminal 卻還在 2026.10.7：nvm 預設 Node 的坑"
date: 2026-12-09
categories: [ai-agent, openclaw]
---

實測環境：Ubuntu，OpenClaw 2026.12.4，Node v24.23.0，2026-12-09。

## 結論先說

同一台機器上可以同時存在兩個 OpenClaw。Gateway 已經升到 2026.12.4，不代表你在 terminal 打 `openclaw` 叫到的是同一版。

我遇到的情況是：gateway 跑著 2026.12.4，terminal 預設 Node 底下的 CLI 卻還是 2026.10.7，連狀態資料庫都讀不懂。

## 症狀：版本號對不上

在 terminal 裡：

```bash
openclaw --version
```

顯示 2026.10.7。再跑 `openclaw models status`，報錯說狀態資料庫是 schema 41，這版讀不懂——這版只支援到 schema 20。

但 gateway 明明是 2026.12.4，在正常跑。第一反應會以為升級失敗，其實升級沒失敗，是你叫錯了版本。

## 原因：nvm 底下有兩個 Node

這台 Ubuntu 用 nvm 管 Node。升級時裝了新的 Node v24.23.0，OpenClaw 2026.12.4 裝在那底下；但 terminal 的預設 Node 還是 v24.22.1，那底下裝的是舊的 OpenClaw 2026.10.7。

兩個版本並存，誰先被叫到，看你當下用的是哪個 Node。

最容易踩的第二個坑是 `nvm use`：

```bash
nvm use 24.23.0
```

這只換「這一次、這個視窗」的 Node。關掉 SSH 重連回來，預設又回到 v24.22.1，`openclaw --version` 又變回 2026.10.7。

## 解法：改預設，不是只換一次

要改的是預設：

```bash
nvm alias default 24.23.0
```

改完關掉 SSH，重新連進來再驗：

```bash
node --version
openclaw --version
```

應該看到 Node v24.23.0，和 `OpenClaw 2026.12.4 (ba32dcf)`。

## 驗證數字

2026-12-09 中午檢查，同一台機器：

- `nvm alias default`：24.23.0
- 預設 `node --version`：v24.23.0
- 預設 `openclaw --version`：OpenClaw 2026.12.4 (ba32dcf)
- Gateway：2026.12.4，還在跑

兩邊終於是同一版了。

另外提醒：不走 nvm 的系統 Node 是 v22.23.4，不要跟 nvm 的 v24.23.0 搞混。看版本的時候，先看你現在在哪個 Node 底下。

## 怎麼判斷你有沒有踩到這個坑

很簡單，兩個地方的版本號對不起來，就是踩到了：

1. Gateway / 介面顯示的版本
2. terminal 裡 `openclaw --version` 顯示的版本

先別急著重裝，先跑 `node --version` 和 `nvm alias default`，看預設 Node 是不是你以為的那個。

## 提醒

這是 2026.12.4 當時的狀況。OpenClaw 一週出了好幾個穩定版，新版的做法可能已經改了，照做的時候先對一下你那版的版本號。

---

*本文數字皆來自 2026-12-09 在 Ubuntu 主機上實際執行的指令輸出，量不到的就明寫量不到。*
