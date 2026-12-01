# 社群工作流程

社群工作流程將 Spec Kit 步驟組合成獨立維護、可重複的流程。

> [!NOTE]
> 維護者僅檢查型錄項目的形式與完整性，不檢查工作流程程式碼、指令碼或相依性。收錄不等同於稽核、背書或支援承諾。安裝與使用前，請先檢視原始碼、必要的整合、副作用與審查關卡。

## 可用的工作流程

這個目錄是由[社群工作流程型錄](https://github.com/github/spec-kit/blob/main/workflows/catalog.community.json)依名稱字母順序產生的。詳細頁面會顯示發行版本連結、宣告的需求與原始碼審查指引。整合篩選條件反映作者宣告的替代選項，而非已驗證的相容性；缺少宣告並不代表支援所有整合。儲存庫星星數是在文件建置時擷取的，不代表背書。

[!INCLUDE [Community workflow directory](../_generated/workflow-directory.md)]

這些是社群定義的工作流程，與 Spec Kit 內建的工作流程不同。請檢視啟用的來源與公告的 release：

```bash
specify workflow catalog list
specify workflow search
specify workflow info <id> --versions
```

搜尋使用所有啟用的工作流程型錄。內建社群來源僅供探索：收錄不等同於可透過該來源以 `specify workflow add <id>` 安裝。審查 release 後，請明確安裝其固定 URL，或使用另行設定且信任並允許安裝的型錄。

## 貢獻工作流程

發佈具版本編號的工作流程定義或完整套件，並提交專門編輯 `workflows/catalog.community.json` 的 PR。請附上 release 中繼資料、文件、必要的整合與副作用，以及端對端測試證據，包含適用的關卡與續跑行為。

工作流程定義不使用提交 issue 表單。Workflow Step Type Submission 表單適用於可執行的自訂步驟套件，不適用於工作流程。發佈指南負責型錄項目格式與 release 更新程序。

## 另請參閱

- [工作流程總覽與內建定義](../workflows/overview.md)
- [工作流程管理 CLI](../workflows/cli.md)
- [開發工作流程](../workflows/developing.md)
- [發佈與提交工作流程](../workflows/publishing.md)
- [工作流程型錄](../workflows/catalogs.md)
- [社群工作流程步驟類型](workflow-steps.md)
