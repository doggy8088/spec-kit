# Spec Kit - 2026 年 11 月電子報

本期涵蓋 Spec Kit 在 2026 年 11 月的活動——這個月，專案在十一個版本中從 **v1.2.6 一路推進至 v1.4.5**。舊版 `taskstoissues` 命令退出核心，可選的生命週期整合則持續擴充。工作流程新增專案安裝的篩選器、逐步驟的推理與脈絡設定，以及檢視某次執行背後確切定義的方法。檔案處理與跨平台修正讓這些能力更加可靠。本月的社群主角源自一項請求：讓過時的代理技能更容易被偵測——從提出到發布只花了四天。

| **Spec Kit 核心（2026 年 11 月）** | **社群與內容** | **SDD 生態系** |
| --- | --- | --- |
| 十一個版本，**v1.2.6–v1.4.5**。工作流程新增自訂管道篩選器、逐步驟推理與脈絡設定，以及執行範圍的定義。核心淘汰 `taskstoissues`，改由 GitHub 擴充功能接手。 | Louis Esterhuizen 從 GitHub 議題追蹤一項技能版本中繼資料請求，**四天**內隨 v1.4.2 落地。標籤化的社群型錄從 **185 個擴充功能 ID 成長至 205 個**。 | LogicStar 指出，Spec Kit 的 `converge` 在同工單比較中抓到一個真實缺陷，並在另一項測試中，於 **6 次執行中全數**標出植入的漂移。 |

***

> **邊界開始成形。** 11 月最受矚目的產品決策不是新增某個命令，而是移除一個。隨著 `taskstoissues` 退出核心，將任務發布到 GitHub 成為可選 GitHub 擴充功能的職責。與此同時，工作流程新增了讓它在不同代理與任務間都好用的調節鈕：可重複使用的函式、逐步驟推理與脈絡設定，以及明確的嚴格殼層行為。結果是一套能力更強、重心更明確的工具組——以耐用的 SDD 流程為中心，周圍是團隊可以挑選與治理的元件。這項權衡似曾相識：可組合性越高，需要檢視、釘選與復原的東西就越多。11 月聚焦檔案處理、整合復原與編碼相容性，正是為了讓這道更寬的邊界值得信賴。感謝每一位打造擴充功能、發布工作流程、回報邊界案例與改善共用文件的朋友。

## Spec Kit 專案更新

### 版本總覽

**v1.2.6–v1.4.5** 於 11 月 2 日至 25 日間發布，共十一個版本。本月跨越兩個次要版本邊界：**v1.3.0** 移除已棄用的核心 `taskstoissues` 命令，**v1.4.0** 則帶來專案安裝的工作流程篩選器、以控制代碼為基礎的檔案操作，以及型錄來源一致的 HTTPS 要求。後續版本持續打磨整合行為、預設集處理、工作流程續跑與編碼。版本說明公開於 [GitHub releases 頁面](https://github.com/github/spec-kit/releases)。

| 版本 | 發布日期 | 部分公開亮點 |
| --- | --- | --- |
| [v1.2.6](https://github.com/github/spec-kit/releases/tag/v1.2.6) | 11 月 2 日 | 執行範圍的工作流程定義；可選加入的嚴格殼層執行；Droid `--no-model-invocation` 選項 |
| [v1.3.0](https://github.com/github/spec-kit/releases/tag/v1.3.0) | 11 月 3 日 | 移除核心 `taskstoissues`；新增 Lark LALR 運算式語法與 Copilot `--no-model-invocation` 選項 |
| [v1.3.1](https://github.com/github/spec-kit/releases/tag/v1.3.1) | 11 月 5 日 | 拒絕 `from_json` 中的非 JSON 常數；整併工作流程與套件組文件 |
| [v1.3.2](https://github.com/github/spec-kit/releases/tag/v1.3.2) | 11 月 6 日 | 將 Python 3.15 加入測試與稽核矩陣；解除安裝時重新整理備援整合資訊清單雜湊 |
| [v1.3.3](https://github.com/github/spec-kit/releases/tag/v1.3.3) | 11 月 9 日 | 逐步驟推理與脈絡設定；移除預設集時保留使用者檔案 |
| [v1.4.0](https://github.com/github/spec-kit/releases/tag/v1.4.0) | 11 月 10 日 | 專案安裝的工作流程管道篩選器；以控制代碼為基礎的檔案操作；型錄來源的 HTTPS 要求 |
| [v1.4.1](https://github.com/github/spec-kit/releases/tag/v1.4.1) | 11 月 16 日 | 持續修正 PowerShell 路徑；更多型錄生命週期與治理元件 |
| [v1.4.2](https://github.com/github/spec-kit/releases/tag/v1.4.2) | 11 月 17 日 | 任務欄位約束與漂移分析；已產生技能中的版本來源 |
| [v1.4.3](https://github.com/github/spec-kit/releases/tag/v1.4.3) | 11 月 19 日 | 擴充功能宣告的技能資源；有界的 Markdown 區段取代；內建整合升級未完成時的復原 |
| [v1.4.4](https://github.com/github/spec-kit/releases/tag/v1.4.4) | 11 月 23 日 | 整合升級結束狀態與工作流程續跑修正；更多 UTF-8 與 FileHelper 工作 |
| [v1.4.5](https://github.com/github/spec-kit/releases/tag/v1.4.5) | 11 月 25 日 | 支援 BOM 的擴充功能命令與打包器 JSON 解析；UTF-8 指令碼輸出；切換整合時保留已編輯的技能資源 |

### 更清晰的核心與擴充功能邊界

v1.3.0 版本移除了核心 `/speckit.taskstoissues` 命令，並引導使用者改用 **GitHub 擴充功能**取得相同行為（[版本說明](https://github.com/github/spec-kit/releases/tag/v1.3.0)、[移除 PR](https://github.com/github/spec-kit/pull/5053)）。核心工作流程仍會產生並驗證產物；將任務發布為 GitHub 議題仍維持可選加入。若你依賴舊命令，請參閱[遷移指南](https://github.com/github/spec-kit/blob/v1.4.5/extensions/github/README.md#migrating-from-the-core-taskstoissues-command)，以 `specify extension add github` 安裝擴充功能，並在整合的語法中呼叫替代命令 `speckit.github.taskstoissues`。

擴充功能模型也透過公開的社群型錄獲得更多生命週期支援。11 月的版本新增了 **[GitHub Project Lifecycle Sync](https://github.com/github/spec-kit/pull/5265)**、**[Spec Kit for Azure DevOps](https://github.com/github/spec-kit/pull/5348)**、**[Jira lifecycle](https://github.com/github/spec-kit/pull/5438)** 與 **[Multi-Repo Workspace Orchestration](https://github.com/github/spec-kit/pull/5436)**。這些是社群型錄項目，不是核心功能。[社群擴充功能目錄](https://github.github.io/spec-kit/community/extensions.html)列出可用的元件與說明。

### 工作流程變得更可調校

11 月讓工作流程更能適應不同需求，同時不改變它作為明確、可檢視流程定義的角色。v1.2.6 版本新增 [`specify workflow definition`](https://github.com/github/spec-kit/pull/4912)，可讀取與某次執行相關的定義，並引入[**可選加入的嚴格殼層執行**](https://github.com/github/spec-kit/pull/5181)。v1.3.0 版本以 [**Lark LALR 語法**](https://github.com/github/spec-kit/pull/5171)取代臨時拼湊的運算式解析，v1.3.3 則新增[**逐步驟推理強度與脈絡大小設定**](https://github.com/github/spec-kit/pull/5248)。

v1.4.0 版本新增[**專案安裝的自訂管道篩選器**](https://github.com/github/spec-kit/pull/5303)，供工作流程運算式使用，並[為 Copilot、Codex 與 Claude Code 對映推理強度與脈絡大小](https://github.com/github/spec-kit/pull/5249)。工作流程現在可以只為審查步驟要求更多推理，而不必對每個步驟套用相同設定。

### 檔案安全、復原與跨平台行為

[v1.4.0 版本](https://github.com/github/spec-kit/releases/tag/v1.4.0)將讀取、覆寫與獨佔建立遷移至以控制代碼為基礎的操作，並對型錄來源一致套用 HTTPS 要求。[v1.4.1](https://github.com/github/spec-kit/releases/tag/v1.4.1) 接著改用以控制代碼為基礎的刪除。v1.4.3 新增[內建整合升級或初始化在資訊清單提交前失敗時的復原](https://github.com/github/spec-kit/pull/5402)，[v1.4.4](https://github.com/github/spec-kit/releases/tag/v1.4.4) 則處理整合升級結束狀態與原子寫入的邊界案例。

11 月的數項修正處理了文字格式與真實檔案之間的邊界。版本在指令碼、子行程輸出與 PowerShell 路徑中加入 UTF-8 處理，並為擴充功能命令與打包器 JSON 加入支援 BOM 的解析。[對應的預設集 front matter 修正](https://github.com/github/spec-kit/pull/5568)在 v1.4.5 之後合併。該版本也[在不強制切換整合時保留已編輯的技能資源](https://github.com/github/spec-kit/pull/5495)。

### 型錄、預設集與可重複使用的實務

公開版本說明顯示，本月型錄活動橫跨**擴充功能、預設集、工作流程與套件組**。例子包括 **Azure DevOps 人工把關生命週期擴充功能與套件組**、**Jira 生命週期擴充功能與工作流程**、**OKR Bets 擴充功能與規格區段預設集**、**Spec Review Layout 預設集**、**T-Shirt Sizing Gate** 與 **Spec Status 擴充功能**（[v1.3.3](https://github.com/github/spec-kit/releases/tag/v1.3.3)、[v1.4.0](https://github.com/github/spec-kit/releases/tag/v1.4.0)、[v1.4.1](https://github.com/github/spec-kit/releases/tag/v1.4.1)、[v1.4.2](https://github.com/github/spec-kit/releases/tag/v1.4.2)、[v1.4.3](https://github.com/github/spec-kit/releases/tag/v1.4.3)、[v1.4.4](https://github.com/github/spec-kit/releases/tag/v1.4.4)）。一個 [Jira 生命週期套件組](https://github.com/github/spec-kit/pull/5540)在 11 月最後一個版本之後、11 月 30 日加入。

[社群目錄](https://github.github.io/spec-kit/community/extensions.html)是探索可重複使用的治理、工作流程與生命週期實務的地方。維護者只檢查型錄項目的完整性與格式，不檢查元件程式碼。使用者在安裝或使用第三方元件之前，必須自行審查。

### 文件與開發者體驗

文件工作伴隨功能版本同步進行。11 月包括[擴充功能與預設集的整併指引](https://github.com/github/spec-kit/releases/tag/v1.3.0)、[安裝與設定說明澄清](https://github.com/github/spec-kit/releases/tag/v1.3.2)、[共用的整合與工作流程步驟 API 文件](https://github.com/github/spec-kit/pull/5296)，以及[可搜尋的社群預設集目錄](https://github.com/github/spec-kit/pull/5461)。v1.3.2 版本也將 Python 3.15 加入測試與稽核矩陣；這是指測試矩陣的涵蓋範圍，不是對每個平台或相依套件的全面相容保證。

## 社群與內容

### 從社群請求到發布：技能版本管理

**Louis Esterhuizen**（DEV Community，11 月 17 日）說明為何更新 CLI 不一定代表代理正在使用更新的技能：專案的整合紀錄與磁碟上已有的技能檔案可能不同步。他在 11 月 13 日[提出請求](https://github.com/github/spec-kit/issues/5423)，[v1.4.2 於 11 月 17 日隨即出貨這項變更](https://github.com/github/spec-kit/releases/tag/v1.4.2)。當產生版本已知時，[新產生的技能會記錄它](https://github.com/github/spec-kit/pull/5456)：核心技能記錄 Spec Kit 版本，擴充功能與預設集技能記錄其元件的版本。這讓使用者與 Esterhuizen 的 `skill-check` 這類工具得以辨識過時的核心技能，不必從已安裝的 CLI 版本猜測。[\[dev.to\]](https://dev.to/louis_esterhuizen_8aa8bb8/spec-kit-now-stamps-a-version-on-every-skill-it-generates-heres-why-that-matters-25oe)

### 公開指南與實地報告

11 月的公開指南問了兩個實務問題：流程該跑多少，以及產出該放在哪裡，才能讓其他人使用。

- **ZutCloud**（11 月 6 日）發布跨平台指南，涵蓋 Windows、macOS 與 Linux 上的安裝、指令碼選擇，以及從專案原則到實作的順序。它也區分了適用於範圍明確變更的較短流程，與適用於預計出貨的工作的較完整路徑。[\[zutcloud.com\]](https://zutcloud.com/en/blog/articles/spec-kit-complete-guide-2026-windows-macos-linux/spec-kit-complete-guide-2026-windows-macos-linux.html)
- **Flux**（11 月 21 日）發布在 Linux 上使用 `specify-cli` v1.4.3 的實作教學。作者在測試專案中執行初始化、功能建立指令碼與他們的覆蓋層命令；他們描述了從已安裝技能出發的代理驅動步驟，而非測試完整的代理執行。[\[flux.umin.ai\]](https://flux.umin.ai/blog/github-spec-kit-tutorial)

### 社群型錄數字一覽

以下是公開社群型錄在 v1.2.5 與 v1.4.5 版本標籤時的不同 ID 計數，不是曆月總計。11 月 30 日的 Jira 套件組在第二次快照之後才加入。

| 型錄 | v1.2.5（10 月 28 日） | v1.4.5（11 月 25 日） | 變化 |
| --- | ---: | ---: | ---: |
| 擴充功能 | [185](https://github.com/github/spec-kit/blob/v1.2.5/extensions/catalog.community.json) | [205](https://github.com/github/spec-kit/blob/v1.4.5/extensions/catalog.community.json) | +20 |
| 預設集 | [42](https://github.com/github/spec-kit/blob/v1.2.5/presets/catalog.community.json) | [44](https://github.com/github/spec-kit/blob/v1.4.5/presets/catalog.community.json) | +2 |
| 工作流程 | [2](https://github.com/github/spec-kit/blob/v1.2.5/workflows/catalog.community.json) | [5](https://github.com/github/spec-kit/blob/v1.4.5/workflows/catalog.community.json) | +3 |
| 套件組 | [3](https://github.com/github/spec-kit/blob/v1.2.5/bundles/catalog.community.json) | [5](https://github.com/github/spec-kit/blob/v1.4.5/bundles/catalog.community.json) | +2 |

12 月 4 日時，[公開 Spec Kit 儲存庫](https://github.com/github/spec-kit)約有 **153,800 顆星**與 **13,800 個 fork**。

## SDD 生態系與產業趨勢

### `converge` 抓到了什麼

在 [LogicStar 11 月 5 日的比較](https://logicstar.ai/blog/spec-systems)中，同一功能的所有六個建置都通過 CI。Spec Kit 1.3.0 的 `converge` 抓到一個真實缺陷，並在另一項測試中，於 **6 次執行中全數**偵測到植入的漂移。沒有任何一次執行在進行無關編輯時發現漂移，但當被直接要求比較程式碼與規格時，24 次全數找到。這項研究涵蓋一個程式碼庫與一個主要功能，評分同時採用 AI 輔助與測試。

## 11 月回顧

10 月讓工作流程可以組合。11 月讓團隊對執行內容、執行方式與維持可選的事項有更多掌控。將任務發布移出核心，讓最後這項選擇變得明確：團隊無論是否將任務發布到 GitHub，都能維持相同的規格到任務流程。可靠性修正帶來同樣實務的教訓：切換整合時應保留團隊的編輯，升級失敗時應讓專案可以復原。這些細節，正是讓一套更可設定的工具組成為團隊可以信賴的工具組的原因。
