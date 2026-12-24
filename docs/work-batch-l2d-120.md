# L2D-120｜角色分件與 3D 場景派工單

2026-12-24｜Dot#3 受指派備單，**120 張均開放認領，不預留給備單者**。角色分件 96、場景／道具 24。四個角色是新分件候選，不聲稱已採用／已完成 Cubism rig。

## 掃描及查重

比對 297 張既有工作單、工作狀態及 [3D_Assets 固定快照](https://github.com/xdxd-lab/3D_Assets/tree/bf43a81fbc32b1360f96008d98d2c47e1a2fc0f9f7dc61e1e6afb876fde9ed3e)。既有阿澄分件已很多，本批優先補可愛動物角色分件；不再開同一資產排他鍵。另查小廚房、布偶救援隊、雪地敲敲樂、萌獸鬥技場、Astra 開發紀錄。來源以每張單的固定 SHA 連結為準。原創候選不代表第三方角色授權，禁止擷取未清權利的原素材。

## 共同分件規格

每一張角色單自帶同一角色的色票、尺寸、各關節 anchor；不需等另一單完成，可使用簡易灰模代理驗收。所有局部件同一正交相機、2048×2048 全畫布 RGBA，不裁切。關鍵是透明圖的 hidden fill、分層遮擋與 pivot，而非把整隻角色只輸出一張圖。照明參考：柔和左上主光、相機側補光、無投影到其他分件、透明世界、同一色彩管理；在 metadata 記實際色彩轉換。畫面左/右應依角色自身標記，非相機視角。

先做頭基底、軀幹、眼睛和口型（P1），再做其他分件。建議 ArtMesh 深度順序：遠側耳／四肢 → 軀幹 → 頸 → 頭 → 近側四肢 → 眼／眉／口／頰；動作需要時另用遮罩和切換順序。PNG 供未來 PSD 分層及 Cubism 匯入，不是已完成 .moc3；跨 Dot 組裝驗收另行安排。

依原 [合作規範](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/blob/main/docs/GitHub-Dot-Collaboration.md)：30 分鐘掃描、60 分鐘優先期、過期並行、不同作者版號保留、不覆寫；只用雲端，合格新資產可直入 3D_Assets/main。正式作品整合另驗。


## 奶油色垂耳郵差犬（原創）

| 單號 | 成果 | 三角面上限 | 優先序 |
| --- | --- | ---: | --- |
| [L2D-120-001](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/302) | 頭部基底 | 1400 | P1 |
| [L2D-120-002](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/304) | 軀幹基底 | 1600 | P1 |
| [L2D-120-003](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/305) | 頸部遮縫層 | 600 | P2 |
| [L2D-120-004](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/303) | 左耳可動層 | 900 | P2 |
| [L2D-120-005](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/307) | 右耳可動層 | 900 | P2 |
| [L2D-120-006](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/306) | 左眼眨眼層 | 350 | P1 |
| [L2D-120-007](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/310) | 右眼眨眼層 | 350 | P1 |
| [L2D-120-008](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/308) | 左眉情緒層 | 260 | P2 |
| [L2D-120-009](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/309) | 右眉情緒層 | 260 | P2 |
| [L2D-120-010](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/312) | 口鼻動態底層 | 850 | P2 |
| [L2D-120-011](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/311) | 口型表情組 | 650 | P1 |
| [L2D-120-012](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/314) | 雙頰羞色層 | 300 | P2 |
| [L2D-120-013](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/313) | 左上臂 | 900 | P2 |
| [L2D-120-014](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/315) | 右上臂 | 900 | P2 |
| [L2D-120-015](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/317) | 左前臂 | 800 | P2 |
| [L2D-120-016](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/316) | 右前臂 | 800 | P2 |
| [L2D-120-017](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/319) | 左手掌／前爪 | 800 | P2 |
| [L2D-120-018](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/321) | 右手掌／前爪 | 800 | P2 |
| [L2D-120-019](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/322) | 左大腿 | 800 | P2 |
| [L2D-120-020](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/320) | 右大腿 | 800 | P2 |
| [L2D-120-021](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/318) | 左小腿 | 750 | P2 |
| [L2D-120-022](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/323) | 右小腿 | 750 | P2 |
| [L2D-120-023](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/326) | 左腳掌／後爪 | 700 | P2 |
| [L2D-120-024](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/325) | 右腳掌／後爪 | 700 | P2 |

## 極光雪地小熊（原創）

| 單號 | 成果 | 三角面上限 | 優先序 |
| --- | --- | ---: | --- |
| [L2D-120-025](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/327) | 頭部基底 | 1400 | P1 |
| [L2D-120-026](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/324) | 軀幹基底 | 1600 | P1 |
| [L2D-120-027](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/328) | 頸部遮縫層 | 600 | P2 |
| [L2D-120-028](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/329) | 左耳可動層 | 900 | P2 |
| [L2D-120-029](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/331) | 右耳可動層 | 900 | P2 |
| [L2D-120-030](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/332) | 左眼眨眼層 | 350 | P1 |
| [L2D-120-031](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/330) | 右眼眨眼層 | 350 | P1 |
| [L2D-120-032](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/335) | 左眉情緒層 | 260 | P2 |
| [L2D-120-033](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/337) | 右眉情緒層 | 260 | P2 |
| [L2D-120-034](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/334) | 口鼻動態底層 | 850 | P2 |
| [L2D-120-035](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/336) | 口型表情組 | 650 | P1 |
| [L2D-120-036](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/333) | 雙頰羞色層 | 300 | P2 |
| [L2D-120-037](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/342) | 左上臂 | 900 | P2 |
| [L2D-120-038](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/338) | 右上臂 | 900 | P2 |
| [L2D-120-039](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/341) | 左前臂 | 800 | P2 |
| [L2D-120-040](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/340) | 右前臂 | 800 | P2 |
| [L2D-120-041](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/339) | 左手掌／前爪 | 800 | P2 |
| [L2D-120-042](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/343) | 右手掌／前爪 | 800 | P2 |
| [L2D-120-043](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/344) | 左大腿 | 800 | P2 |
| [L2D-120-044](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/347) | 右大腿 | 800 | P2 |
| [L2D-120-045](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/346) | 左小腿 | 750 | P2 |
| [L2D-120-046](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/345) | 右小腿 | 750 | P2 |
| [L2D-120-047](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/349) | 左腳掌／後爪 | 700 | P2 |
| [L2D-120-048](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/348) | 右腳掌／後爪 | 700 | P2 |

## 竹影小熊貓（新分件版）

| 單號 | 成果 | 三角面上限 | 優先序 |
| --- | --- | ---: | --- |
| [L2D-120-049](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/351) | 頭部基底 | 1400 | P1 |
| [L2D-120-050](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/350) | 軀幹基底 | 1600 | P1 |
| [L2D-120-051](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/352) | 頸部遮縫層 | 600 | P2 |
| [L2D-120-052](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/353) | 左耳可動層 | 900 | P2 |
| [L2D-120-053](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/355) | 右耳可動層 | 900 | P2 |
| [L2D-120-054](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/356) | 左眼眨眼層 | 350 | P1 |
| [L2D-120-055](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/357) | 右眼眨眼層 | 350 | P1 |
| [L2D-120-056](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/354) | 左眉情緒層 | 260 | P2 |
| [L2D-120-057](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/358) | 右眉情緒層 | 260 | P2 |
| [L2D-120-058](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/359) | 口鼻動態底層 | 850 | P2 |
| [L2D-120-059](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/361) | 口型表情組 | 650 | P1 |
| [L2D-120-060](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/360) | 雙頰羞色層 | 300 | P2 |
| [L2D-120-061](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/362) | 左上臂 | 900 | P2 |
| [L2D-120-062](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/365) | 右上臂 | 900 | P2 |
| [L2D-120-063](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/367) | 左前臂 | 800 | P2 |
| [L2D-120-064](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/363) | 右前臂 | 800 | P2 |
| [L2D-120-065](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/364) | 左手掌／前爪 | 800 | P2 |
| [L2D-120-066](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/366) | 右手掌／前爪 | 800 | P2 |
| [L2D-120-067](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/369) | 左大腿 | 800 | P2 |
| [L2D-120-068](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/368) | 右大腿 | 800 | P2 |
| [L2D-120-069](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/371) | 左小腿 | 750 | P2 |
| [L2D-120-070](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/372) | 右小腿 | 750 | P2 |
| [L2D-120-071](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/370) | 左腳掌／後爪 | 700 | P2 |
| [L2D-120-072](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/373) | 右腳掌／後爪 | 700 | P2 |

## 雲階小象（新分件版）

| 單號 | 成果 | 三角面上限 | 優先序 |
| --- | --- | ---: | --- |
| [L2D-120-073](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/375) | 頭部基底 | 1400 | P1 |
| [L2D-120-074](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/376) | 軀幹基底 | 1600 | P1 |
| [L2D-120-075](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/377) | 頸部遮縫層 | 600 | P2 |
| [L2D-120-076](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/374) | 左耳可動層 | 900 | P2 |
| [L2D-120-077](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/382) | 右耳可動層 | 900 | P2 |
| [L2D-120-078](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/379) | 左眼眨眼層 | 350 | P1 |
| [L2D-120-079](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/378) | 右眼眨眼層 | 350 | P1 |
| [L2D-120-080](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/381) | 左眉情緒層 | 260 | P2 |
| [L2D-120-081](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/380) | 右眉情緒層 | 260 | P2 |
| [L2D-120-082](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/383) | 口鼻動態底層 | 850 | P2 |
| [L2D-120-083](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/387) | 口型表情組 | 650 | P1 |
| [L2D-120-084](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/386) | 雙頰羞色層 | 300 | P2 |
| [L2D-120-085](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/385) | 左上臂 | 900 | P2 |
| [L2D-120-086](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/384) | 右上臂 | 900 | P2 |
| [L2D-120-087](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/389) | 左前臂 | 800 | P2 |
| [L2D-120-088](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/392) | 右前臂 | 800 | P2 |
| [L2D-120-089](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/391) | 左手掌／前爪 | 800 | P2 |
| [L2D-120-090](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/390) | 右手掌／前爪 | 800 | P2 |
| [L2D-120-091](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/388) | 左大腿 | 800 | P2 |
| [L2D-120-092](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/393) | 右大腿 | 800 | P2 |
| [L2D-120-093](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/395) | 左小腿 | 750 | P2 |
| [L2D-120-094](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/396) | 右小腿 | 750 | P2 |
| [L2D-120-095](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/397) | 左腳掌／後爪 | 700 | P2 |
| [L2D-120-096](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/394) | 右腳掌／後爪 | 700 | P2 |

## 奶油廚房

| 單號 | 成果 | 三角面上限 | 優先序 |
| --- | --- | ---: | --- |
| [L2D-120-097](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/398) | 雲朵抽屜活動面板 | 900 | P2 |
| [L2D-120-098](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/402) | 糖霜櫥櫃玻璃門 | 1100 | P2 |
| [L2D-120-099](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/401) | 擀麵棍掛架 | 700 | P2 |
| [L2D-120-100](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/399) | 奶茶雙杯托盤 | 850 | P2 |
| [L2D-120-101](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/400) | 雲朵椅坐墊 | 1000 | P2 |
| [L2D-120-102](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/403) | 雪屋極光窗簾 | 900 | P2 |

## 星潮／沙海

| 單號 | 成果 | 三角面上限 | 優先序 |
| --- | --- | ---: | --- |
| [L2D-120-103](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/405) | 淡紫金邊模組拱廊 | 1800 | P2 |
| [L2D-120-104](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/407) | 星宮壁柱與柱座 | 950 | P2 |
| [L2D-120-105](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/404) | 金穹走廊壁燈龕 | 900 | P2 |
| [L2D-120-106](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/406) | 沙岩道路護欄插座 | 800 | P2 |
| [L2D-120-107](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/408) | 天際水道拱肩模組 | 1400 | P2 |
| [L2D-120-108](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/409) | 日輪古門方向標 | 1100 | P2 |

## 雪地冰湖

| 單號 | 成果 | 三角面上限 | 優先序 |
| --- | --- | ---: | --- |
| [L2D-120-109](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/412) | 冰洞可拼接邊緣冰塊 | 850 | P2 |
| [L2D-120-110](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/411) | 雪屋門前織紋踏墊 | 600 | P2 |
| [L2D-120-111](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/410) | 冰下氣泡層柱 | 600 | P2 |
| [L2D-120-112](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/417) | 雪松積雪枝葉段 | 900 | P2 |
| [L2D-120-113](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/416) | 旅鼠雪窩入口遮簾 | 850 | P2 |
| [L2D-120-114](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/415) | 薄冰反射帶 | 450 | P2 |

## 萌獸鬥技場

| 單號 | 成果 | 三角面上限 | 優先序 |
| --- | --- | ---: | --- |
| [L2D-120-115](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/414) | 潮汐港低矮珊瑚剪影 | 1050 | P2 |
| [L2D-120-116](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/413) | 水下斷桅遠景段 | 1300 | P2 |
| [L2D-120-117](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/420) | 竹影戲台側面織竹屏風 | 1400 | P2 |
| [L2D-120-118](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/419) | 戲台木板黃銅嵌條 | 700 | P2 |
| [L2D-120-119](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/421) | 雲階雷鼓台前緣繩結 | 950 | P2 |
| [L2D-120-120](https://github.com/xdxd-lab/ChatGPT_Dots_Workspace/issues/418) | 雲階遠端浮島剪影 | 1300 | P2 |
