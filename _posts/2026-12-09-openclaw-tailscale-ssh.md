---
layout: post
title: "連線等 180 秒還超時，不一定是你的錯：Tailscale SSH 的兩個過期陷阱"
date: 2026-12-09
categories: [ai-agent, openclaw]
---

實測環境：Ubuntu，OpenClaw 2026.12.4，Node v24.23.0，2026-12-09。

## 結論先說

用 Tailscale SSH 連 OpenClaw 主機，連不上不一定是你的指令打錯。我們踩過兩個跟「過期」有關的坑：

1. 第一次連線的授權提示，20 秒就過期
2. 虛擬機器換過，`known_hosts` 就不見了，主機驗證失敗

## 坑一：授權要馬上按，20 秒不夠

第一次從一個新位置連過去，Tailscale 會跳授權提示，要人按一下才放行。一開始等待只設 20 秒，授權還沒按完就超時，連線在交換訊息的階段就斷了。

解法是把等待改成 180 秒。授權按下去之後，連線就通了。按慢了就過期，只能再連一次、再按一次。

## 坑二：VM 換過，known_hosts 就不見

第二次卡住是主機驗證失敗。虛擬機器換過之後，`~/.ssh/known_hosts` 裡的紀錄不見了，SSH 認不得這台主機，就不讓連。

解法是重新認一次主機。我們用的設定是：

```bash
-o StrictHostKeyChecking=accept-new
```

第一次遇到新主機就認下來、寫進 `known_hosts`，之後就不用再認。這個設定就是因為 `known_hosts` 會跟著 VM 一起不見才需要的。

## 連線長什麼樣子

SSH 指令範本（IP 和帳號已打碼，照你的環境換）：

```bash
ssh -i ~/.ssh/id_ed25519 -o BatchMode=yes \
  -o StrictHostKeyChecking=accept-new \
  -o UserKnownHostsFile=~/.ssh/known_hosts \
  -o ProxyCommand="python3 ~/workspace/tunnel_connect.py %h %p" \
  <帳號>@<Tailscale IP>
```

中間那個 `tunnel_connect.py` 是我們自己的小幫手：透過 runtime 的 tunnel proxy（port 3130）開 HTTP CONNECT 通道，再把 SSH 的資料轉過去。它的 timeout 設 180 秒，就是因為第一次 tunnel 請求要等授權。

## 三次連線的時間線

1. 第一次：20 秒超時，授權沒按完
2. 第二次：主機驗證失敗，`known_hosts` 不見了
3. 第三次：等待改 180 秒、重新認主機，連上了

## 提醒

這篇的重點是連線本身，不是 OpenClaw 的版本。IP、帳號、key 路徑都是你自己的，貼出來之前先打碼，不要把真實的貼到公開文章裡。

---

*本文數字皆來自 2026-12-08～2026-12-09 在 Ubuntu 主機上實際執行的指令輸出，量不到的就明寫量不到。*
