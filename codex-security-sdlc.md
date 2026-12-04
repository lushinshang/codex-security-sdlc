---
title: 代理寫程式很快，安全審查要怎麼跟上
subtitle: 導讀 Vanessa Sauter〈Building security review into your SDLC with Codex Security〉：先把系統的事寫成檔案，再決定看哪裡、多嚴才回報
date: 2026-12-04
og_image_alt: 審查員在輸送帶旁檢查一份份程式變更的概念插畫
language: zh-Hant-TW
sources:
  - type: 文章
    title: "Building security review into your SDLC with Codex Security（Vanessa Sauter，OpenAI Developers，2026-11-23）"
    url: https://developers.openai.com/blog/building-security-review-into-your-sdlc-with-codex-security
  - type: 文章
    title: "使用 Codex Security 將安全審查納入軟體開發生命週期（官方繁中版，AI 翻譯）"
    url: https://developers.openai.com/zh-Hant/blog/building-security-review-into-your-sdlc-with-codex-security
  - type: 其他
    title: "Codex Security Review 官方文件"
    url: https://learn.chatgpt.com/docs/security/security-review
  - type: 其他
    title: "openai/codex-security（CLI 與 GitHub Action）"
    url: https://github.com/openai/codex-security
---

![一條輸送帶不斷送來程式變更，一位審查員拿放大鏡逐份查看的概念插畫](images/hero-16x9.webp)
*概念示意：變更來得比人工審查快。AI 生成概念圖，本文整理。*

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。模型分工與限制見文末〈製作說明〉。

一個轉帳 API 的 pull request 加上了三行檢查：收款帳戶必須屬於登入的使用者，否則回 403。看起來很合理。原文附的審查截圖裡，機器人在這三行下面留言：這段只驗了收款方，**沒有驗扣款來源**。已登入的人可以把別人的帳號填進 `fromAccountId`、自己的填進 `toAccountId`，把對方的全部可用餘額轉走。

![GitHub pull request 上的安全審查留言，指出扣款前沒有驗證來源帳戶（本文翻譯版）](images/shot-github-finding-zh.webp)
*示範用程式碼庫的審查畫面。原介面為英文，本文翻譯。*

這張示範畫面出自 OpenAI 資安部署工程師 Vanessa Sauter 發表在 [OpenAI Developers 部落格](https://developers.openai.com/blog/building-security-review-into-your-sdlc-with-codex-security)的文章（2026 年 11 月 23 日）。文章同時有[官方繁中版](https://developers.openai.com/zh-Hant/blog/building-security-review-into-your-sdlc-with-codex-security)（AI 翻譯）。它談的是：當程式碼由 AI 代理（agent，能自己讀程式、改程式的 AI）大量產生，安全審查怎麼放進開發流程。

## 三十秒版

- Sauter 的出發點：**人工審 PR 的速度，跟不上代理產生與修改程式碼的速度**；應用程式安全得部署同樣速度的代理式流程。
- 四項原則：讓代理拿到系統專屬的脈絡、把審查接進開發流程、刻意設定範圍與回報門檻、讓發現可以查證。
- 脈絡靠檔案：`AGENTS.md`、`SECURITY.md`、威脅模型（threat model）、知識庫各管一件事。
- 工具是 OpenAI 的 Codex Security（其程式開發代理 Codex 的安全審查功能）：GitHub 上的自動審查、桌面版、CLI、GitHub Actions。
- 想照抄範例前，先看後面的「照著做之前」：有幾處和目前的官方文件、發行紀錄不同。

## 為什麼舊的審查節奏撐不住

過去的應用程式安全是配合人的步調排的：實作前審設計、挑風險最高的 pull request 人工看、定期清理漏洞待辦。Sauter 認為代理加快了整個軟體開發生命週期（SDLC，software development life cycle），這套節奏撐不住，安全團隊又需要在提交之前就擋下不安全的程式碼。

![人工審查與代理產出兩條速度不同的管線，變更在審查口堆積的概念插畫](images/fig-pace-16x9.webp)
*概念示意：產出端變快，審查口堆積。AI 生成概念圖，本文歸納。*

Sauter 提了四項原則。第一，代理要懂這個系統的資產、信任邊界（trust boundary，跨過去就不能照單全收的那條線）與安全要求，才有辦法評估一項變更。第二，**回饋要在程式還在改的時候就到開發者手上**，所以審查要接到本機、PR 與 CI（持續整合：推上程式後自動跑建置與檢查的流程），並寫清楚什麼時候觸發。第三，範圍與門檻要跟著變更和風險走：差異掃描、元件評估（用路徑掃描）、整庫掃描用途不同，身分驗證和帳務值得更敏感的設定。第四，**報告要能讓人下判斷**：程式位置、推理、嚴重程度、信心水準、修法，還有看了什麼、排除了什麼、延後了什麼。

## 先把系統的事寫成檔案

文章區分四種容易混在一起的東西。

![AGENTS.md、SECURITY.md、威脅模型與知識庫四種分工的示意圖](images/fig-context-zh.svg)
*四種脈絡檔案的分工。依原文整理，本文繪製。*

| 檔案 | 回答的問題 | 原文舉的內容 |
|---|---|---|
| `AGENTS.md` | 開發時大家（含代理）要遵守什麼 | 共用的工程指示，讓期待一致 |
| `SECURITY.md` | 組織要怎麼評估、怎麼回報 | 必須成立的安全條件、要回報的問題、嚴重程度依據、不在範圍的項目 |
| 威脅模型 | 這個系統實際面對什麼 | 資產、進入點、攻擊者可控的輸入、信任邊界、身分驗證假設、特權操作、高風險元件 |
| 知識庫 | 這次掃描還該參考什麼 | 架構文件、政策、其他威脅模型、運作脈絡 |

`AGENTS.md`、`SECURITY.md` 與威脅模型有重疊，作者認為威脅模型通常只是整體安全政策的一部分，並建議威脅模型獨立提交為 `docs/security/threat-model.md`。範例很短：

```markdown
<!-- docs/security/threat-model.md -->

# Threat Model

The public API accepts untrusted JSON and file uploads.
Requests cross from the internet-facing API into internal billing and
identity services. Attackers are unauthenticated users or compromised
tenant accounts. Protect tenant data, billing mutations, and service credentials.
```
*原文範例。大意：公開 API 收不受信任的 JSON 與上傳檔案；攻擊者是未登入者或被入侵的租戶帳號；要保護租戶資料、帳務異動與服務憑證。*

對照之下，`SECURITY.md` 寫的是判斷標準，例如「跨租戶存取算重大（Critical）、單一租戶內的未授權異動算高（High）」，以及「不可能進正式版建置的開發工具不在範圍內」。本文以下的嚴重程度沿用官方繁中的低、中、高、重大。

知識庫的範例是一份支付服務的脈絡文件，裡面是能拿去對照程式碼的判斷：公開端點經 API 閘道、閘道驗 JWT 的簽章、簽發者與期限，但**租戶授權仍是服務自己的責任**；內部請求用工作負載身分，不能只憑網路位置信任；超過 1,000 英鎊的退款要先有核准紀錄；扣款金額一律由伺服器端的訂單資料計算，用戶端給的數字不可採用。文件最後也列出已知限制，例如 Webhook 重放防護只在單一區域有效。

![支付服務的五道信任邊界：網際網路用戶端到 API 閘道、閘道到支付服務、支付服務到支付業者、支付服務到帳務資料庫、訊息產生端到事件消費端](images/fig-boundary-zh.svg)
*範例支付服務的五道信任邊界。依原文知識庫範例繪製。*

掃描時用 `--knowledge-base` 把它帶進去：

```bash
npx @openai/codex-security scan . \
  --knowledge-base docs/security/payment-service-context.md
```
*原文指令。*

## 自動產生的草稿，要人核對的地方

威脅模型與安全政策都可以請 Codex 起草。原文給的 prompt 是：

```text
Generate a $codex-security:threat-model of this repository that covers entry points and untrusted inputs, sensitive data paths, and privileged actions.
```
*原文 prompt；下方附的模型標籤是 GPT-6.1 Sol · Extra High。*

產生後提交到 `/docs/security`，再到該程式碼庫的 Codex 雲端設定填上路徑。沒有指定的話，Codex 每次安全審查都會重新產生一份。安全政策則用 `$define-security-policy`，原文示範的政策分成身分驗證與授權、交易與帳本完整性、資料保護、輸入與輸出處理四塊，例如「持有有效的帳號或資源 ID，絕不能當作已授權的證明」。

![示範程式碼庫的安全審查設定畫面（本文翻譯版）](images/shot-cloud-settings-zh.webp)
*示範程式碼庫的設定，兩個門檻都選「中」：手動審查的預設本來就是中，自動審查的預設則是高。原介面為英文，本文翻譯。*

Sauter 提醒，**要特別盯程式碼本身證明不了的假設**：有沒有補償性控制（別處另有措施擋住同一風險）、哪些責任是跟別的服務分擔的。文中舉 Backstage（開源的內部開發者入口框架）為例：自動產生的威脅模型可能看到身分驗證外掛和目錄外掛跑在不同主機，就認定兩者隔離；但 [Backstage 自己的威脅模型](https://github.com/backstage/backstage/blob/943687f3db8caebe2a2ec062f0a06b2e5ec531d8/docs/overview/threat-model.md#common-backend-configuration)說，**只要目錄外掛還能存取身分驗證外掛的資料庫，分開部署並不構成安全邊界**。

![兩台分開的主機仍連到同一個資料庫，圍欄因此形同虛設的概念插畫](images/fig-backstage-16x9.webp)
*概念示意：主機分開，資料庫權限仍相通。AI 生成概念圖，本文歸納。*

威脅模型改正之後，原本的架構假設就能當成要求來檢查：看部署設定和授權，確認別的外掛能不能讀寫身分驗證資料。資料庫權限、共用快取或外掛部署位置一變，就重審。進入點、信任邊界、特權操作有變動時，威脅模型也要重看。

寫得清楚的政策能讓漏洞通報更精準。原文引了 Apache Superset（可連資料庫、跑 SQL、做儀表板的開源 BI 工具）[安全政策](https://github.com/apache/superset/blob/master/SECURITY.md#async-execution-and-realtime-notifications)中關於非同步執行的一段，大意是：背景任務只是一個已授權操作的延續，不會另外取得資料存取能力；建立任務前要做和同步路徑一樣的路由層與物件層檢查；當資料列層級安全性、身分模擬或嵌入訪客權杖範圍會影響結果時，工作程序必須用發起者的有效身分執行。有了這條，研究員和代理都能追：誰發起、要什麼資源、排入前驗了什麼、執行時用誰的身分。

## 看哪裡、多嚴才回報

脈絡備好，再來選工具。Sauter 的建議是先選一種流程，拿團隊熟悉的變更試、看結果，等產出的證據用得上再擴大。

在 GitHub Cloud，安全審查和 Code Review 共用同一個設定介面。兩者問的問題不同：Code Review 問「這個改動會不會壞掉產品或造成嚴重工程問題」，例如控制流程錯誤、資料毀損、相容性破壞；Security Review 對同一份差異專門深挖能否繞過身分驗證與授權、跨租戶存取、注入、不安全的解析、敏感資料外洩。

回報門檻有兩個。自動審查預設「高」，只把高與重大貼到 PR；手動要求的審查預設「中」。照示範設定畫面的寫法，手動叫審查是在 PR 裡提及 `@codex security review`。Sauter 的建議是**自動門檻依「團隊能持續調查得完的量」來定**，要針對某個問題追查時，再用手動審查拿更多細節。

> 重點：門檻只決定哪些內容貼到 GitHub，[完整報告留在 Codex](https://learn.chatgpt.com/docs/security/security-review)，PR 上沒有留言不等於沒有發現。

![回報門檻的判斷流程：先看觸發方式，再看路徑是否有覆寫，最後決定是否貼到 PR](images/fig-threshold-zh.svg)
*一個發現會不會貼到 PR。依原文整理，本文繪製。*

門檻還能依路徑覆寫。原文的示範畫面裡，`src/**` 設為低，`.github/workflows/**`、`package.json`、`package-lock.json` 設為中：

![依路徑覆寫回報門檻的示範設定（本文翻譯版）](images/shot-path-overrides-zh.webp)
*示範設定。原介面為英文，本文翻譯。*

原文另外用文字舉了一組 Superset 的假設設定，和上圖無關。作者表示自己會讓整個程式碼庫維持「高」，只調低下列路徑：

| 路徑前綴 | 回報最低嚴重程度 | 要注意的理由 |
|---|---|---|
| `superset/security/` | 低 | 集中式授權、訪客權杖、密碼復原、工作階段失效 |
| `superset/row_level_security/` | 低 | 決定使用者看得到哪些資料列的政策 |
| `superset/sqllab/`、`superset/commands/sql_lab/` | 中 | SQL 執行、查詢授權、結果擷取與匯出 |
| `superset/embedded/` | 中 | 儀表板嵌入其他應用時的安全邊界 |

作者的做法是先列出敏感操作（用支付服務的例子就是租戶授權和帳務異動），和負責團隊一起找出對應路徑，**依「漏掉的後果」決定門檻**。

## 在哪裡跑

互動式審查可以在 Codex 桌面版的「安全性」分頁選「變更」掃描，或在專案裡叫用 `$codex-security:security-diff-scan`。適合的時機是實作細節還在腦中、發現能馬上追的時候。

![桌面版安全工作台的新掃描畫面，選取「變更」（本文翻譯版）](images/shot-changes-scan-zh.webp)
*示範畫面，模型欄為 GPT-5.6 Sol · Extra High。原介面為英文，本文翻譯。*

CLI 用於需要明確指定目標、留下掃描產物或自訂 CI 的情況。

![三種掃描範圍：差異掃描看提議的變更，路徑掃描看選定元件，整庫掃描看全部](images/fig-scope-zh.svg)
*三種範圍各回答不同問題。依原文整理，本文繪製。*

還沒提交的改動，用 `--working-tree`。原文先設三個變數：

```bash
northstar_repo="$(git rev-parse --show-toplevel)"
northstar_kb="$northstar_repo/docs/security"
northstar_results="$(mktemp -d)"
```

```bash
npx @openai/codex-security scan "$northstar_repo" \
  --working-tree \
  --base HEAD \
  --knowledge-base "$northstar_repo/SECURITY.md" \
  --knowledge-base "$northstar_kb" \
  --output-dir "$northstar_results/working-tree"
```
*節錄原文指令。開跑前先確認工作目錄裡只有想評估的改動。*

審分支或 PR 則用 `--diff` 加 `--head`，只評估提議的變更。原文先用 `git merge-base` 算出兩邊的共同祖先，交給 `--diff`；掃 PR 時，base 與 head SHA 要從經過驗證的 GitHub 中繼資料取得，本機要有這兩個版本及歷史。原文列的輸出有 `report.md`、`scan-manifest.json`、`findings.json` 和 `coverage.json`（最後一個見後面的提醒）。

大型的單一程式碼庫（monorepo）有另一個問題：共用套件改了，即使下游服務的檔案沒動，也可能要一起審。原文要求用現有的歸屬與建置中繼資料，把每個元件對到它的相依、使用者與測試，由 CI 決定要檢查哪些。**這張對應表要組織自己維護，裝上 Codex 不會自動生出來**。要評估多個元件就重複 `--path`；`--path` 和 `--diff` 是不同模式，不能併用；改到共用套件又要看下游時，原文的做法是另外對 PR head 的乾淨 checkout 跑一次路徑掃描，兩份結果分開放。

GitHub 上既有的 code scanning（GitHub 的程式碼漏洞掃描功能）警示，也能用 `import github` 匯入、再用 `validate` 在對應的本機程式碼庫評估，原文的指令註解特別寫明匯入內容一律當資料。這個匯入指令的對象只有 code scanning 警示；Dependabot（GitHub 提醒相依套件漏洞的功能）[走另外的指令](https://learn.chatgpt.com/docs/security/cli/reference)，下面的供應鏈一節用技能處理。

## 排進 CI

文中說，這套 CLI 流程也包成了 GitHub Action。下面是每週一次的整庫掃描，節錄步驟部分：

```yaml
on:
  workflow_dispatch:
  schedule:
    - cron: "23 7 * * 1" # Mondays at 07:23 UTC
```
*節錄：觸發條件（手動，或每週一 07:23 UTC）。*

```yaml
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: openai/codex-security@3f61e5150981a5087c32e4395bbaa8ce5ce0c3e3 # action-v0.3.0
        with:
          model: gpt-5.6-sol
          effort: high
        env:
          OPENAI_API_KEY: ${{ secrets.CODEX_SECURITY_API_KEY }}
```
*節錄原文 workflow。完整版還有 `permissions: contents: read`，以及在 Ubuntu 安裝 bubblewrap、載入其 AppArmor 設定檔的步驟。*

原文說這類流程也能搬到 GitLab、Bitbucket、Jenkins；**YAML 本身是 GitHub Actions 語法，換平台要改成呼叫 CLI**，並用該平台的方式設定觸發與憑證。

## 供應鏈：先問碰不碰得到

相依套件這一段，Sauter 展示的是 `$codex-security:triage-finding`：把 Dependabot 回報的漏洞逐一拿回程式碼庫評估，看有沒有路徑碰得到、能不能利用，再列成一張帶理由的清單。

![Dependabot 警示評估結果清單（本文翻譯版）](images/shot-dependabot-zh.webp)
*示範畫面：0 件確認、1 件待檢視、10 件無需處理。右側文字在原截圖即被裁切。原介面為英文，本文翻譯。*

原文拿 Superset 的文件網站工具鏈示範：有一則 [webpack-dev-server 安全公告](https://github.com/webpack/webpack-dev-server/security/advisories/GHSA-f5vj-f2hx-8m93)（CVE-2026-14620，嚴重程度中，5.2.5 以下受影響），追相依怎麼經 Docusaurus 帶進來、實際解析到哪個版本、開發、建置與部署流程哪裡會跑到。受審查的[鎖定檔](https://github.com/apache/superset/blob/2c275ed0a5b5878a1473408e5479b96adcccb6a8/docs/yarn.lock#L15019-L15021)解析到 5.2.6，正是修補版本。

![一則相依套件警示從公告、相依路徑、解析版本到結論的驗證流程](images/fig-triage-zh.svg)
*Superset 案例的驗證順序。依原文整理，本文繪製。*

結論的範圍很小。

> 重點：在這個修訂版，文件網站解析到的版本不受這則公告影響。

關閉警示之前，作者還會把警示列的版本和修訂版跟這份證據核對，並確認實際安裝的套件。

版本變動時也能觸發掃描。原文第二份 workflow 的名稱是相依套件掃描，讀 YAML 可以看到實際行為：PR 動到根目錄的 `package.json` 或 `package-lock.json` 時觸發；遇到來自 fork（別人複製出去的程式碼庫）的 PR，掃描 job 會跳過。它跑的是 `scan .`，也就是 PR head 版本的整個程式碼庫，再加上 `--fail-on-severity high`，所以**和這次版本變更無關的高或重大發現也會讓 job 失敗**。結果上傳步驟不論成敗都會執行，artifact（CI 跑完留下的產出檔）保存 7 天。

```yaml
          "$CODEX_SECURITY_BIN" scan . \
            --auth api-key \
            --output-dir "$SCAN_DIR" \
            --fail-on-severity high \
            --json > "$RUNNER_TEMP/codex-security.json"
```
*節錄原文第二份 workflow 的掃描步驟。*

## 照著做之前：截至 2026 年 12 月 4 日的差異與提醒

以下是本文對照官方文件、發行紀錄與原文範例整理的事項。

- `coverage.json` 要看版本。[npm 0.8.0 發行說明](https://github.com/openai/codex-security/releases/tag/npm-v0.8.0)（10 月 28 日）寫明新掃描不再寫出，範圍資訊改看 `scan-manifest.json`。照原文用不指定版本的 `npx` 會拿到新版；每週 workflow 釘的 action-v0.3.0 內含的則是 [CLI 0.3.0](https://github.com/openai/codex-security/blob/3f61e5150981a5087c32e4395bbaa8ce5ce0c3e3/github-action/runtime/package.json)，早於這項改動。
- PR 差異掃描對工作目錄很嚴格。[CLI 文件](https://github.com/openai/codex-security/blob/main/sdk/typescript/docs/cli.md)要求乾淨、完整、而且就停在 `--head` 版本的 checkout，否則掃描前就拒絕。
- **每週 workflow 預設不因發現漏洞而失敗。** 它釘的 [action-v0.3.0](https://github.com/openai/codex-security/blob/3f61e5150981a5087c32e4395bbaa8ce5ce0c3e3/action.yml) 中，`fail-on-severity` 預設 `none`（掃描器或必要報告處理出錯仍會失敗），`upload-artifacts` 預設 `false`（工作摘要與標註仍會產生），沒設 `max-cost` 就沒有單次費用停損。它只有排程與手動觸發；要擋合併，得讓檢查跑在 PR 上、設門檻，再列為必要檢查。
- GitHub 上的安全審查有方案限制。[官方文件](https://learn.chatgpt.com/docs/security/security-review)寫 ChatGPT Enterprise、Business、Edu、Pro 可用，Plus 不可用，會耗用 Codex 額度或 ChatGPT credits；[另一頁](https://learn.chatgpt.com/docs/third-party/github)標示為 research preview。
- **貼到 PR 的發現，看得到該 PR 的人都看得到。** 同一份官方文件指出發現沿用 PR 的可見性，公開程式碼庫上這就等於公開漏洞描述。
- 本文觀察：套件版本沒鎖。相依套件掃描 workflow 把 actions 釘在 commit SHA，安裝 `@openai/codex-security` 的 `npm install` 卻沒指定版本。
- 示範裡標了兩個不同的模型版本。prompt 下方標 GPT-6.1 Sol，掃描畫面與 workflow 是 GPT-5.6 Sol；後者也是 action-v0.3.0 的 `model` 預設值。原文沒有解釋差別。

## 如果你的團隊要試

以下是本文依原文歸納並加上的建議。

1. 挑一兩個關鍵程式碼庫，先寫 `SECURITY.md` 與威脅模型。支付服務範例可以當樣板，寫的時候讓每一條都能拿去對照程式碼。
2. **起草後找熟系統的人核對跨服務的假設**，特別是資料庫權限、快取、部署位置。
3. 這些檔案決定了審查標準，改它等於改規則，建議納入必要審核人（這是本文建議，原文沒有提）。
4. 先讓結果只供參考。[官方 CI 文件](https://learn.chatgpt.com/docs/security/cli/ci)也建議看過發現、涵蓋範圍、費用與時間之後，再決定哪些結果要擋合併；文件並提醒掃描未完成時可能回報零發現，完整度要另外看。
5. CI 裡只掃描信任的程式碼庫與變更；掃描要用的 API key 只給掃描步驟，與掃描無關的憑證和部署步驟放到別的 job（後者是同一份官方文件的建議）。

## 重點結論

作者認為，代理寫的程式碼愈多，安全團隊愈需要提供文件、設定與審查機制，讓代理能跨整個程式碼庫推理，並在可能提交不安全的程式碼時強制檢查。**起點是少數關鍵程式碼庫**：提交威脅模型與政策，再回頭看 PR 上的審查，判斷代理對企業脈絡和程式碼的推理準不準；有信心之後才擴大。

> 重點：原文沒有提供偵測率或誤報率數字，所以「準不準」得用你自己的程式碼庫回答。

## 製作說明

本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿：Claude Sonnet 5.5 統籌、撰稿與審稿，另用 Gemini（經 agy CLI）與 GPT 系列（經 codex CLI）查核、翻譯截圖與生圖。截圖翻譯版與示意圖非原文所附；程式碼為節錄。未實際安裝或執行 Codex Security。

## 來源清單

- [Building security review into your SDLC with Codex Security](https://developers.openai.com/blog/building-security-review-into-your-sdlc-with-codex-security)：Vanessa Sauter，OpenAI Developers，2026-11-23
- [官方繁中版](https://developers.openai.com/zh-Hant/blog/building-security-review-into-your-sdlc-with-codex-security)：AI 翻譯
- [Codex Security Review 文件](https://learn.chatgpt.com/docs/security/security-review)
- [Codex 與 GitHub 文件](https://learn.chatgpt.com/docs/third-party/github)
- [Codex Security CLI 參考](https://learn.chatgpt.com/docs/security/cli/reference)
- [Codex Security CI/CD 概觀](https://learn.chatgpt.com/docs/security/cli/ci)
- [openai/codex-security CLI 文件](https://github.com/openai/codex-security/blob/main/sdk/typescript/docs/cli.md)
- [npm 0.8.0 發行說明](https://github.com/openai/codex-security/releases/tag/npm-v0.8.0)
- [action-v0.3.0 的 action.yml](https://github.com/openai/codex-security/blob/3f61e5150981a5087c32e4395bbaa8ce5ce0c3e3/action.yml)
- [Backstage 威脅模型](https://github.com/backstage/backstage/blob/943687f3db8caebe2a2ec062f0a06b2e5ec531d8/docs/overview/threat-model.md)
- [Apache Superset SECURITY.md](https://github.com/apache/superset/blob/master/SECURITY.md)
- [Superset docs/yarn.lock](https://github.com/apache/superset/blob/2c275ed0a5b5878a1473408e5479b96adcccb6a8/docs/yarn.lock#L15019-L15021)
- [webpack-dev-server 公告 GHSA-f5vj-f2hx-8m93](https://github.com/webpack/webpack-dev-server/security/advisories/GHSA-f5vj-f2hx-8m93)
