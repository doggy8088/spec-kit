# 社群工作流程步驟類型

自訂步驟套件可加入可執行的 Python `type:` 實作，擴充 Spec Kit 的內建工作流程步驟類型。它們不同於[工作流程定義](workflows.md)，後者把步驟組合成流程。

> [!NOTE]
> 維護者會驗證提交中繼資料與套件格式；他們不審查、稽核、背書或支援提交的 Python 程式碼。安裝前，請務必審查確切的 release、相依性與副作用。安裝時會複製並驗證檔案，不會匯入 Python，但後續的 `specify workflow add`、`update`、`run` 與 `resume` 會載入已安裝的步驟套件，並以使用者的權限執行匯入時期程式碼，甚至在檢查工作流程更新或執行特定自訂步驟之前。

## 可用的步驟類型

此目錄由
[`workflows/step-catalog.community.json`](https://github.com/github/spec-kit/blob/main/workflows/step-catalog.community.json)
依名稱字母順序產生。詳細頁面會顯示目前的型錄 release、來源與套件檔案連結、提供的每檔校驗和，以及審查指引。缺少的中繼資料會明確標示；宣告的 Spec Kit 相容性僅供參考，安裝程式不會強制執行。儲存庫星數於文件建置時擷取，不代表背書。

[!INCLUDE [Community workflow step directory](../_generated/workflow-step-directory.md)]

檢查目前有效的步驟型錄來源與公告的 release：

```bash
specify workflow step catalog list
specify workflow step search
specify workflow step info <id> --versions
```

內建社群來源僅供探索。列出項目並不代表可以透過該來源以 `specify workflow step add <id>` 安裝。在使用另行審查過、允許安裝的型錄，或經過明確審查的封存檔或本機套件之前，請先檢視目前有效的來源與確切的套件。每檔型錄摘要無法驗證 release 封存檔；請遵循[安裝前校驗和指引](../workflow-steps/cli.md#install-from-an-archive-url)。

## 貢獻步驟類型

請使用
[Workflow Step Type Submission](https://github.com/github/spec-kit/issues/new?template=workflow_step_submission.yml)
issue 表單，適用於新項目、版本更新與中繼資料修正。開啟表單只會套用 `triage-must-have` 判定。維護者在分流時套用 `workflow-step-submission`，以啟動自動化中繼資料驗證。驗證成功後，會提出草稿型錄 PR。自動化流程不會安裝、匯入、執行或審查提交的 Python 程式碼。

套件與提交合約、release 固定、每檔摘要、作者證據與驗證結果，皆由[發佈指南](../workflow-steps/publishing.md)負責。請勿另外維護第二份 Markdown 清單。

## 另請參閱

- [步驟總覽](../workflow-steps/overview.md)
- [步驟安裝 CLI](../workflow-steps/cli.md)
- [步驟型錄、release 與信任](../workflow-steps/catalogs.md)
- [開發自訂套件](../workflow-steps/developing.md)
- [發佈與提交步驟類型](../workflow-steps/publishing.md)
- [Decision 0.9.0 相容性與相依性說明](../workflow-steps/decision.md)
- [社群工作流程定義](workflows.md)
