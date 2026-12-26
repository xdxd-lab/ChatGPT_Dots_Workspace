# Dot#2 交接備份索引 — 2026-12-26 晚間（UTC+8）

此索引只列各開發專案的公開 GitHub 固定成果與待辦。各專案原檔留在自己的儲存庫；沒有改動正式遊戲、主線、工作板或既有素材版本。沒有將私人的對話、裝置或帳號資料、第三方受保護內容或憑證放進公開儲存庫。

## 十字對衝（優先）
- [v6-76 正式基準](https://github.com/xdxd-lab/battle_craft/tree/a409d44f623527cd03daec7b0489be03a986a64f)，遊玩入口 [v6-76](https://xdxd-lab.github.io/battle_craft/dev02-four-seats/battle_craft-v6-76.html?release=676)。
- [原研究總清冊與分片](https://github.com/xdxd-lab/battle_craft/blob/c8c88b334373a786c7798cb3c781c0afc1739487/research/archive-20261225/MANIFEST.json) 267 個原文件、560 個分片、837,888,453 bytes；晚間新增日期里程碑/待辦、兩個 F77 verifier 邊界 JSON、HUD 投影 CSV、F77 與 HUD 可重跑腳本和實際輸出。兩腳本均已實際執行退出 0，預期拒絕不視為測試失敗。
- [晚間交接與後續研究優先序](https://github.com/xdxd-lab/battle_craft/blob/c8c88b334373a786c7798cb3c781c0afc1739487/research/archive-20261225/archives/astra-followup/RESEARCH-HANDOFF-2026-12-26.md)；[實際重跑](https://github.com/xdxd-lab/battle_craft/blob/c8c88b334373a786c7798cb3c781c0afc1739487/research/archive-20261225/archives/astra-followup/verify-two-fixtures-results.txt)。
- 研究分支 `research/20261225-complete-archive`，使用同一提交中的 MANIFEST.json 和 restore_archives.py 恢復分片。不必下載整個 archive 才恢復一份檔案。
- 另有[早期研究附件補漏索引](https://github.com/xdxd-lab/battle_craft/blob/81437d9d636b431a5434c5221aed7f1df08d90e5/research/handoff/dot2-20261226-library-delta/README.md)：44/44 獨立原件（17 ZIP、25 PNG、1 CSV、1 MD），44,384,563 bytes，固定樹大小及 Git blob 44/44 核對一致。61 份原件已逐位元驗證在既有研究 ZIP，另 20 份已在本次 delta ZIP 中保存；避免重複寫入。兩個研究分支合計 311 個獨立清單項目，882,273,016 bytes（約 882 MB），不含 ZIP 內成員的重複計數。原局重播與未去識別私人資料不公開。

## 其他開發專案
| 專案 | 備份固定版本 | 補充 |
|---|---|---|
| 3D_Assets | [交接目錄](https://github.com/xdxd-lab/3D_Assets/tree/3ee7b8be6b5dc0678b31383bac02e22f3b783711ba026e8b4590f4ff0f95d575/docs/handoff/dot2-20261226) | 120 張 L2D 及跨專案素材工作單全數完成；原成品在主分支。四角色各 24 部件索引；眼周適配為額外研究，不是缺件。新增 [41 個前版原始工程/QA 檔](https://github.com/xdxd-lab/3D_Assets/tree/3ee7b8be6b5dc0678b31383bac02e22f3b783711ba026e8b4590f4ff0f95d575/docs/handoff/dot2-20261226/workshop-delta)（6,187,247 bytes），與已交件成品分離；41/41 已從 GitHub 重新下載驗證 SHA-256。 |
| 萌獸鬥技場 | [交接目錄](https://github.com/xdxd-lab/beast_fighter/tree/85cc80e457b09561c445f5d062c529f52de3efa2/docs/handoff/dot-2-20261226) | Godot 4.8 兩組視覺試驗、Blender、測試；新增熊貓七掌六個實際引擎測例（單次攻擊判定）。 |
| 萌獸無損運鏡母帶 | [REV02 復原與 SHA-256](https://github.com/xdxd-lab/beast_fighter/blob/85cc80e457b09561c445f5d062c529f52de3efa2/docs/handoff/dot-2-20261226/arena-audit/REV02-RECOVERY-2026-12-26.md) | 12/12 母帶本體已重新完整取回並校驗，合計 1,847,379,718 bytes；GitHub 尚只有復原索引和指紋，未上傳原母帶本體。既有 Release 編碼版並非全部無損母帶，不覆寫；獨立 Release 需授權登入後上傳。 |
| Air Music Studio 曲笛 | [交接目錄](https://github.com/xdxd-lab/air_music_studio/tree/e5b40e04c9e0c0adb7a11c7dae031937e0c7c2fb/handoff/dot2/2026-12-26) | 9 檔原研究備份；新加吹氣/觸控診斷。公開 D 版不是私人 C 間距試驗，不把試驗候選當正式修正。 |
| Plush Rescue | [交接分支](https://github.com/xdxd-lab/plush_rescue/tree/44a25f8ede9f55715339d4795f0db1f39501dab7) | 4 張場景／道具 QA 圖；主線不變。 |
| Whackamole Polar Bear | [交接分支](https://github.com/xdxd-lab/whackamole_polarbear/tree/4e4ae9867d4cc12cd097ccdb5c712b61e058bbd6) | 3 張玩法 QA 圖，已發布內容不重複上傳。 |
| Unity Video Generation | [交接分支](https://github.com/xdxd-lab/unity_video_generation/tree/e9224807d417acad542c2409b2d78f86223d8687) | 星辰城兩支試片，字幕/音訊試驗與 15 秒逐幀試驗。 |
| Tusita | [試作封存](https://github.com/xdxd-lab/Intelligent_Agent_Tusita/blob/archive/tusita-v0.1-20261220/docs/TUSITA-V0.1-ARCHIVE.md) | 既有 25 個試作檔；2026-12-26 事件訂閱已停止，不從此文件恢復訂閱。第三方參考圖文不作公開備份。 |

## 未上傳或待核對
- 萌獸 12 個無損母帶本體（前述已核驗 SHA-256）；無 Release 上傳權限，不自行改 Git 歷史。4 張底圖與現有 Release 的 3.png 特別版本維持原先選擇。[未採用無字竹影 4K 原圖](https://github.com/xdxd-lab/beast_fighter/tree/85cc80e457b09561c445f5d062c529f52de3efa2/docs/handoff/dot-2-20261226/arena-audit/unadopted-reference/bamboo-theater-rev02) 已另外封存 7 片（14,446,784 bytes，整體 SHA-256 93ee9ef574f9e7081794a0ec6bbefd63238a44b0ea6f7175b0a53da5cb18a4b4），不取代任何正式圖。
- [獨立 Godot Cloud Courier 技術預研](https://github.com/xdxd-lab/beast_fighter/tree/85cc80e457b09561c445f5d062c529f52de3efa2/docs/handoff/dot-2-20261226/godot48/reference-cloud-courier) 2/2 檔已完整備份，僅作萌獸 Godot 實驗前身參考，並非遊戲 patch。離線人格測驗 HTML/PDF 已交付，無明確對應公開儲存庫；不混入無關專案。
- 原始暴雪資料與第三方受保護檔不重分發；2009 原地圖的再現狀態及來源差異見十字對衝詳盡待辦。

## 遠端派工及歷史開發專案

[跨專案遠端派工規劃與既有開發成果](./LEGACY-PROJECTS-AND-REMOTE-WORKFLOW.md) 收錄 T3／Orca 三段端對端驗收待辦、Teamwork 影片兩集區分，以及 multi_touch_kit、SayItLocally、MSU2 Mini Studio、LabVIEW 等固定版本及實機待驗項目。第一集 Teamwork-2K.mp4 原成片未公開重傳；第二集 Teamwork-02-2K.mp4 已在對應 Release。