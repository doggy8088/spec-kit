<link rel="stylesheet" href="assets/cheat-sheet.css">

<div class="cheat-sheet">

# Spec Kit 速查表

使用 **終端機** 進行設定，並在 **代理的聊天室** 中執行流程步驟。範例採用 GitHub Copilot 的預設技能模式；[其他代理使用不同的語法](integrations/cli.md#命令呼叫方式)。

<p class="cheat-sheet-print-note">列印本頁，即可取得一頁橫式參考資料。</p>

<div class="cheat-sheet-grid">

<div class="cheat-sheet-column">

## 開始使用 · 終端機

```bash
uv tool install specify-cli
specify init app --integration copilot
cd app
specify check
```

若是既有儲存庫，請先儲存一份可供檢閱的基準，再執行 `specify init --here --force --integration copilot`。`--force` 可能會取代衝突的受管檔案。請參閱[安裝](installation.md)。

## 關鍵產出物

- `.specify/memory/constitution.md` — 專案原則。
- `specs/<feature>/spec.md` — 要建立什麼、為什麼建立。
- `specs/<feature>/plan.md` — 技術設計。
- `specs/<feature>/tasks.md` — 依序排列的工作與進度。
- `specs/<feature>/checklists/` — 需求品質檢核。
- `.specify/feature.json` — 目前的功能；僅切換 Git 分支並不會改變它。

## 常用 CLI 命令

`specify --help` · `specify version`

`specify extension search`

`specify workflow list`

請參閱 [CLI 參考](overview/core.md)與[自訂指南](how-to/customization.md)。

</div>

<div class="cheat-sheet-column">

## 建立功能 · 代理聊天室

每個專案設定一次憲章，然後依序執行每個技能並檢閱結果。

| 技能 | 用途 |
| --- | --- |
| `/speckit-constitution` | 建立專案原則。 |
| `/speckit-specify` | 定義 **要建立什麼** 與 **為什麼建立**。 |
| `/speckit-clarify`* | 釐清含糊之處。 |
| `/speckit-plan` | 設計 **如何實作** 並選擇技術堆疊。 |
| `/speckit-checklist`* | 建立需求品質檢核清單。 |
| `/speckit-tasks` | 產出依相依性排序的任務。 |
| `/speckit-analyze`* | 檢查產出物是否不一致；唯讀。 |
| `/speckit-implement` | 執行任務。 |
| `/speckit-converge` | 找出缺口並補上剩餘任務。 |

\* 選用的品質閘門。自訂檢核清單請自行檢閱與勾選。

若收斂後新增了任務，請重複 **實作 → 收斂**，直到收斂為止。請參閱 [SDD 快速入門](quickstart.md)與[命令參考](reference/agentic-sdd.md)。

</div>

<div class="cheat-sheet-column">

## [修正錯誤](guides/bugfix.md) · 選用

終端機：`specify extension add bug`

在代理聊天室中，每個步驟使用相同的 slug：

```text
/speckit-bug-assess "symptom" slug=login
/speckit-bug-fix slug=login
/speckit-bug-test slug=login
```

找出原因、修正問題，再驗證原始症狀。

## [評估構想](guides/assessment.md) · 選用

終端機：`specify extension add assess`

在代理聊天室中，每個步驟使用相同的 slug：

```text
/speckit-assess-intake "idea" slug=offline
/speckit-assess-research slug=offline
/speckit-assess-define slug=offline
/speckit-assess-shape slug=offline
/speckit-assess-decide slug=offline
```

結果是 `go`、`needs-clarification` 或 `kill`，而不是一份實作。

</div>
</div>
</div>
