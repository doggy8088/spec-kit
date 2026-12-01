# Decision 0.9.0 發行說明

本頁保留 Decision **0.9.0** 的套件專屬指引，並非第二份現行版本清單。現行型錄中繼資料與原始碼審查指引，請參閱[型錄產生的詳細頁面](../community/workflow-steps/decision.md)。

Decision 由 [Markus Wondrak](https://github.com/markuswondrak) 維護。套件作者中繼資料不能取代維護者歸屬：採 MIT 授權的資訊清單將 `spec-kit-decision-step contributors` 列為套件作者。

Decision 0.9.0 宣告與 Spec Kit `>=0.11.0` 的執行時期相容性；以 `--from` 安裝其[具版本編號的 release 封存檔](https://github.com/markuswondrak/spec-kit-decision-step/releases/download/v0.9.0/decision-0.9.0.zip)需要 Spec Kit `>=1.1.0`。型錄的相容性欄位僅供參考，目前的步驟安裝程式不會強制執行。

此套件使用主機的 PyYAML 與 `specify_cli` 套件。Jev 需要 `TYPESAFE_API_KEY`（或已設定的 `api_key_env`），並需能以 HTTPS 對外連線至已設定的後端端點；行程內 Laya 則需要選用的 `laya[onnx]` 套件。CLI 不會安裝這些相依性。設定、輸出、失敗行為與副作用請參閱[固定版本的說明文件](https://github.com/markuswondrak/spec-kit-decision-step/blob/v0.9.0/README.md)，release 詳細資訊請參閱[changelog](https://github.com/markuswondrak/spec-kit-decision-step/blob/v0.9.0/CHANGELOG.md)。

安裝與使用前，請先檢視確切的套件原始碼。維護者只檢查型錄中繼資料與套件格式，不審查可執行的 Python 程式碼。逐檔的型錄摘要不是封存檔校驗和；載入已安裝的步驟時，其匯入時期 Python 會以你的權限執行。

## 另請參閱

- [社群工作流程步驟目錄](../community/workflow-steps.md)
- [步驟安裝與校驗和指引](cli.md#step-management)
- [步驟套件驗證與執行時期](developing.md#custom-step-packages)
