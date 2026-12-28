# InsightDock — CORE-6 LangGraph 編排、人工把關與持久續跑實作計畫

**v0.1 · 2026-12-28（Asia/Taipei）· 小組討論稿／NOT RUN**

上位：[plan.md v0.5 r1][plan]；配套：[CORE-3_Implementation_Plan.md v0.3][core3]。固定審查快照：[main d9a9c564][main]、[feat/mvp-merge c6713eed][mvp]。候選 A＝MVP，候選 B＝main（上位計畫歷史附錄 v0.4）；本文件以候選 A 為條件式施工規劃，不是分支採用決議。

> **保留現有 LangGraph Orchestrator，不再開發第二套 Agent #0。** 先在既有引擎做紅燈驗收，再按缺口擴充 identity、持久化、副作用去重、人工核可及跨 Worker 續跑。CORE-3 負責失敗政策和成本帳；CORE-7 負責工作派送、心跳、租約與資源隔離。以下技術介面、資料欄位與測試名稱為提案，未實作、未跑測試，不代表組員已認領或同意。

## 1. 開工前決策與需求

| 決策 | CORE-6 依賴及預期產出 |
|---|---|
| D5-01/02/03 | 確認唯一正式 base SHA、開工許可、Orchestrator／tester／DB／CORE-7 owner 與 Royee 的責任。未決只文件／唯讀 |
| D5-04 | 與 CORE-3 凍結費用限制、unknown retry、累計上限，不在 graph 重複定義 |
| D5-05 | 依 ADR/SRS/API/BDD 凍結六狀態、四層冪等、人工核可權限、Ref／Object Envelope、版本與狀態映射；若改規格先核准 |
| D5-06 | 建議沿 ADR-002 採同 PG 實例獨立 checkpoint schema、run_id thread；依 ADR-006 接 Celery＋Redis。SQLite 單程序只可做階段 PoC-A |
| D5-07 | 假模型／假 tester、無正式 Key／dotenv、transport 封鎖、獨立 DB/broker/檔案；真實支出另核准 |
| D5-08 | 單任務分支、owner review、版本／資料切換回退計畫；禁止直接改 main 或 MVP |

必填：核准 SHA＿＿；PM/SA＿＿；CORE-6＿＿；既有 Orchestrator owner＿＿；CORE-3/LLM＿＿；CORE-7＿＿；tester＿＿；DB＿＿；正式契約版本＿＿；核准日期＿＿。未決 D5-04/05/06 不改共享 API 或正式 migration。工單 [#139][issue6]、[#116][issue7]、[#187][alpha]、[#153][x01] 僅供交接時重查，非最新狀態宣告。

| SRS | CORE-6 交付與 PASS 證據 |
|---|---|
| FR-CORE-14 | 真 interrupt；等待期間釋放執行資源；正確人工角色、目標版本、決策與時間；重複／過期核可不推進。G01/G02 |
| FR-CORE-17 | 已完成節點持久化；固定輸入 Ref，跨程序續同一 run；不重跑已完成前節點，不重複寫物件、副作用與可控計費。G03/G04，B05/B06/B08 |
| FR-CORE-22 | 新舊引擎契約與 CORE-1/2/4、新引擎走正式六種 RunStatus、原四層冪等規則；與 CORE-7 回歸。G06/G05 |
| FR-CORE-18/20（CORE-7） | 心跳、無進展與重排、雙 queue／路由隔離；CORE-6 提供可續跑的執行入口與 lease fencing，非另造 dispatcher。G05 |
| FR-CORE-10/12/13/16/19/21（CORE-3） | 續跑、人工降級、路由鎖定、費用與重試、PARTIAL、持久通知及人工 onprem 新 run 聯合驗收。B01–B12、G02–G06 |

固定 [SRS][srs] 與 main 同 blob，CORE-6 尚標未開始；程式有功能不等於正式需求通過。若 PM/SA 核定修訂 SRS，必須同步替換本驗收的版本，不自行降低門檻。

## 2. 現成能力與最小改動矩陣

路徑 app/、agents/、tests/ 均相對 `_import/idea2poc/backend/`；以下為固定 SHA 靜態檢查。

| 現有入口／證據 | 沿用／補強 | 不做 |
|---|---|---|
| [app/orchestrator.py L19–45][orch]：SQLite checkpoint、ThreadPoolExecutor(8)、process-local project lock、thread_id=pid、recursion_limit=100 | graph factory 與既有執行 entry；將 executor/saver/identity 組裝可注入，W4 先驗、W5 換核准持久 store／worker | 不複製 graph engine、不把本機 RLock 當跨 process 鎖 |
| [orchestrator.py L47–136][orch]：_drive、_settle、start/resume/retry/reopen | 既有 Command(resume=value)、retry invoke(None)、歷史快照；增加合法 mode、固定 identity、狀態分類與新舊 epoch 驗證 | 不另寫 retry loop，不把 reopen 當 crash retry |
| [app/graph.py L1067–1127][graph]：build_graph，業務節點與邊 | 保留 PM/研究/Persona/gate/UIUX/build/verify/trial/deliver；保留業務 owner | 不把 Alpha graph 替換新版 graph，不重寫業務 |
| [graph.py L40–135][node]：agent_node 呼叫 runner，寫 task/artifact、訊息／事件、usage context | 加穩定 visit key、receipt、交易/outbox，將 scope 傳到現有 LLM；M06 | 不直接 replay 整個專案；不為每個節點新建 LLM client |
| [graph.py L239、330–360][gate]：wait_message、gate_node interrupt，mark_checkpoint_applied | 保留 interrupt/gate，核可與 apply receipt、版本及權限補強；M07 | 不另造人工 gate API（如原入口可擴） |
| [graph.py L276–312][regen]：regeneration；[app/snapshots.py][serializer]：集中 serializer | 歷史分支／generation 的合法語意、serializable state、固定 graph revision、ACL／保留 | 不將歷史 checkpoint 覆寫活 run；不啟用任意反序列化 |
| [app/main.py L50–63][startup]、[db.py L431–470][accounting]：啟動批量恢復及在途費用 | 多 Worker 下以失效 lease 逐 run/attempt 恢復；M01/M02 | 不在每次服務／worker 啟動把所有 running 及 journal 清空 |
| [app/testing/runs.py L125–197][tester]：版本驗證、目標／persona／task snapshots、_watching、CAS resume；[after_restart L478–494][testerrestart] | 保留 1→100 lifecycle、tester reconnect、快照與 CAS；確認 run mapping、跨程序排他、回呼 dedup | 不把 tester 重新包成 0→1 graph 或啟動第二份內測 |
| [app/runner.py L56–85][runner]：Future timeout/cancel | 協作 CORE-3/7 控制 deadline、lease、晚到結果；M04 | 不假設 timeout 殺死 thread |
| Alpha 暫停／續跑與 QA 情境 | 僅回收測試思路、三節點 PoC、guardrail 契約 | 不移植記憶體映射、第二個模型帳或 dispatcher |

### 2.1 問題清單與優先級（上位 M01–M12）

| ID | CORE-6 行動／依賴 | 驗收 |
|---|---|---|
| M01/M02 P0 | live lease 不受 startup recovery；死 lease 復原前 fencing，帳本待核對由 CORE-3 處理 | B05/B06/G03/G05 |
| M03/M10 P0 | budget cap/付費 gateway 授權與 sink 健康由 CORE-3 負責；graph 只接政策 outcome，fake 測試零付費 | B01–B04/B09 |
| M04/M05 P0 | 舊 thread／Worker 停不了、project lock 亦非分散式；run_id＋epoch＋guarded checkpoint | B08/G02/G03/G05 |
| M06 P0 | node 成功寫 artifact 後才回 graph，崩潰重跑可能重複；新增持久 receipt／outbox | G04/B06/B08 |
| M07 P0 | 已標 applied 未實際 apply 或 checkpoint；決策狀態與 effect receipt 復原 | G01/G02/G04 |
| M08 P1 | no snap.next 不等於 DONE；reopen/regenerate 區分邏輯新 generation 和相同 retry | G02/G04/G06/B12 |
| M09 P0 | graph state、raw output、exception/traceback 可能含受限資料；serializer 設定非安全證明 | B10/B11/G06 |
| M11 P1 | 內測版本/CAS 已有；保留並補兩條流程的跨 Worker／重複回呼測試 | G02/G05/G06/B03 |
| M12 P1 | 同步 CLAUDE.md、coverage、SRS/ADR/API/BDD、owner 和測試基準 | G06 |

所有「可能」須以 deterministic fault injection 重現或證明已有等效防護；沒有證據不得宣稱已發生事故。若已有 owner 修正，直接採其實作並回歸，不重複寫。

## 3. 目標架構與執行契約（提案）

```mermaid
flowchart TD
 A[現有 API / 授權及版本驗證] --> R[唯一 Run 狀態與受理交易]
 R --> O[Durable dispatch outbox]
 O --> Q[CORE-7 目標 queue]
 Q --> W[Worker 取得 run lease / epoch]
 W --> X{既有 route}
 X --> G[0→1 既有 LangGraph Orchestrator]
 X --> T[1→100 既有 tester lifecycle]
 G --> C[Run 級 checkpoint / guarded saver]
 G --> E[業務物件 / effect receipt / outbox]
 T --> E
 G --> L[既有 llm / llm_tools CORE-3 共用 ledger]
 T --> L
 G --> R
 T --> R
```

不增加第二個正式引擎。API 只受理／記錄工作，Worker 執行現有 graph；正常本機測試可透過 injectable inline executor。資料責任：Run 表＝對外狀態與 execution ownership；checkpoint＝graph 恢復位置；Object/Ref store＝物件版本；effect receipt＝副作用身份；CORE-3 ledger＝實際 attempt 與 exposure；queue＝可重投傳輸，不是 Run 狀態權威。既有 store 可增量改版，不以多套 shadow store 長期雙寫；依 D5-05/06 確定實際 schema 與交易邊界。

### 3.1 Identity、版本與冪等

| 欄位／鍵（候選） | 用途 |
|---|---|
| project_id、run_id | 每個合法 Run 持久唯一；0→1 現有 project thread 映射至核可的 run，1→100 tester run ID 映射以 owner 契約為準，不混用 |
| request idempotency key＋scope＋payload digest | 適用原四層冪等的受理/決策層，依既有主線 scope；同 key 同內容回同結果，異內容依核准衝突規則；不以新鍵覆蓋原規格 |
| thread_id=run_id、checkpoint_ns/id、graph_revision | 固定 graph 定義與狀態 schema 版本，依 ADR-002；resume 只能讀該 run canonical checkpoint；部署升版不靜默用不相容 graph |
| input_refs/version、route、actor | 受理即定版，讀既有 Ref/Envelope 驗授權及版本；不在續跑時查最新版；最嚴資料分級決定 route |
| node_visit_key | run_id + node_key + 穩定 round/visit + branch/generation + graph_revision；同一次 retry 保持相同，循環下一輪／人工 regenerate 用新邏輯身分 |
| effect_key | node_visit_key + effect_type + 業務穩定子鍵；物件生成、task、訊息、決策 apply、event/outbox 各自唯一；保存結果 Ref、payload digest |
| logical_call_key、attempt_id | CORE-3 既有帳本持久身分；邏輯呼叫重放讀結果，允許新 provider attempt 時使用新 ID／permit；不得把所有 retry 算同一筆 |
| execution_epoch、lease_owner、lease_until | DB 原子遞增 epoch；執行權、寫入、心跳、checkpoint publish 及送出前驗證；並非上述邏輯冪等鍵，換 Worker 不換 node_visit_key |

現行四層冪等的名稱與 scope 由 D5-05 對照正式契約，以上鍵是實作輔助，不擅自另定四層。禁止以 mutable loop counter 或 attempt epoch 當邏輯副作用鍵。歷史 reopen 依既有功能及批准語意應衍生新的 lineage/generation（若核可新 Run 就新 run_id），不得改寫原歷史與費用。

### 3.2 人工 gate：保留 interrupt，避免漏核可或重複 apply

1. 節點到達既有 interrupt，持久化等待點與 target Ref/version、所需角色、gate identity、checkpoint 游標；對外投影 AWAITING_HUMAN，釋放 lease/Worker；不得在 thread 內 sleep 等人。
2. 受理 API 驗 actor、project、run、目前 gate 與固定版本；駁回、過期、不同 payload 同 key 依正式契約拒絕或留在等待。資料沒有決策不得前進。AI 不可代替真人核可。
3. 同交易記錄唯一 decision receipt（accepted）及 dispatch outbox；重送同 decision 回既有 receipt；broker 不可用時保留待派送，不假成功執行。
4. Worker 取得最新 epoch 後，以已記錄的 decision_ref 恢復既有 Command(resume=...)；gate 節點可能從頭重執行。apply 效果與 receipt 在同一業務交易，非交易型效果用持久意圖／可查證 manifest／去重 consumer；不能只靠 mark_checkpoint_applied 當完成證據。
5. 記錄 applied 及 checkpoint advanced 各自事實；重啟查 receipt：accepted 未 apply 則執行，applied 未 advanced 則讀既有結果補推進，不再套用。checkpoint 已提交但投影未更新時，根據 canonical checkpoint 和 receipt reconcile Run；多個 gate 同樣驗證。
6. 人工等待期間其他 run 可用同一 Worker；恢復使用先前固定 input_refs，核可別的版本不得隱式替換。若模型在 gate 前後因 unknown 暫停，依 CORE-3 決議，不冒充人工核可。

### 3.3 狀態映射（候選，非新 enum）

ADR-004 的六種對外狀態維持 RUNNING、AWAITING_HUMAN、DONE、ERROR、BLOCKED_BUDGET、PARTIAL（以 D5-05 正式原文為準），不得把 MVP project 與 tester enum 合併。內部 accepted/queued/reconciling/stopped 等標記的公開語意另決。

| 來源 | 映射條件／禁止情境 |
|---|---|
| project created/running、tester pending/running | 正式受理／執行中才依契約投影 RUNNING，未合法受理不憑空建 run |
| project waiting | 真實人工 gate 且有效等待 Ref 才 AWAITING_HUMAN；未知成本或 queue 待重投不假造人工核可 |
| project delivered、tester completed | 只有所有正式必須結果存在、有效、依政策核驗後 DONE；no snap.next 不是充分證據 |
| 部分有效 Ref 與未達原因 | 依 CORE-3 判 PARTIAL；無有效結果依契約 ERROR；DONE-only 下游禁止 |
| budget pause | 按正式契約 BLOCKED_BUDGET，明確區分 tester 自有 paused_budget；調高預算/續跑權限需核可 |
| failed/stopped/timeout/stalled | error code、終止或重試語意依正式契約，不把 stop 自動當 DONE；錯誤不洩漏內容 |
| 雲端改地端 | 僅真人從合法 ERROR 操作，建立新 run、retry_of、固定 refs/route_override；舊 run ERROR 保留 |

## 4. 跨 Worker 續跑：PoC-B 技術方案

**目標：** Worker A 已完成節點 1，節點 2 執行中被真正終止；Worker B 使用同一 run_id、固定 graph revision 和有權 checkpoint 續跑，節點 1 執行/費用/結果仍各一次。已送出 provider 但結果未知時不能保證自動無障礙完成，要先核帳或授權新 attempt。

### 4.1 Lease／dispatch／checkpoint fencing

- 受理交易持久保存 Run、固定 refs/route、唯一 request key、dispatch outbox；broker 傳送可重複，consumer 對 run/dispatch ID 做 claim。outbox 重送與 commit/ack crash 均需可復原。不要在 node 中重呼 API start 形成重複入列。
- 由 CORE-7 提供 queue/lease primitive：以 DB 時鐘進行原子 CAS；合法 Worker 取得單調遞增 epoch，定期 heartbeat 只更新自己 epoch；到期回收需驗最後心跳、lease 與 progress，重投次數持久。人工等待與終局不算 stalled。
- 以現有 Orchestrator 作 Worker 入口；由持久 Run 判別首次 start、合法 decision resume 或故障 retry。config 使用 run_id；讀 canonical checkpoint 後 invoke(None)／既有 resume 模式，不能一律重新傳初始 state。沒有 checkpoint 但已有副作用意圖時先 reconcile。
- PostgreSQL checkpointer 是否可用、版本/序列化由依賴鎖確認；建議同 PG 實例獨立 schema；不要推定官方 saver 天生具 lease fencing。提案一：受 guard 的 saver，在 checkpoint write transaction 鎖定 Run、檢查 epoch；提案二：epoch 隔離寫入＋以 CAS 更新 canonical checkpoint pointer，讀取只讀該 pointer；兩者須證明 pending writes、checkpoint parent、graph 的下一步均一致。實作選一種，不雙存權威。舊 epoch 的 checkpoint 不得被新 run 讀作最新。
- 副作用提交及 canonical pointer 需原子檢查當前 epoch；跨 DB／檔案／外部 provider 不能假設單一交易。DB 效果與 receipt 交易化；檔案以 staging、內容 digest、合法 epoch 的 manifest 發布，cleanup 過期 staging；外部效應用 durable intent／唯一冪等 key（對方支援才依賴）或人工 reconciliation。
- 送模型前由 CORE-3 驗 lease、route、成本 reserve 及唯一 dispatch claim；網路與 DB 不可原子化，送出不明即 unknown。舊 epoch 晚到成本可 reconcile，不能寫業務結果或 checkpoint。重新取得 execution 權不代表免費新 attempt。
- Worker 成功推進、等待或終局需先持久化可恢復結果／dispatch outcome，再 ACK；ACK 遺失重投只讀 receipt／checkpoint；正常暫停釋放 lease，不持有長交易或 Worker slot。
- CORE-7 暫以 ADR-006 歷史假設：heartbeat 15s、無心跳 45s、最多 3 次重排、local_gpu concurrency=1、cloud=4；Q 門檻與無進展時限由 owner 核可。G05 驗有效 heartbeat 不誤重投、有心跳但無進展依確定門檻、耗盡 ERROR(stalled)、GPU 塞滿不擋 cloud；不在 CORE-6 再寫一套 scheduler。廢除舊重排機制需等替代的 G05/G06 通過。

### 4.2 故障窗口與正確恢復

| 故障位置 | B 接手時預期 | 禁止 |
|---|---|---|
| Run 受理 commit 後，publish 前 crash | outbox 補派同一 run | 新建第二 Run |
| 節點 1 checkpoint 完成，節點 2 尚未送模型 | 讀固定 checkpoint，只續節點 2；有效結果與正常 run 相同 | 重跑節點 1 |
| 節點 2 reserve 後、可證明未 dispatch | CORE-3 依同一意圖釋放／重用合法 permit | 不經核帳加費 |
| 已 claim/可能送出、provider 未回 | 帳本保留 unknown exposure；先核對，按核准政策人工或新 reserve 後有限 retry | 盲目重送或記零元 |
| 模型回覆與 ledger 已寫，效果尚未提交 | 從受保護的持久結果 receipt 回放；無可靠結果時採明確 fail/reconcile 政策 | 假設 ledger 有 token 就有可用結果 |
| artifact/task/message 已記，checkpoint 未提交 | 依 node visit/effect receipt 讀既有 Ref／事件，補 checkpoint | 再生一套物件、費用或通知 |
| gate accepted、applied、advanced 任意兩步間 crash | 依持久階段補未完成部分；核可一次、有效效果一次 | 因 applied flag 誤略過未寫效果 |
| checkpoint 已提交、Run 投影/ACK 未完成 | 讀 canonical checkpoint & receipts，補投影／ACK | 重新開始整個 graph |
| 舊 Worker A 晚到（網路割裂或 timeout） | 當前 epoch 以外的新送、效果和 checkpoint publish 被拒；已計費仍 reconcile | 只靠 Future.cancel 或 process lock |
| SQLite 舊 project checkpoint／新版 graph schema | 明確遷移或排空；不支援安全遷移則暫停尋求 owner 決議 | 用最新 graph 任意重放歷史 |

### 4.3 驗證設備與安全

PoC-A 只需獨立臨時 SQLite、既有 graph factory（或使用同 factory 的三節點可注入 handler）、fake provider/FAKE tester，無新 production engine。PoC-B 需實際兩個獨立 OS process、不同 DB connection/pool、同一隔離 PG 與核可 broker；使用 barrier/Event/持久 fault marker 控制 kill，不用 sleep 猜競態。先以測試 fixture 啟動/終止屬於該 fixture 的 Worker，再重啟不同 PID Worker，記錄 lease epoch、checkpoint ID、trace 及 effect/attempt counts。

快照不得存真 Key；圖狀態已含 idea、messages、options、inline artifact 等資料，須審核最小化/Ref 替代、授權、加密、資料分級及保留（ADR-002 的 30 天暫定值待確認），不得僅憑 serializer 限制宣稱已合規。固定 serializer 與 graph revision，測不支援型別拒絕、往返／schema migration、他案讀取拒絕、假敏感標記不進 public API/event/log/usage 或不允許的 checkpoint 欄位；受核准保護 store 可存合法必要資料，不應錯測所有內部資料皆為空。

## 5. 實作順序（沿用上位 W0–W7，不另外排隊造功能）

| WP | 交付範圍／候選檔案 | 退出條件 |
|---|---|---|
| W0 | 固定 SHA、決議、owner 核對現有 PR、#139/#116、選 A 或 B | D5-01/02/03；未決不開工 |
| W1 | 讀現有 Orchestrator/graph/snapshots/db/runner/tester/API、對照 FR、既有 test case/fixtures、正式四層冪等 | 每項列現有/缺口/owner、狀態映射與 identity 核准方向 |
| W2 | 重用既有測試；在 owner 確認路徑紅燈先行，無真模型 | baseline PASS/FAIL/SKIP/collect；紅燈有固定觸發點 |
| W3（CORE-3 主） | 共用 identity、ledger、unknown/重試政策；CORE-6 提供 scope 與 lease 契約 | B01/B02/B05/B06/B07/B09 單程序／mock；不得報跨 Worker 完成 |
| W4a PoC-A | 既有 graph 的三節點＋interrupt、resume/retry/reopen 測試；定版 inputs、run_id 映射；候選 app/orchestrator.py、app/graph.py | G01/G02 基本 PASS、M05/M08 局部證明；現有正常流程不退化 |
| W4b PoC-A | gate receipt、node visit/效果去重、狀態投影；現有 db/graph/snapshots store 擴充 | G04 單程序 fault injection、B12；G01/G02 前後重播通過；無第二引擎 |
| W5a PoC-B | 核准 PG schema、checkpointer adapter、fencing；DB migration/compatibility、canonical pointer；CORE-7 dispatch/lease port | D5-04/05/06、PoC-A PASS；兩獨立連線競爭，同 run 唯一持久 claim |
| W5b PoC-B | 接核可 Worker/queue、heartbeat/live-only recovery、真 kill/resume、舊 epoch 拒絕、gate/outbox crash 重投 | G03/G04/G05、B03/B06/B08 真跨 process PASS；異常費用不盲重送 |
| W6 | 配合 CORE-3 失敗政策、人工 onprem 新 Run、PARTIAL/通知；內測 CAS、重複 callback、費用核帳 | B10/B11/B12、G06；兩流程與 live recovery |
| W7 | CORE-1/2/4 原契約、FR-CORE-22、NFR、OpenAPI、frontend 和 deployment regression；PR review/rollback | 全部核定必測 PASS，無必測 SKIP、PM/SA、owners 簽核；未獲核准不提交 |

W3 的 interface/test 可與 W4 並行，W5 取決於 W4 和 CORE-3/7 的共同契約。PoC-A 不是換軌完成；PoC-B 的 SQLite 模擬不可替代 PG／真 Worker 驗收。若小組決定候選 B，停止套用本文件 MVP 路徑，回上位附錄重新核查現有 main port/handler，保留同樣驗收標準且不雙引擎上線。

## 6. pytest 驗收（提案，NOT RUN）

### 6.1 優先查既有案例

| 檔案 | 可重用證據（靜態） | 補驗 |
|---|---|---|
| [tests/test_flow.py][flowtest] | test_duplicate_decision_once_and_timeout_and_budget、test_restart_marks_running_projects_failed_and_retry_resumes、test_budget_provider_is_single_source | 多 process gate/lease、startup 誤掃除、PG 真中斷與 checkpoint fencing |
| [tests/test_c3_runs.py][c3test] | test_budget_pauses_and_resuming_redoes_only_the_interrupted_persona、test_one_run_at_a_time_and_stopping、test_starting_needs_the_versions_the_user_saw | 內測跨 process admission/callback/recovery；C3 不等於 CORE-3 |
| [tests/test_mvp_contract.py][contracttest] | test_budget_pause_then_raise_and_continue、test_committed_openapi_is_up_to_date | 正式 CORE 契約、狀態與 Ref；不可當已覆蓋 FR-CORE-22 |
| [agents/common/tests/test_cost_accounting.py][costtest] | 文字/工具共用、lost answer、最多一筆超額、帳寫完才送出 | 與 CORE-3 v0.3 的 B03/B05/B06/B08 對接 |
| tests/test_regenerate.py、tests/test_undo_to_version.py、tests/test_lifecycle.py | 先查是否仍存在／實際 fixture 與 assertions；既有檔名或歷史盤點不等於已驗 | 合法 regenerate/reopen 的 lineage、stale state、效果去重 |

先查現有測試是否已滿足，擴充現有 suite；若缺合適檔，經 owner 同意新增 tests/test_core6_flow_contract.py、tests/test_core6_pg_resume.py、tests/test_core6_worker_contract.py。名稱是候選，不是假裝已存在。

### 6.2 驗收矩陣（G01–G06 父 ID 與 CORE-3 一致）

U=unit；C=真 store/contract；I=integration；A=跨 owner 正式 acceptance。以下共 25 個候選測項；各 parameterized case 可展開多筆，實際數量以 collect-only 為準。

| ID/層 | pytest 候選 case | 驗收標準 |
|---|---|---|
| G01 I | test_existing_graph_interrupt_releases_worker | A→gate→C；gate 未核可 C=0、Run=AWAITING_HUMAN，lease 釋放、同 slot 可做其他 run；有效核可 C=1 |
| G01 C/A | test_gate_requires_authorized_actor_exact_ref_and_version | parametrize 無權限、錯 project/run/ref/version、非人核可；0 downstream，正確人/時間/Ref 可追溯 |
| G01 I | test_rejected_decision_does_not_trigger_approved_branch | 駁回按既有契約保持等待或走合法駁回邊；approved-only 節點=0，決策紀錄不造假 |
| G02 C/I | test_double_submit_and_conflicting_payload | 同受理 key 10 次，1 Run、1 dispatch identity；異內容衝突按契約、無新成本 |
| G02 C/I | test_concurrent_decision_delivery_applies_once | 10 個並行相同 decision、含兩 DB connections；1 receipt、1 effect、1 續跑結果、過期 key 不跨 gate |
| G02 I | test_same_project_two_runs_have_distinct_threads | 同 project 兩 run 不串 checkpoint、Ref、路由、費用及事件；同 run 重投保留 thread_id |
| G02 I | test_reopen_and_regenerate_use_distinct_generation | 合法歷史重開不覆寫原 checkpoint/Ref；新 generation 不錯用舊 effect key；相同 retry 不創新 generation |
| G03 I/A | test_process_kill_node_two_resumes_without_replaying_node_one | 真 kill A（節點 2 安全未送）；B PID≠A，節點 1 執行/效果/費用各=1，節點 2 合法續跑，結果 count 與正常一致 |
| G03 I | test_restart_recovery_does_not_interrupt_live_worker | A 正常心跳與在途 reserve；B 啟動，A 狀態/ledger 不變；失效 lease 才可復原 |
| G03 I | test_unknown_provider_attempt_is_not_blindly_reissued | kill 在已 send 未回；unknown 保留，新 Worker 不盲送；若核准新 reserve 才可新 attempt；B05/B06 聯合 |
| G04 C/I | test_checkpoint_resume_uses_original_input_refs | pause/crash 後新增 v2；續跑只讀 v1，graph revision 固定；Ref 及結果數不變 |
| G04 C/I | test_effect_written_before_checkpoint_is_reused | 注入 artifact/receipt commit 後、checkpoint 前 crash；同 node visit 只一 artifact/version/task/message/outbox，有效 result Ref 可讀 |
| G04 C/I | test_gate_receipt_reconciles_accepted_applied_advanced | parameterize accepted/apply/advanced 各故障點；無漏 apply、無重複 apply、無錯誤 DONE |
| G04 C/I | test_dispatch_outbox_recovers_publish_and_ack_windows | publish 前與 durable progress 後 ack 前 crash；同 Run 最終只一次業務效果，無重複派送造成的結果 |
| G04 C/I | test_old_epoch_cannot_publish_canonical_checkpoint_or_effects | W-B 接手後釋放 A 的延遲執行；A 新送/效果/checkpoint pointer update=0，已付費依 B08 正常核帳 |
| G04 C | test_checkpoint_roundtrip_and_revision_incompatibility | 支援型別 roundtrip、不同 graph revision 依核准政策遷移或拒絕，無越權／未允許類型反序列化 |
| G05 I/A | test_heartbeat_requeue_is_bounded | DB clock/受控 clock；有效心跳 0 重排；超核准期限才重排，每次 epoch 遞增，達上限 ERROR(stalled)，累計重試與費用不重設 |
| G05 I/A | test_heartbeat_without_progress_and_waiting_not_stalled | 有心跳無進展按核准門檻；有效人工等待不重排，無限重試 0 |
| G05 I/A | test_local_gpu_full_does_not_block_cloud | 真核准兩 queue/worker；GPU 占滿，合法 cloud run 可執行；機敏 route 不跨 queue；concurrency 符合政策 |
| G05 I/A | test_tester_admission_and_callback_are_deduplicated | 真兩 process 同內測受理、重送 callback、after_restart；快照 Ref 固定，最多一合法 run/結果、無重複測試成本 |
| G06 A | test_original_core_contracts_through_new_engine | CORE-1/2/4、正式六狀態、原四層冪等、FR-CORE-08/09/14/NFR-CORE-04/05；assert 實際走新引擎，不能舊綠冒充 |
| G06 I/A | test_incomplete_graph_never_delivers_done | no snap.next 但缺結果或部分失敗，依契約 PARTIAL/ERROR，DONE-only 下游=0；B12 |
| G06 I/A | test_onprem_retry_new_run_and_original_error_immutable | cloud unavailable，未批准不執行本機；真人重送只一新 run，固定 Ref/route_override，原 ERROR 保留；B10 |
| G06 I/A | test_ui_refresh_repeated_click_and_api_replay_are_safe | F5、重複按鈕、API重送及等待重連；同 key 1 Run/結果/費用、UI 鎖定與可復原，後端不 crash |
| G06 I/A | test_checkpoint_access_and_diagnostic_redaction | 未授權讀取拒絕、假敏感標記在 log/error/SSE/usage/未允許 snapshot 欄位為 0；正常合法資料仍可續跑，B10/B11 |

### 6.3 執行順序（未執行）

先核可 isolated checkout SHA、Python/uv、依賴 lock 和 fixture，全程 fake/scripted；清除真 Key、dotenv（啟動可能 find_dotenv），封鎖外部 transport（SDK、tools、tester），使用臨時資料 DB、獨立 broker namespace。collect-only 也可能載入 conftest/app，因此隔離在收集前完成。

```bash
# 核可 MVP checkout 的 repo 根目錄；既有測試範例
git rev-parse HEAD
uv run --project _import/idea2poc/backend python -m pytest --collect-only -q \
  _import/idea2poc/backend/tests/test_flow.py \
  _import/idea2poc/backend/tests/test_c3_runs.py \
  _import/idea2poc/backend/tests/test_mvp_contract.py \
  _import/idea2poc/backend/agents/common/tests/test_cost_accounting.py
# fixtures/transport 審查完成才執行：
uv run --project _import/idea2poc/backend python -m pytest -q -rs \
  _import/idea2poc/backend/tests/test_flow.py \
  _import/idea2poc/backend/tests/test_c3_runs.py \
  _import/idea2poc/backend/tests/test_mvp_contract.py
```

新增 case 實際落在確認過的檔案後才加入命令。PG/Celery fixture 及依賴尚未核准，不提供假裝已存在的實作入口或可執行 PostgreSQL 命令。順序：baseline→W4 mock PoC-A→W5 test DB/真 process PoC-B→CORE-3/7 聯合→W7 regression；測前確認原 DB/queue 隔離，停止後只清理自建測試資源。UI 真重整/連按若 pytest 只測 API，不算 UI E2E；需另以現有前端測試/E2E harness 實測並記錄。

### 6.4 PASS／FAIL 與留證標準

- PoC-A：既有 baseline、G01/G02、G04 單程序全部必測過關；尚未證明跨 process，不可標正式完成。
- PoC-B：兩真 Worker 不同 PID、同 test DB/broker、真 kill，G03/G04/G05 與 B03/B05/B06/B08 PASS。只有 SQLite 或 thread 模擬、mock lease 不算 PASS。
- 正式 CORE-6：FR-CORE-14/17/22 與 G01–G06 全核定必測 PASS、0 必測 SKIP，既有 CORE-1/2/4 契約、CORE-3/7 共同驗收、安全與回退均通過，owner 及 PM/SA 簽核。合法豁免需記錄原因、期限、責任人，只代表 demo。
- **立即 FAIL：** 已完成節點重跑、跨 run 串資料、未核可後節點執行、舊 epoch 可寫 canonical checkpoint、相同邏輯效果多筆、unknown 靜默丟失/重送、無界重投、機敏外送、錯誤標 DONE、服務 crash。修正後再跑完整受影響 suite。
- 記錄 base/test SHA、pytest case/exit code、PASS/FAIL/SKIP、fixture、DB/saver/queue 版本、fake transport calls、process IDs、epoch、固定 refs、checkpoint IDs、各 node times/counts、receipt/outbox/結果/費用計數、驗收人。不得將受限原文或真 Key 放報告。

## 7. Migration／切換與小組交付

1. 新版 runtime 以單一核准基準和單任務分支施工；既有 Orchestrator/業務模組由原 owner review。不要把 Alpha 另開第二個服務。
2. 若 SQLite→PG：現有 project→run 對照、graph revision、checkpoint IDs、序列化與 Ref、gate/attempt/receipt、業務 DB migration 先做備份與讀取演練。無法可信轉換歷史 active checkpoint 時先排空或保留舊版唯讀／明確人工處理，不假設可通用遷移。舊 main migration 不直接套 MVP。
3. 切換前停止新受理／費用，等安全位置或核准撤銷 lease，核帳 unknown，保存狀態與快照，確認只一個權威 runtime。回退亦需 fencing，禁止重置已消耗費用、無聲回撥業務版本、重送不明請求；版本不相容時安全停下由 SA 決定。
4. 完成出示 PoC-A/B 報告、異常案例 trace、M01–M12 close evidence、測試結果、API/ADR/SRS/BDD/CLAUDE.md/coverage/部署變更；正式合併需另核准。此次只產出文件，未實作、未開分支、未提交或修改 GitHub。

**建議 Royee 工作定位（待分工確認）：** CORE-6 引擎差距與持久續跑、四層冪等/故障注入 QA；CORE-3 成本和失敗契約與聯合驗收。不重新開發組員現有流程，不搶 CORE-7 queue owner 的施工。

## 8. 固定證據索引

[plan]: https://chatgpt.com/library?file_id=libfile_a65708a6b4348191b9642b91e5c01349&account_id=7ed1e4f9-1306-466a-beb6-6b928028d0d6
[core3]: https://chatgpt.com/library?file_id=libfile_ac9fdc79ecb88191a047b85809b6002e&account_id=7ed1e4f9-1306-466a-beb6-6b928028d0d6
[main]: https://github.com/Zenobia000/ai-product-design/tree/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab
[mvp]: https://github.com/Zenobia000/ai-product-design/tree/c6713eed74fd43430b8ed73c32383340a62be93e
[srs]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/docs/18_srs/00-CORE-core-shared-capabilities.md
[issue6]: https://github.com/Zenobia000/ai-product-design/issues/139
[issue7]: https://github.com/Zenobia000/ai-product-design/issues/116
[alpha]: https://github.com/Zenobia000/ai-product-design/issues/187
[x01]: https://github.com/Zenobia000/ai-product-design/issues/153
[orch]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/orchestrator.py
[graph]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/graph.py#L1067-L1127
[node]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/graph.py#L40-L135
[gate]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/graph.py#L330-L360
[regen]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/graph.py#L276-L312
[serializer]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/snapshots.py
[startup]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/main.py#L50-L63
[accounting]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/db.py#L431-L470
[tester]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/testing/runs.py#L125-L197
[testerrestart]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/testing/runs.py#L478-L494
[runner]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/runner.py#L56-L85
[flowtest]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/tests/test_flow.py
[c3test]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/tests/test_c3_runs.py
[contracttest]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/tests/test_mvp_contract.py
[costtest]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/agents/common/tests/test_cost_accounting.py
