# 導讀：代理寫程式很快，安全審查要怎麼跟上

網頁：https://lushinshang.github.io/codex-security-sdlc/

導讀 Vanessa Sauter（OpenAI 資安部署工程師）〈Building security review into your SDLC with Codex Security〉（OpenAI Developers，2026-11-23）。非官方導讀，資料截至 2026-12-04，2026-12-05 發布。

## 200字介紹

AI 代理產生與修改程式的速度，讓人工審 pull request 的節奏跟不上。Sauter 主張把代理式安全審查放進開發流程：用 AGENTS.md、SECURITY.md、威脅模型與知識庫交代系統脈絡，依變更與風險設定掃描範圍和回報門檻，並要求每個發現可查證。本文整理做法與範例，另列出和目前官方文件、發行紀錄的差異。

## 製作聲明

分析、撰稿、查證、審稿、截圖翻譯與插圖皆由 AI 模型完成，不是人類分析，未經人工逐句校稿。

| 步驟 | 模型 |
|---|---|
| 統籌、撰稿、開頁複核、版面檢查 | Claude Sonnet 5.5 |
| 查證 | Claude Sonnet subagent；Gemini（`gemini-4-hydrogen-high`，經 agy CLI） |
| 跨模型審查 | `gpt-6.2-astra`（經 codex CLI，唯讀） |
| 事實編輯審稿、終審潤稿、總編輯審查、驗收 | Claude Sonnet subagent |
| 截圖翻譯、動態 SVG、概念圖 | `gpt-6.2-sol`（經 codex CLI） |
| 圖片讀回 | `gpt-6.1-terra`；Gemini |

未安裝或執行 Codex Security。示意圖有幾處在讀回後由主控手改；最後改過的門檻圖與掃描範圍圖沒有再做模型讀回。掃描範圍圖的「其他目錄」是本文加的示意。

## 檔案

| 檔案 | 說明 |
|---|---|
| `index.html` | 導讀網頁 |
| `codex-security-sdlc.md` | 導讀 Markdown |
| `images/` | AI 生成概念圖、本文繪製的動態 SVG、翻譯版示範截圖 |
| `share_post.md` | 分享文 |

## 原始素材

- 英文原文：https://developers.openai.com/blog/building-security-review-into-your-sdlc-with-codex-security
- 官方繁中版（AI 翻譯）：https://developers.openai.com/zh-Hant/blog/building-security-review-into-your-sdlc-with-codex-security

原文與其截圖的權利屬原權利人。

## 查證來源

見導讀文末〈來源清單〉。
