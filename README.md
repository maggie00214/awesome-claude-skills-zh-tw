# Awesome Claude Skills 繁體中文版 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 精選 Claude Code Skills 清單 — 繁體中文說明、台灣場景適用、按使用情境分類。

[English](./README_EN.md) | 繁體中文

**什麼是 Claude Skill？**
Skill 是一個可安裝的指令包，讓 Claude Code 學會處理特定類型的任務。每個 skill 是一個含 `SKILL.md` 的資料夾，可選包含腳本與資源。安裝後，Claude 會在適當時機自動呼叫。

**如何安裝 Skill？**
```bash
# 方法一：直接安裝 .skill 檔
/install-skill your-skill.skill

# 方法二：從 GitHub 安裝
/install-skill https://github.com/user/repo
```

---

## 目錄

- [📄 文件處理](#-文件處理)
- [💻 開發工具](#-開發工具)
- [🤖 AI 工作流自動化](#-ai-工作流自動化)
- [🎨 設計與創意](#-設計與創意)
- [📊 資料分析](#-資料分析)
- [🛒 電商與業務](#-電商與業務)
- [📢 行銷與內容](#-行銷與內容)
- [🔒 資安](#-資安)
- [🌏 台灣場景專屬](#-台灣場景專屬)
- [📚 學習資源](#-學習資源)

---

## 📄 文件處理

| Skill | 說明 | 連結 |
|---|---|---|
| **docx** | 建立、編輯、分析 Word 文件，支援追蹤修訂、批注、格式保留 | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/docx) |
| **pdf** | PDF 全功能工具：擷取文字表格、合併分割、填寫表單、OCR | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/pdf) |
| **pptx** | 建立與編輯 PowerPoint，支援版型、模板、自動化投影片生成 | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/pptx) |
| **xlsx** | Excel 試算表操作：公式、格式、資料分析、圖表 | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/xlsx) |
| **epub-converter** | 將 Markdown 文件轉換成專業 EPUB 電子書格式 | [smerchek/claude-epub-skill](https://github.com/smerchek/claude-epub-skill) |
| **legal-docs** | 法律文件分類、版本比對、引用驗證 | [sboghossian/master-claude-for-legal](https://github.com/sboghossian/master-claude-for-legal) |

---

## 💻 開發工具

| Skill | 說明 | 連結 |
|---|---|---|
| **frontend-design** | 產出有設計感的前端介面，避免千篇一律的「AI 風格」 | [anthropics/skills](https://github.com/anthropics/skills/blob/main/skills/frontend-design) |
| **web-artifacts-builder** | 使用 React + Tailwind + shadcn/ui 建立複雜的多元件 HTML 應用 | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder) |
| **mcp-builder** | 引導建立高品質 MCP Server，整合外部 API 或服務 | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) |
| **webapp-testing** | 使用 Playwright 對本地 Web 應用做自動化測試 | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) |
| **skill-creator** | 互動式 Skill 建立工具，含評估與迭代流程 | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/skill-creator) |
| **playwright-skill** | 模型驅動的網頁應用測試與驗證 | [lackeyjb/playwright-skill](https://github.com/lackeyjb/playwright-skill) |
| **d3js-visualization** | 產出 D3.js 圖表與互動資料視覺化 | [chrisvoncsefalvay/claude-d3js-skill](https://github.com/chrisvoncsefalvay/claude-d3js-skill) |
| **aws-skills** | AWS CDK 開發、成本優化、Serverless 架構模式 | [zxkane/aws-skills](https://github.com/zxkane/aws-skills) |
| **ios-simulator** | 與 iOS Simulator 互動進行測試 | [conorluddy/ios-simulator-skill](https://github.com/conorluddy/ios-simulator-skill) |
| **test-driven-development** | TDD 開發流程引導，先測試再實作 | [obra/superpowers](https://github.com/obra/superpowers/tree/main/skills/test-driven-development) |
| **using-git-worktrees** | 建立隔離的 git worktree，智慧選擇分支 | [obra/superpowers](https://github.com/obra/superpowers/blob/main/skills/using-git-worktrees/) |
| **software-architecture** | 實作 Clean Architecture、SOLID、DDD 等設計模式 | [NeoLabHQ/context-engineering-kit](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/plugins/ddd/skills/software-architecture) |
| **expo-skills** | React Native / Expo 應用開發技能包 | [expo/skills](https://github.com/expo/skills) |
| **shadcn-ui** | shadcn/ui 元件庫整合 | [ui.shadcn.com](https://ui.shadcn.com/docs/skills) |

---

## 🤖 AI 工作流自動化

| Skill | 說明 | 連結 |
|---|---|---|
| **n8n-skills** | 讓 AI 理解並操作 n8n 工作流，建立自動化流程 | [haunchen/n8n-skills](https://github.com/haunchen/n8n-skills) |
| **deep-research** | 呼叫 Gemini Deep Research 執行多步驟自主研究 | [sanjay3290/ai-skills](https://github.com/sanjay3290/ai-skills/tree/main/skills/deep-research) |
| **recursive-research** | 遞迴式深度研究，可達博士級跨領域研究深度 | [Anjos2/recursive-research](https://github.com/Anjos2/recursive-research) |
| **subagent-driven-development** | 派發獨立子代理並設置程式碼審查檢查點 | [NeoLabHQ/context-engineering-kit](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/plugins/sadd/skills/subagent-driven-development) |
| **google-workspace-skills** | Gmail、日曆、Docs、Sheets、Slides、Drive 整合 | [sanjay3290/ai-skills](https://github.com/sanjay3290/ai-skills/tree/main/skills) |
| **notebooklm-integration** | 整合 NotebookLM，以來源為基礎回答問題 | [PleasePrompto/notebooklm-skill](https://github.com/PleasePrompto/notebooklm-skill) |
| **tapestry** | 將相關文件相互連結並整合成知識網路 | [michalparkola/tapestry-skills-for-claude-code](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/tapestry) |

---

## 🎨 設計與創意

| Skill | 說明 | 連結 |
|---|---|---|
| **algorithmic-art** | 使用 p5.js 生成演算藝術，支援種子隨機與互動參數 | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/algorithmic-art) |
| **canvas-design** | 以設計哲學生成 PNG/PDF 視覺設計作品 | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/canvas-design) |
| **slack-gif-creator** | 建立符合 Slack 規格的動態 GIF | [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/slack-gif-creator) |
| **demo-gif-maker** | 用 Python + Pillow + imageio 為任何專案產出動態 demo GIF，自動更新 README 並 push 到 GitHub | [maggie00214/demo-gif-maker-skill](https://github.com/maggie00214/demo-gif-maker-skill) ⭐ |
| **swiftui-design** | SwiftUI 前端設計，避免 AI 生成的通用外觀 | [wholiver/swiftui-design-skill](https://github.com/wholiver/swiftui-design-skill) |
| **anydesign** | 分析圖片、URL、Figma 檔案，生成結構化設計系統 | [uxKero/anydesign](https://github.com/uxKero/anydesign) |
| **imagen** | 使用 Google Gemini 圖片生成 API 產出 UI 原型、圖示 | [sanjay3290/ai-skills](https://github.com/sanjay3290/ai-skills/tree/main/skills/imagen) |
| **youtube-transcript** | 擷取 YouTube 影片字幕並摘要 | [michalparkola/tapestry-skills-for-claude-code](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/youtube-transcript) |
| **OrkasVideoStudio** | MIT 授權、本地優先的 TypeScript CLI 與 MCP 工具組，附 Claude Code 技能，透過可編輯的 `plan.json` 時間軸製作與剪輯影片 | [Orkas-AI/Orkas-VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) |

---

## 📊 資料分析

| Skill | 說明 | 連結 |
|---|---|---|
| **csv-data-summarizer** | 分析 CSV 檔案，自動生成洞察與視覺化圖表 | [coffeefuelbump/csv-data-summarizer-claude-skill](https://github.com/coffeefuelbump/csv-data-summarizer-claude-skill) |
| **postgres** | 對 PostgreSQL 資料庫執行安全的唯讀 SQL 查詢 | [sanjay3290/ai-skills](https://github.com/sanjay3290/ai-skills/tree/main/skills/postgres) |
| **root-cause-tracing** | 發生錯誤時追溯至原始觸發點 | [obra/superpowers](https://github.com/obra/superpowers/tree/main/skills/root-cause-tracing) |
| **article-extractor** | 從網頁擷取完整文章正文與元資料 | [michalparkola/tapestry-skills-for-claude-code](https://github.com/michalparkola/tapestry-skills-for-claude-code/tree/main/article-extractor) |

---

## 🛒 電商與業務

> 適合台灣電商賣家、中小企業使用的 skills

| Skill | 說明 | 連結 |
|---|---|---|
| **tailored-resume-generator** | 分析職缺描述，自動生成對應的客製化履歷 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/tailored-resume-generator) |
| **invoice-organizer** | 整理發票與收據，為報稅做準備 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/invoice-organizer) |
| **shopify-automation** | 自動化商品、訂單、客戶、庫存管理（Composio） | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) |
| **lead-research-assistant** | 找出並評估高品質潛在客戶 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/lead-research-assistant) |
| **file-organizer** | 智慧整理檔案與資料夾，找出重複檔案 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/file-organizer) |

---

## 📢 行銷與內容

| Skill | 說明 | 連結 |
|---|---|---|
| **content-research-writer** | 進行研究、加入引用來源、優化標題吸引力 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/content-research-writer) |
| **competitive-ads-extractor** | 從廣告庫擷取並分析競品廣告素材 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/competitive-ads-extractor) |
| **twitter-algorithm-optimizer** | 分析並優化推文，最大化觸及率 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/twitter-algorithm-optimizer) |
| **brand-build-skills** | 59 個 skill 套件，涵蓋品牌、設計、內容、SEO 全生命週期 | [rampstackco/claude-skills](https://github.com/rampstackco/claude-skills) |
| **internal-comms** | 撰寫公司內部通訊與電子報 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/internal-comms) |
| **domain-name-brainstormer** | 生成創意域名並檢查可用性 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/domain-name-brainstormer) |

---

## 🔒 資安

| Skill | 說明 | 連結 |
|---|---|---|
| **trail-of-bits-security** | OWASP Top 10:2025、ASVS 5.0、代理 AI 資安審查清單 | [trailofbits/skills](https://github.com/trailofbits/skills) |
| **ffuf-web-fuzzing** | 整合 ffuf 網頁模糊測試器進行漏洞分析 | [jthack/ffuf_claude_skill](https://github.com/jthack/ffuf_claude_skill) |
| **threat-hunting-with-sigma** | 使用 Sigma 偵測規則進行威脅獵捕 | [jthack/threat-hunting-with-sigma-rules-skill](https://github.com/jthack/threat-hunting-with-sigma-rules-skill) |

---

## 🌏 台灣場景專屬

> 針對台灣工作情境開發或特別適合台灣使用者的 skills

| Skill | 說明 | 連結 |
|---|---|---|
| **demo-gif-maker** | 用程式自動產出動態 demo GIF，解決繁中路徑問題（支援 `C:\...\桌面\` 等含中文路徑）| [maggie00214/demo-gif-maker-skill](https://github.com/maggie00214/demo-gif-maker-skill) ⭐ 本土製作 |
| **n8n-skills** | n8n 工作流操作，適合台灣常用的 LINE Bot、超商 API、蝦皮 webhook 自動化 | [haunchen/n8n-skills](https://github.com/haunchen/n8n-skills) |
| **solo-skills** | 七個雙語（中英）skills，專為獨立開發者與 solopreneur 設計 | [rockscy/solo-skills](https://github.com/rockscy/solo-skills) |

> 💡 **有台灣場景的 skill 想分享？** 歡迎 [開 PR](./CONTRIBUTING.md)！

---

## 📚 學習資源

### 官方資源
- [Claude Skills 官方文件](https://docs.anthropic.com/zh-TW/docs/claude-code/skills-tutorial) — 如何建立第一個 skill
- [anthropics/skills](https://github.com/anthropics/skills) — Anthropic 官方 skill 集合

### 英文 Awesome Lists（參考來源）
- [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) — 最完整的英文版
- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) — 含 78 個 SaaS 整合
- [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — Claude Code 完整資源（36k+ ⭐）
- [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) — 最全面的工具包

### 社群
- [Claude Code Discord](https://discord.gg/anthropic)
- [Reddit r/ClaudeAI](https://reddit.com/r/ClaudeAI)

---

## 貢獻方式

歡迎貢獻！請閱讀 [CONTRIBUTING.md](./CONTRIBUTING.md)。

提交 PR 前請確認：
- [ ] 連結有效，repo 公開可存取
- [ ] 說明為**繁體中文**，清楚描述 skill 的功能
- [ ] 放在正確的分類下
- [ ] 台灣場景 skill 請加入「台灣場景專屬」區塊

---

## 授權

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

本清單以 CC0 公眾領域授權發布。
