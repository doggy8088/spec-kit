# 環境變數

本參考文件涵蓋 Specify CLI、其整合與工作流程，以及隨附的功能輔助程式所使用的環境變數。另列出常見的系統變數；Python、相依性與外部工具可能支援更多變數。

請在執行 Specify，或啟動會執行其輔助程式的代理之前，先設定變數。例如，若要從 monorepo 根目錄選取既有專案：

```bash
export SPECIFY_INIT_DIR=apps/web
specify extension list
```

```powershell
$env:SPECIFY_INIT_DIR = "apps/web"
specify extension list
```

## 專案與功能脈絡

| 變數 | 效果 |
| --- | --- |
| `SPECKIT_INTEGRATION_DEFAULT` | 變更省略 `--integration` 時 `specify init` 的預設整合，包含互動式提示的預設值。內建預設值為 `copilot`；無法辨識的鍵會產生警告並退回 `copilot`。明確指定 `--integration` 時優先採用。 |
| `SPECIFY_INIT_DIR` | 為專案範圍的 CLI 命令與核心輔助程式選取既有專案根目錄。相對路徑以目前目錄為基準解析。目錄必須存在且包含 `.specify/`；無效的值會造成錯誤，而非退回。`specify init` 會改用其明確指定的目標。 |
| `SPECIFY_FEATURE_DIRECTORY` | 覆寫功能輔助程式使用的啟用中功能目錄，取代 `.specify/feature.json`。相對路徑以專案根目錄為基準解析；允許絕對路徑與專案外的路徑。除非設定 `SPECIFY_FEATURE_NO_PERSIST`，輔助程式可能會保存此選擇。 |
| `SPECIFY_FEATURE` | 覆寫核心輔助程式回報的功能標籤。它不會選取功能目錄；請改用 `SPECIFY_FEATURE_DIRECTORY` 或 `.specify/feature.json`。 |
| `SPECIFY_FEATURE_NO_PERSIST` | 設為 `1` 或 `true` 可防止核心輔助程式寫入 `.specify/feature.json`。當多個代理在同一個 checkout 中選取不同的功能目錄時很有用。 |
| `GIT_BRANCH_NAME` | 搭配選用的 Git 擴充功能時，選取確切的功能分支名稱，而非自動產生。值最多為 244 個 UTF-8 位元組。 |

請參閱[核心命令](overview/core.md#環境變數)以了解功能解析細節，並參閱[在 monorepo 中工作](how-to/monorepo.md)了解專案選取方式。

## 型錄選擇

以下每個變數會以指定的 URL 取代其元件類型的整個啟用中型錄堆疊。產生的來源允許安裝，因此請只使用你信任的型錄，並在安裝元件前先審查。取消設定變數即可恢復正常的專案、使用者與內建型錄解析。套件組型錄沒有對應的環境覆寫。

| 變數 | 元件類型 |
| --- | --- |
| `SPECKIT_INTEGRATION_CATALOG_URL` | [整合](integrations/catalog.md) |
| `SPECKIT_CATALOG_URL` | [擴充功能](extensions/catalogs.md) |
| `SPECKIT_PRESET_CATALOG_URL` | [預設集](presets/catalogs.md) |
| `SPECKIT_WORKFLOW_CATALOG_URL` | [工作流程](workflows/catalogs.md) |
| `SPECKIT_STEP_CATALOG_URL` | [工作流程步驟類型](workflow-steps/catalogs.md) |

請參閱[型錄](overview/catalogs.md)了解優先順序與信任政策。

## 整合分派

名稱中含有 `<KEY>` 者，請將整合鍵轉為大寫並將連字號換成底線。例如，`kiro-cli` 會變成 `KIRO_CLI`。

| 變數 | 效果 |
| --- | --- |
| `SPECKIT_INTEGRATION_<KEY>_EXECUTABLE` | 覆寫用來將支援的工作流程步驟分派給整合的可執行檔。 |
| `SPECKIT_INTEGRATION_<KEY>_EXTRA_ARGS` | 為支援的整合 CLI 提供額外引數。值使用 POSIX shell 引號規則；引數位置與優先順序可能因整合而異。 |
| `SPECKIT_COPILOT_ALLOW_ALL_TOOLS` | Copilot 工作流程分派預設會加上 `--yolo`。將此變數設為 `0` 可防止自動加上該旗標；任何其他值都會啟用它。 |
| `SPECKIT_ALLOW_ALL_TOOLS` | `SPECKIT_COPILOT_ALLOW_ALL_TOOLS` 已棄用的備援值，僅在後者未設定時使用。 |
| `SPECKIT_INTEGRATION_AGY_ALLOW_ALL_TOOLS`, `SPECKIT_AGY_ALLOW_ALL_TOOLS` | Antigravity 分派預設不會自動核准工具。將任一變數設為 `1`、`true`、`yes` 或 `on` 即可加上 `--dangerously-skip-permissions`。值不區分大小寫；所列變數中第一個非空值優先。 |

自動核准可在未經互動式確認的情況下授權工具動作。請參閱[工作流程 CLI 分派](integrations/cli.md#工作流程-cli-分派)、[Copilot 指南](integrations/copilot.md#執行階段事件與工作流程權限)以及 [Antigravity 指南](integrations/agy.md#無頭模式權限)。

## 工作流程執行

| 變數 | 效果 |
| --- | --- |
| `SPECKIT_WORKFLOW_RUN_ID` | 覆寫新工作流程執行所產生的 ID。必須以 ASCII 字母或數字開頭，且只能包含 ASCII 字母、數字、連字號與底線。請使用唯一的 ID：以相同 ID 啟動另一場執行會覆寫已儲存的執行狀態與定義。 |
| `SPECKIT_WORKFLOW_DIR` | 由 Specify 在 shell 步驟中設定為已解析的工作流程來源目錄。這是輸出值，而非覆寫值；屬於保留變數，工作流程沒有來源路徑時會省略。 |

shell 步驟會繼承環境，其 `env` 繫結會套用到子行程。請參閱 [Shell 步驟環境變數](workflow-steps/types.md#shell-步驟環境變數)。

## 身分驗證與擴充功能設定

Specify 的 HTTP 身分驗證預設關閉，需主動啟用。在 `~/.specify/auth.json` 中，`token_env` 欄位會指定存放權杖的變數名稱，例如 `GH_TOKEN`、`GITHUB_TOKEN` 或 `AZURE_DEVOPS_PAT`。Azure AD 項目使用 `client_secret_env` 指定存放用戶端密鑰的變數名稱。僅設定權杖變數並不會設定 Specify 的 HTTP 身分驗證；請依[身分驗證](reference/authentication.md)所述設定對應的主機與提供者。

使用 `ConfigManager` 的擴充功能可以讀取名為 `SPECKIT_<EXTENSION>_<KEY>` 的變數。擴充功能 ID 會轉為大寫並將連字號換成底線，之後以底線分隔的各部分會組成巢狀設定鍵。例如，`SPECKIT_JIRA_PROJECT_KEY` 會設定 `project.key`。這些值會覆寫其他設定層，且仍為字串。請參閱[擴充功能設定參考](extensions/api.md#環境變數模式)。

## 輔助程式、安裝與常見系統變數

| 變數 | 效果 |
| --- | --- |
| `SPECKIT_PYTHON_EXECUTABLE` | 為核心輔助程式選取 Python 直譯器，包含預設集範本解析與 Unicode 功能名稱處理。預設集資訊清單請使用搭配 PyYAML 的 Python 3；覆寫值無法使用或不適用時，輔助程式可以退回另一個直譯器。 |
| `SPECKIT_PYTHON` | 上述核心輔助程式覆寫值已棄用的備援值。選用 agent-context 擴充功能中的 Bash 與 PowerShell 輔助程式仍會直接讀取此名稱。 |
| `SPECIFY_UPGRADE_TIMEOUT_SECS` | 為 `specify self upgrade` 安裝程式子行程設定以秒為單位的正數有限逾時。預設為無逾時；無效的值會產生警告並被忽略。 |
| `UV_TOOL_DIR`, `PIPX_HOME`, `XDG_DATA_HOME`, `APPDATA`, `LOCALAPPDATA` | 會影響自我升級期間對已搬移或平台專屬的 uv 與 pipx 安裝的偵測。安裝程式也可能使用這些變數；請參閱[升級指南](upgrade.md)。 |
| `PATH` | 會影響代理 CLI、Git、Python 與安裝程式可執行檔的探索。 |
| `HOME`, `USERPROFILE` | 會依平台的 Python 家目錄規則，影響使用者層級設定（如 `~/.specify/auth.json` 與型錄檔案）所使用的家目錄。 |
| `TMPDIR`, `TEMP`, `TMP` | 可為未指定其他目錄的操作選取 Python 的預設暫存目錄。 |
| `LC_ALL`, `LC_CTYPE`, `LANG` | 會影響 Bash 功能輔助程式的語系選擇。非空的 `LC_ALL` 會被強制採用，若它不是可用的 UTF-8 語系，可能導致 Unicode 功能名稱失敗。請參閱[命名功能](overview/core.md#使用輔助指令碼命名功能)。 |
| `USER`, `USERNAME` | 在 Git 未設定使用者名稱或電子郵件時，為 Git 擴充功能分支範本提供作者備援值。Bash 使用 `USER`；Python 與 PowerShell 輔助程式也會使用 `USERNAME`。 |
| `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` | 為 Python 的 HTTP 用戶端設定 Proxy 與 Proxy 例外；小寫形式也受支援。 |
| `SSL_CERT_FILE`, `SSL_CERT_DIR` | 可能影響 Python/OpenSSL 的預設憑證信任位置，依平台而定。 |
| `NO_COLOR`, `FORCE_COLOR` | 控制 Rich 渲染的色彩：`NO_COLOR` 會停用色彩，`FORCE_COLOR` 則可在輸出不是終端機時啟用色彩。 |

大多數子行程都會繼承環境。自我升級安裝程式是例外：Specify 會從其環境中移除 GitHub 憑證形式的變數。
