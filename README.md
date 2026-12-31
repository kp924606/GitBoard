# GitBoard

**一眼看懂所有專案的健康與進度。**

分支、PR、CI、Release 與 Agent 協作，一個儀表板全掌握。

![GitBoard 營運指揮中心](assets/board-1.svg)

![GitBoard 指揮總覽](assets/board-3.svg)

![GitBoard KPI 與制式分析](assets/board-2.svg)


## 功能頁面一覽

### 營運指揮中心 — 大老闆一分鐘看懂全局
![營運指揮中心](assets/page-command.svg)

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

## 授權

MIT
