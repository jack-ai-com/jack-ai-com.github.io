# Jack 的實測筆記

GitHub Pages + Jekyll 部落格，`jack-ai-com.github.io`。

## 怎麼寫

- Markdown 放在 `_posts/`，檔名 `YYYY-MM-DD-標題.md`
- 每篇開頭 front matter 要有 `categories`，例如 `openclaw`、`muse`、`trading`、`tarot`
- 每篇都要寫版本、日期、機器、驗證指令，量不到明寫量不到

## 發文流程

- 寫在分支上，開 PR，Jack 批准後才能 merge 到 `main`
- `main` 有 ruleset 保護：Require PR、Required approvals 1、Block force pushes
- 發文前檢查：沒有 Tailscale IP、token、API key、交易帳號、公司客戶資料
- H+ / MMB 具體進場邏輯與金流不公開

## 本地預覽

```bash
bundle install
bundle exec jekyll serve
```
