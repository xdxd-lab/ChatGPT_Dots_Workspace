# Dot#2 交接上傳備份：遠端派工規劃與既有開發成果
日期：2026-12-26（台灣時間）。這是可接續的**交接索引**，不是一項部署、影片重新上傳或產品發版。索引只收錄公開專案；各儲存庫的檔案沒有混放。

## 1. 手機交辦／雲端製作：三段需要分開驗收
2026-12-14～15 的討論提出以 GitHub 作為可追溯的交棒點。以下是一份實驗計畫，**沒有**把 T3、Orca 或直接回呼列為已安裝功能：

1. **派工**：先用一張不影響正式版的測試 Issue，記下唯一任務 ID、輸入、預期交付與驗收條件。在有授權的雲端執行端觀察同一 ID 是否啟動一次。沒有事件接收端時，保留手動啟動，不把整點工作板掃描誤當成即時觸發。
2. **交件並驗收**：由執行端將改動、測試與結果連結放入對應的 PR。驗收端核對 Issue、PR 與執行 ID 相同，並查證測試結果；首輪先不自動合併或發布。
3. **完工通知**：分別記錄 PR 建立時間、接收端取得事件時間與使用者對話收到摘要的時間。看得到 PR、手機收到 T3 自己的通知、以及原 Dot 對話收到通知是三個不同結果。先隔離測一筆、重送同一事件及失效任務，然後才判斷是否需要另加 MCP 直接配對。尚無完整端對端驗收證據。

若比較介面，測的是「手機交辦、雲端執行、原對話結果可追」而非要求個人電腦開機；不必把特定工具或廠商綁成必要條件。此文件沒有寫入實際帳號、端點或設定值。

## 2. Teamwork 兩集影片不可混稱
- 第一集：`Teamwork-2K.mp4` **確有已登錄的 SHA-256**：`ab46472b552cd931be68a650097ebe16db90ef11473d77de5fcd03e84469ad53`。依[保存與還原說明](https://github.com/xdxd-lab/teamwork_agent_swarm_architecture/blob/2d32fbab5e171ad1552cbfeadb424804c15f83cfe5fa6cf4950b72d0c7941b96/docs/ARCHIVE.md)，此第一集原配音成片是私人保存，不是公開 Release 的下載檔。本輪核對的是[指紋與檔名清單](https://github.com/xdxd-lab/teamwork_agent_swarm_architecture/blob/2d32fbab5e171ad1552cbfeadb424804c15f83cfe5fa6cf4950b72d0c7941b96/docs/Media-SHA256SUMS)，不是重新取得成片驗證；[公開來源、字幕、模型與劇本](https://github.com/xdxd-lab/teamwork_agent_swarm_architecture/tree/2d32fbab5e171ad1552cbfeadb424804c15f83cfe5fa6cf4950b72d0c7941b96/films/Episode-01)仍在。
- 第二集：[episode-02-v1.0 已發布](https://github.com/xdxd-lab/teamwork_agent_swarm_architecture/releases/tag/episode-02-v1.0)。[Teamwork-02-2K.mp4](https://github.com/xdxd-lab/teamwork_agent_swarm_architecture/releases/download/episode-02-v1.0/Teamwork-02-2K.mp4) 406,315,774 bytes，清單列 SHA-256 `fb21b1a7b93fa922f686a08488771eed29df3fd3be9e3b37314c0808355e27e0`；1080p 為 `Teamwork-02.mp4`。發行附件存在與大小已從 GitHub 確認，本輪未宣稱重新下載校驗。

## 3. 容易被舊筆記遮蔽的已上傳進度
| 公開專案基準 | 已有的成果 | 接力須區分 |
|---|---|---|
| [multi_touch_kit](https://github.com/xdxd-lab/multi_touch_kit/tree/eab4a50a94fb35e31ddd7db97b015c27cdb45501) | 12/26 20:22 台灣時間，[PR #28](https://github.com/xdxd-lab/multi_touch_kit/pull/28) 已合併，內含 App Sandbox、區網接收文件與驗收邊界；PR 報告 205 項測試。 | 同機以模擬資料走 LAN 位址並非兩台設備互通；沙箱內實體面板輸入、跨裝置與 WebSocket LAN 仍未完成驗證。 |
| [SayItLocally](https://github.com/xdxd-lab/SayItLocally/tree/0b1b42f28d6baeff2f250d340d778f6e03037c53) | 12/25 [PR #53](https://github.com/xdxd-lab/SayItLocally/pull/53) 已合併到預設的 `hardening/local-only`，程式優先嘗試保存未提交的歷史文字再退出。 | PR 記錄單元測試，不代表已在桌面逐項實測退出、輸入法、聲音及輔助使用。 |
| [msu2-mini-studio](https://github.com/xdxd-lab/msu2-mini-studio/tree/5f0ba4dbba36da403335372812bac4cbe84800fe) | [PR #28](https://github.com/xdxd-lab/msu2-mini-studio/pull/28) 已整理 USB、板型及素材 Flash 的實機驗收前提。 | 文件合併不代表硬體全套驗收。 |
| [LabVIEW 2025Q3 MCP](https://github.com/xdxd-lab/Codex_Cloud_LabVIEW_2025Q3_MCP/tree/22c5ae68b0f5c801e05af332b492e60aad72da2e)、[LabVIEW 2017](https://github.com/xdxd-lab/Codex_Cloud_LabVIEW_2017/tree/fb3442fa697d0b183fddd3ceea6718a8e9fd7f26) | 各自保有環境建置／應用啟動紀錄。 | 有雲端設定文件、測試程序或退出碼，與在指定年代的編輯器內實際開啟並驗收，不是同一層證據。 |
| [Astra Develop Studio](https://github.com/xdxd-lab/astra_develop_studio/tree/8c71eca26f76d49868e5bb2602859e26ab5cb865) | 主分支已更新 `game_studio` 目錄與導覽；資產交件和本專案源碼是不同資料。 | 已在資產庫交件的原檔不重複塞入此索引。 |

**備份界線**：原本已有的 PR、Release 成果只指向固定版本；這份補件保存的是原對話裡的開發交棒／驗證規劃及跨時段追索路徑，不外傳聊天室逐字稿、診斷畫面、私用母檔、第三方套件、證據包或權限資訊。
