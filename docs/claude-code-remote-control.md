# 從外部遠端操作公司電腦上的 Claude Code（Remote Control）

適用情境：你的公司桌機正在跑 Claude Code，你人在外面（家裡、出差、手機上），想接手繼續同一個工作階段。

Remote Control 讓 [claude.ai/code](https://claude.ai/code) 或 Claude 手機 App 變成那台機器上 session 的一個「視窗」。**程式碼執行、檔案讀寫、MCP 伺服器、專案設定全部留在公司電腦上**，只有訊息和工具結果經由 Anthropic 伺服器轉送。你的機器不會開任何對外連入的 port，全程只發出對外的 HTTPS 請求。

---

## 最重要的前提：必須事先在那台機器上啟用

> [!IMPORTANT]
> Remote Control 只有在你**主動在那台機器上開啟**時才會建立連線。
> **沒有辦法從外部事後「接上」一個已經在跑、但當初沒有啟用 Remote Control 的 session。**

所以請先做一次[「一勞永逸設定」](#一勞永逸讓每個-session-都自動可遠端)，不要依賴每次記得手動輸入指令。

---

## 快速上手

### 情況 A：你現在碰得到那台電腦

在正在跑的 Claude Code session 裡直接輸入：

```
/remote-control
```

（簡寫 `/rc`。也可以加上名稱：`/remote-control 工地報表系統`）

畫面會立刻顯示一個 session URL 和 QR code，**現有對話歷史會完整帶過去**，不用重新交代背景。接著用下面任一方式連線：

| 裝置 | 做法 |
| --- | --- |
| 手機 | 用 Claude App 掃 QR code；或開 App 點 **Code** 分頁，從 session 列表挑（線上的會顯示電腦圖示 + 綠點） |
| 瀏覽器 | 直接開那個 session URL，或到 [claude.ai/code](https://claude.ai/code) 從列表挑 |

還沒裝手機 App 的話，在 Claude Code 裡輸入 `/mobile` 會顯示下載用的 QR code。

### 情況 B：你完全碰不到那台電腦

那個 session 救不回來，只能改用其他方式：

- **Claude Code on the web**：到 [claude.ai/code](https://claude.ai/code) 開新的雲端 session。缺點是它跑在雲端容器裡，**碰不到公司電腦的本機檔案**，只能操作 GitHub 上的 repo。
- 之後務必補上下面的自動連線設定。

---

## 一勞永逸：讓每個 session 都自動可遠端

任選一種：

**方法一 — 用 `/config`（最簡單）**

在 Claude Code 裡輸入 `/config`，把 **Enable Remote Control for all sessions** 打開。

**方法二 — 改設定檔**

在 `~/.claude/settings.json` 加入：

```json
{
  "remoteControlAtStartup": true
}
```

> [!NOTE]
> 這個設定只在**使用者層級**（`~/.claude/settings.json`）或組織的 managed settings 有效。
> 專案層級的 `.claude/settings.json` 裡寫 `true` 會被忽略（避免有人把設定 commit 進 repo，就替所有開這個專案的人打開遠端連線）；但寫 `false` 會生效，可以針對特定 repo 關閉。

**其他介面的同一個開關**

- Claude 桌面版 App：**Settings → Claude Code → Enable remote control by default**
- VS Code 擴充套件：命令選單 Settings 區的 **Enable Remote Control for all sessions**

自動連線是用你自己的 claude.ai 帳號登入，建立的 session 只會出現在你自己的帳號裡，不會讓其他人有存取權。

---

## 三種啟動模式怎麼選

| 模式 | 指令 | 適合誰 |
| --- | --- | --- |
| 從現有 session 接續 | `/remote-control` | 已經在做事了，臨時要出門 |
| 互動 session + 遠端 | `claude --remote-control`（或 `--rc`） | 一開始就打算兩邊都用；終端機仍可正常打字 |
| 伺服器模式 | `claude remote-control` | 純遠端使用；電腦放辦公室當工作機 |

伺服器模式常用選項：

```bash
# 指定 session 名稱，方便在 claude.ai/code 列表裡辨識
claude remote-control --name "工地報表系統"

# 每個 session 各自獨立的 git worktree，避免同時改到同一份檔案（需要是 git repo）
claude remote-control --spawn worktree

# 只服務一個 session，拒絕其他連線
claude remote-control --spawn session
```

伺服器模式預設最多 32 個同時 session（`--capacity N` 可調），按 **空白鍵** 可切換 QR code 顯示。

---

## 公司桌機長期掛機的注意事項

> [!WARNING]
> **關掉終端機、結束 `claude` 程序、或電腦睡眠 → session 立刻離線。**
> claude.ai 和手機 App 會在程序結束後幾秒內顯示為離線。

建議做法：

1. **跑在 `tmux` 或 `screen` 裡**，這樣 SSH 斷線後 session 依然活著：

   ```bash
   tmux new -s claude
   cd /path/to/project
   claude remote-control --name "工地報表系統"
   # 按 Ctrl+B 再按 D 離開，session 繼續跑
   ```

2. **關閉自動睡眠**，或至少確認睡眠時網路卡不會斷電。
3. **網路短暫斷線不用擔心** —— Claude Code 會自動重連，並把斷線期間的 subagent／workflow 進度暫存下來，連上後補送。
   - 互動 session：會一直重試直到網路恢復，你在本機可以繼續工作。
   - 伺服器模式：大約 10 分鐘後放棄並結束程序，需要重新執行 `claude remote-control`。

### 不小心關掉伺服器後救回 session

停掉 `claude remote-control`（Ctrl+C）後，**約四小時內**可以在同一個目錄下救回：

```bash
claude remote-control                    # 救回這個伺服器服務過的全部 session
claude remote-control --continue         # 只救回伺服器啟動時那一個
claude remote-control --session-id <id>  # 救回指定的某一個
```

`<id>` 就是 session URL 裡 `/code/` 之後、`?` 之前的那一段。（`--continue` / `--session-id` 需要 Claude Code v2.1.200 或更新版本。）

用 `claude --remote-control` 或 `/remote-control` 開的 session，則是用 `claude --continue` / `claude --resume` 把對話接回來。

---

## 手機推播通知

掛機遠端工作時強烈建議開啟，不然你不會知道 Claude 卡在等你批准權限。

1. 手機安裝 Claude App（iOS / Android），用**同一個帳號和組織**登入。
2. 允許系統的通知權限。
3. 在電腦的 Claude Code 裡跑 `/config`，開啟：
   - **Push when actions required** —— 需要你批准工具權限或回答問題時推播（**最實用**）
   - **Push when Claude decides** —— Claude 自己判斷該通知你時推播（例如長時間任務完成）

也可以直接在指令裡要求，例如「測試跑完通知我」。

收不到通知時：

- `/config` 顯示 **No mobile registered** → 打開手機 App 讓它更新推播 token，下次連線就會恢復。
- iOS：檢查「設定 → 通知 → Claude」，專注模式和通知摘要會延遲或抑制推播。
- Android：把 Claude App 排除在電池最佳化之外。

當你正在使用連線中的終端機時，Claude Code 會自動跳過推播，不會重複打擾。

---

## 使用前的檢查清單

| 項目 | 要求 |
| --- | --- |
| 訂閱方案 | Pro、Max、Team、Enterprise。**不支援 API key** |
| 登入方式 | 必須是 `claude auth login` 走 claude.ai 的完整登入 |
| API 端點 | 必須直連 `api.anthropic.com` |
| 工作區信任 | 先在專案目錄下跑過一次 `claude` 並接受信任對話框（**要從專案目錄啟動，不要從家目錄**） |
| 組織開關 | Team／Enterprise **預設關閉**，需要 Owner 開啟 |

> [!IMPORTANT]
> **Team／Enterprise 方案預設是關閉的。**
> 需要組織 Owner 到 [claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code) 把 **Remote Control** 開關打開，全公司才能使用。

以下設定會讓 Remote Control 失效，請先確認沒有設到：

- `ANTHROPIC_API_KEY`、`CLAUDE_CODE_OAUTH_TOKEN`（`claude setup-token` 產生的長期 token 只能發模型請求）
- `ANTHROPIC_BASE_URL` 指向 `api.anthropic.com` 以外的主機（LLM gateway、proxy）
- `CLAUDE_CODE_USE_BEDROCK`、`CLAUDE_CODE_USE_VERTEX`（Amazon Bedrock、Google Cloud Agent Platform、Microsoft Foundry 都不支援）
- `DISABLE_TELEMETRY`、`DO_NOT_TRACK`、`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`、`DISABLE_GROWTHBOOK` —— 這幾個會關掉 Remote Control 判斷可用性所需的 feature flag 查詢
- managed settings 裡的 `disableRemoteControl`

記得也要檢查 `settings.json` 的 `env` 區塊，不是只有 shell 環境變數。

---

## 遠端能做什麼、不能做什麼

**可以：**

- 從終端機、瀏覽器、手機**同時**使用，對話內容和 subagent／workflow 進度會即時同步
- 輸入 `@` 會自動補完**公司電腦上**的專案檔案路徑
- 從手機或瀏覽器傳圖片和檔案（照片 Claude 直接看得到；其他檔案會下載到你的電腦，再以 `@` 檔案參照傳給 Claude）
- 從遠端切換模型和 effort：`/model sonnet`、`/effort high`（用參數形式，不是選單）
- 遠端可用的指令：`/compact`、`/clear`、`/context`、`/usage`、`/recap`、`/rename`、`/mcp`、`/config`、`/autocompact`、`/fast`、`/color`

**不可以：**

- `/plugin`、`/resume` 等只在終端機介面運作的指令，一律只能在本機 CLI 執行
- 一個互動程序同時只能有一個遠端 session（要多個請用伺服器模式）
- 有 Zero Data Retention 等合規要求的組織無法啟用 Remote Control

> [!NOTE]
> Remote Control 連線期間，對話記錄（你的訊息、Claude 的回覆、工具活動）會存在 Anthropic 伺服器上，用來跨裝置同步和斷線重連。執行與檔案存取仍然只在你的機器上。

---

## Remote Control 和 Claude Code on the web 的差別

兩者都用 claude.ai/code 這個介面，差別是**session 跑在哪裡**：

| | Remote Control | Claude Code on the web |
| --- | --- | --- |
| 執行位置 | 你的電腦 | Anthropic 雲端容器 |
| 本機檔案 | 完全可存取 | 無法存取，只能操作 GitHub repo |
| 本機 MCP／工具／設定 | 全部保留 | 需重新設定 |
| 適合 | 接手本機正在做的工作 | 不想在本機準備環境、要動沒 clone 的 repo、或要並行跑多個任務 |

---

## Trusted Devices（Team／Enterprise，Beta）

組織層級的選項，要求成員先驗證裝置才能查看或操作 Remote Control session。開啟後需要同時滿足：

- **已註冊的裝置** —— 每個瀏覽器／手機／桌面 App 各自註冊憑證，只在完整登入後不久才會提供註冊
- **近期登入** —— 登入時間不超過 18 小時，否則需要用 Face ID／Touch ID／Windows Hello／passkey 確認

生物特徵驗證由裝置的作業系統或瀏覽器處理，**Anthropic 不會收到或儲存任何生物特徵資料**，只儲存裝置公開金鑰和名稱、平台、註冊時間等基本資訊。

- 管理員啟用位置：[claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code) 的 **Require trusted devices**
- 成員管理自己的裝置：[claude.ai/settings/account](https://claude.ai/settings/account#trusted-devices) 的 **Trusted devices** 區塊（裝置遺失時從這裡移除）

跑 Claude Code 的那台機器會在 CLI 登入時自動取得憑證，終端機端不需要額外註冊步驟。

---

## 疑難排解

先跑 `claude doctor`，它會指出是哪一項資格檢查沒過。

| 錯誤訊息 | 原因與處理 |
| --- | --- |
| `Remote Control requires a claude.ai subscription` | 沒有用 claude.ai 帳號登入。先 unset `ANTHROPIC_API_KEY`，再跑 `claude auth login` |
| `Remote Control requires a full-scope login token` | 用的是 `claude setup-token` 或 `CLAUDE_CODE_OAUTH_TOKEN` 的長期 token。改跑 `claude auth login` |
| `Remote Control isn't enabled for this account` | 通常是方案變更後快取過期。`claude auth logout` 再 `claude auth login`，並更新 Claude Code 版本 |
| `Remote Control is disabled by your organization's policy` | 訊息提到 `disableRemoteControl` → IT 用 managed settings 停用了；否則是 Owner 還沒在 admin settings 開啟 |
| `Remote Control is only available when using Claude via api.anthropic.com` | 有 Bedrock／Vertex／Foundry 或自訂 `ANTHROPIC_BASE_URL`。訊息會指名是哪一個，unset 後重啟 session |
| `Remote Control requires feature-flag evaluation` | 設了 `DISABLE_TELEMETRY` 等變數。訊息會指名是哪一個，記得也檢查 `settings.json` 的 `env` |
| `Unable to determine your organization for...` | 快取的帳號資訊過期，跑 `claude auth login` |
| `Remote credentials fetch failed` | 用 `claude remote-control --verbose` 看完整錯誤。常見原因：沒登入、防火牆或 proxy 擋掉 443 對外連線 |
| `Couldn't verify Remote Control eligibility` | 連不到 feature flag 服務，通常是離線或 proxy 阻擋。有網路後重試 |

**連線後又斷掉的情況：**

- 顯示被其他裝置接手或已在別處結束 → **先讀原因再重連**。想搶回來才執行 `/remote-control`
- `could not reach the Remote Control server for about 30 minutes` → 執行 `/remote-control` 重連
- VPN 或網路切換造成的 HTTP 403 → Claude Code 會重試最多三分鐘；超過就會斷線，並指出是網路邊緣還是你自己網路上的 proxy／VPN／防火牆
- 伺服器模式下某個 session 崩潰 → 從連線的裝置傳一則訊息即可，不需要重啟伺服器

**檢查連線狀態：** 互動 session 的輸入框下方會有 `/rc active` 指示器（終端機太窄會隱藏）。用方向鍵下選取它按 Enter，或再次執行 `/remote-control`，會開啟含 session URL、QR code 和中斷選項的狀態面板。

---

## 參考資料

- [Continue local sessions from any device with Remote Control](https://code.claude.com/docs/en/remote-control)
- [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)
- [Claude Code settings](https://code.claude.com/docs/en/settings)
- [Environment variables](https://code.claude.com/docs/en/env-vars)
