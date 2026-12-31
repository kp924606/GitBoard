# GitBoard

**一眼看懂所有專案的健康與進度。**

分支、PR、CI、Release 與 Agent 協作，一個儀表板全掌握。

![License](https://img.shields.io/badge/license-MIT-green) ![Read-only](https://img.shields.io/badge/mode-read--only-blue) ![No build](https://img.shields.io/badge/setup-zero--build-orange) ![RWD](https://img.shields.io/badge/RWD-mobile%20ready-purple)

> **30 秒體驗**：開啟 `index.html` 即可。**接真資料**：資料來源填唯讀 Token。**模型治理**：選配啟用，沒啟用不冒充 AI。


![GitBoard 營運指揮中心](assets/board-1.svg)





## 動態演示

![GitBoard 動態演示](assets/demo.svg)

### 手機版 — 隨時看全局
![手機版](assets/page-mobile.svg)

### 深色模式 — 夜間值班不刺眼
![深色模式](assets/page-dark.svg)

## 功能頁面一覽


### 營運總覽 — 交付走勢與預測
![營運總覽](assets/page-overview.svg)

### 專案 — 12 個專案健康紅黃綠燈
![專案](assets/page-projects.svg)

### 團隊與 Agent — 誰過載、誰有空、怎麼分
![團隊與 Agent](assets/page-team.svg)

### Pull Request — 總量、成功率、審查等待
![Pull Request](assets/page-pr.svg)

### 分支與版本 — 歷史支線與 Release
![分支與版本](assets/page-branch.svg)

### CI / CD 與 Release — 成敗與一次通過率
![CI / CD 與 Release](assets/page-ci.svg)

### 安全與合規 — 漏洞與風險燈號
![安全與合規](assets/page-security.svg)

### 待處理 — 待決策清單與負責人
![待處理](assets/page-todo.svg)

### 資料來源 — 多來源唯讀接通
![資料來源](assets/page-sources.svg)

### 模型治理 — 多組模型備援與權限
![模型治理](assets/page-model.svg)

### 我的 — 個人待辦與偏好設定
![我的](assets/page-mine.svg)


### 老闆一分鐘決策簡報與即時活動流
![簡報與活動](assets/sub-brief.svg)

### 制式洞察預警 — 風險先知道
![制式洞察預警](assets/sub-insight.svg)

### 調度模擬 — 任務怎麼分最快
![調度模擬](assets/sub-dispatch.svg)

### PR 審查等待 — 卡點在哪一目了然
![審查等待](assets/sub-review.svg)

## 為什麼需要 GitBoard？

專案一多，老闆問「現在到底怎樣？」沒人答得完整：分支卡在哪、PR 等誰審、CI 為何一直失敗、哪個 Agent 過載、哪個專案沒人維護——資訊散在每個倉庫裡。

GitBoard 把全部專案拉到同一塊板上：**大老闆一分鐘看懂全局，主管即時調度，工程師只看自己的待辦。**

## 三種角色，各看所需

| 角色 | 看什麼 | 得到什麼 |
|---|---|---|
| 大老闆 | 全域 KPI、專案紅黃綠燈、風險清單、決策簡報 | 不用開會追進度，風險先知道 |
| 中階主管 | PR 總量/成敗、團隊負載、調度模擬 | 誰過載、誰有空、任務怎麼分最快 |
| 工程師 | 我的 PR、審查等待、待處理 | 今天先做哪件，一目了然 |

## Agent 治理：制式分析打底，模型選配

- **制式分析（預設）**：規則引擎即時算健康度、負載排行、審查等待、CI 失敗原因，數據呈現不誤導。
- **模型治理（選配）**：設置多組語言模型（OpenAI 相容 / Gemini / Claude / Ollama），依序備援、健康檢查、用量成本、權限分級（唯讀 / 建議 / 需核准）。啟用後才有自然語言問答與模型研判，失敗自動降級並如實標示。
- **如實區分**：沒啟用模型就不冒充 AI。這是 GitBoard 的誠信設計。

## 功能

- 多來源：GitHub / GitLab / Gitea / Bitbucket / 本機 Git，來源清單設置、唯讀抓取
- 專案詳情：提交、分支、標籤、工作樹、檔案、語言占比、Release、README（唯讀）
- 支線圖：歷史支線、區間雙把手拖曳縮放
- 統計：年 / 月 / 週 Commit・Merge・Push、PR 成功失敗、CI 成敗
- 圖表標準：圖例切換、每點數值、單一總計同型圖、期間明標、可放大全螢幕、可下載圖片
- 全站連動：專案範圍 / 粒度 / 執行者切換，所有數字同步
- 卡片明細：點 KPI 展開哪幾件、嚴重哪件、誰負責
- RWD：電腦與手機都好讀，單欄全寬不擠壓，動畫絲滑

## 快速開始

瀏覽器直接開 `index.html` 即可體驗（內建模擬數據，代號呈現）。

接真資料：到「資料來源」填倉庫與唯讀 Token，預覽後套用。Token 只留分頁記憶體，不儲存、不寫入倉庫。

## 文件

- [SA 系統分析](docs/SA.md)
- [SD 系統設計](docs/SD.md)


## 架構一圖看懂

![GitBoard 架構](assets/architecture.svg)

## 為什麼不是再開一個 GitHub 分頁？

| 問題 | 原生介面 | GitBoard |
|---|---|---|
| 12 個專案誰最危險？ | 逐個倉庫點開看 | 健康度紅黃綠燈一屏排序 |
| PR 卡在誰手上？ | 逐專案翻清單 | 審查等待排行＋卡點明細 |
| Agent 誰過載？ | 看不到 | 負載圖＋調度模擬即時算 |
| 老闆要一句結論 | 開會追進度 | 一分鐘決策簡報自動播放 |
| 沒接模型會不會假裝 AI？ | — | 制式分析如實標示，啟用模型才問答 |

## 快速開始（30 秒）

1. 下載或 clone 本倉庫
2. 瀏覽器開啟 `index.html`，立即體驗完整儀表板（模擬數據，代號呈現）
3. 接真資料：到「資料來源」填倉庫與唯讀 Token，預覽後套用；Token 只留分頁記憶體
4. 選配：到「模型治理」設置語言模型並啟用，開啟自然語言問答與模型研判

## 設計原則

- **唯讀優先**：只看不改，永不修改倉庫設定
- **如實區分**：制式分析不冒充 AI，模型失敗如實顯示並自動降級
- **圖表標準**：圖例切換、每點數值、單一總計同型圖、期間明標、可放大下載
- **全站連動**：範圍／粒度／執行者一切換，所有數字同步
- **模組化設定驅動**：換來源、換專案只改設定，不改核心

## English Summary

GitBoard is a read-only Git operations dashboard for bosses, managers, and engineers. It unifies branches, pull requests, CI, releases, and agent collaboration across repositories, with rule-based analytics by default and optional multi-model governance. Open `index.html` to try it instantly with simulated data.


## 常見問題

**會修改我的倉庫嗎？** 不會。全站唯讀，Token 只用於讀取，且只留分頁記憶體。

**沒接 AI 模型能用嗎？** 能。制式分析引擎即時算健康度、負載、風險與調度建議；模型治理是選配。

**支援哪些來源？** GitHub、GitLab、Gitea、Bitbucket 與本機 Git，來源清單可設置。

**手機看得到嗎？** 能。RWD 單欄全寬，圖表可放大檢視與下載。

## 路線圖

- [x] 營運指揮中心、決策簡報、洞察預警、調度模擬
- [x] 12 功能頁、全站連動、圖表標準、RWD
- [x] 多來源唯讀接通、模型多組備援治理
- [ ] Webhook 即時事件流
- [ ] 每週老闆週報自動匯出排程
- [ ] 電視牆模式

## 授權

MIT
