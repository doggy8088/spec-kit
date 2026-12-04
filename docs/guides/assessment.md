# 構想評估快速入門

在投入解決方案之前，用這套流程判斷一個構想是否值得投資。它同樣適用於軟體構想與非軟體決策。不需要既有的原始碼。

隨附的選用 **assess** 擴充功能提供五個階段：**intake → research → define → shape → decide**。成果是一份有證據支持的 `go`、`needs-clarification` 或 `kill` 決策，而不是實作。

## 安裝設定

[安裝 Spec Kit 並初始化專案](../installation.md)。空專案就已足夠；若構想與既有程式碼相關，也可以使用[既有儲存庫](../how-to/existing-projects.md)。
在已初始化專案根目錄的終端機中，安裝擴充功能：

```bash
specify extension add assess
```

接著在該目錄中啟動你的程式代理。以下範例使用 GitHub Copilot 的預設 skills 模式（`--integration copilot`）。其他代理會使用各自的[命令呼叫語法](../integrations/cli.md#命令呼叫方式)。請在代理的聊天中分別呼叫每個 `/speckit-assess-*` skill，在往下走之前先檢視產出物。這些是代理 skill，不是終端機命令；上面的終端機命令只是安裝擴充功能。

## 1. 記錄構想

```text
/speckit-assess-intake "Let users work offline and sync when they reconnect." slug=offline-mode
```

你也可以提供 URL、工單或程式碼庫指標。代理會把輸入記錄在 `.specify/assessments/offline-mode/intake.md`。slug 是五個階段共用的識別代號。

## 2. 研究證據

```text
/speckit-assess-research slug=offline-mode
```

代理會在 `research.md` 中蒐集支持與反對的證據。請檢視來源與信心等級：沒有出處的假設不是既定事實。這個階段應該挑戰構想，而不只是為它找理由。

## 3. 定義問題

```text
/speckit-assess-define slug=offline-mode
```

代理會寫出 `problem.md`，描述受影響的使用者、問題、目標、非目標、成功指標，以及什麼都不做的代價。

## 4. 塑造可能的解決方案

```text
/speckit-assess-shape slug=offline-mode
```

代理會在 `concept.md` 中比較概念層級的選項、限制、胃納量與取捨。詳細架構、實作任務與原始碼變更刻意不在這套流程的範圍內。

## 5. 做出決策

```text
/speckit-assess-decide slug=offline-mode
```

代理會把評分表、理由與判定記錄在 `decision.md`。

| 判定 | 意義 | 下一步 |
| --- | --- | --- |
| `go` | 問題與證據已足夠，且有推薦的概念 | 決定是否採取行動；可選擇把軟體構想交給 SDD |
| `needs-clarification` | 特定的未知事項仍阻礙站得住腳的決策 | 回答阻礙性的問題，並重新執行 `decision.md` 中指名的階段 |
| `kill` | 這個構想目前不值得追求 | 保留記錄下來的理由；停下來本身就是成功的結果 |

五份產出物都放在 `.specify/assessments/offline-mode/` 下。評估命令都不會修改原始碼。

## 透過重新造訪指名階段來釐清未知事項

若判定為 `needs-clarification`，請閱讀 `decision.md` 中的阻礙性問題與「**重新造訪階段**」項目。提供缺少的事實，並以相同的 slug 重新執行指名的階段。例如，若決策要求更有力的研究證據，請在重新執行時一併提供：

```text
/speckit-assess-research slug=offline-mode
```

該階段會套用慣用的提示詞與證據慣例。互動執行會在覆寫既有產出物之前先詢問；自動化執行則會拒絕覆寫。一旦更新後的產出物能回答阻礙性的問題，請重新執行 `/speckit-assess-decide slug=offline-mode` 以重新評估判定。

## 選用的 SDD 交接

評估是獨立的：它不會自動呼叫 SDD，也不會把自己插入規格流程。若你決定以 `go` 判定來打造一個軟體構想，請視需要先建立專案憲章，再把決策的交接摘要交給規格命令：

```text
/speckit-specify Use the handoff summary in .specify/assessments/offline-mode/decision.md to specify the approved offline-mode concept.
```

接著繼續 [SDD 快速入門](../quickstart.md)。關於各階段的前置條件、slug 規則與證據要求，請見[構想評估命令參考](../reference/agentic-assessment.md)。
