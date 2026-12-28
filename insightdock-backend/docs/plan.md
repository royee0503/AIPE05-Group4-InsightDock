# InsightDock｜Agent #0 與 CORE-3／6／7 整合評估計畫

**小組討論稿 v0.5 · 2026-12-28 · MVP Architecture Reconciliation（MVP 架構對齊）· 修訂 r1**

修訂 r1（仍為 v0.5）：補充固定 SHA 的細部靜態審查 M01–M12、修正跨 Worker／核帳與 checkpoint 語意，並同步 CORE-3 v0.3、CORE-6 v0.1。風險不是已發生事故；所有驗收尚未執行。

**狀態：唯讀審查／待小組決議；未獲開工或合併授權；未執行測試。**

> **v0.5 生效範圍：本文件前半部是本輪建議，取代 v0.4「直接以 main 舊 Core 為唯一施工基準」及其固定實作順序的建議。後半部完整保留 v0.4 作歷史附錄，原需求編號、七種計費情境、方案 B、兩階段 PoC、驗收與回退精神不變；附錄的舊路徑、分支進度及開工順序不得直接用於新版 MVP。**
>
> **不重複造輪子：先確認正式目標架構，再補齊既有 runtime 與 CORE SRS 的差距。不要另建第二套 Orchestrator、Model Gateway、預算帳或狀態權威。**

## 0.1 本輪決策摘要（供小組會議）

1. **暫停依 v0.4 在舊 Core 路徑實作正式功能。** `feat/mvp-merge` 已明確移除舊 demo 後端與部署檔，並改以兩個匯入元件組裝新 MVP；但本輪未見該分支已合併至 main 的證據。
2. **保留 CORE-3 實作需求，改為差距補強。** 新 MVP 已有用量帳、預算閘、行程內並行保留、逾時、有限重試、未知費用補記等功能；缺口以契約、跨行程、硬上限／軟上限政策、故障恢復與敏感資料路由驗收為主。
3. **保留 CORE-6 實作需求，改為引擎評估與續跑驗收。** MVP 已有 LangGraph、SQLite checkpoint、人工 interrupt、resume/retry、歷史快照；不再從零寫同功能。PostgreSQL、run_id 級隔離、版本鎖定、冪等、跨行程續跑、六狀態相容須另核對。
4. **CORE-7 由相應 owner 協作。** 新舊架構均不可假設 Celery/Redis、雙佇列及心跳重排已通過正式驗收。先約定 dispatch、lease/fencing、heartbeat、重投上限與模型計費的共同契約。
5. **建議 Royee 改以 CORE-3／CORE-6 補強、契約測試及整合驗收為主要候選工作，不預設認領完成。** 與現有 Orchestrator / LLM / tester owner 協作；原 Alpha 作參考及測試來源，禁止整庫搬入或無授權改組員程式。

### 本次會議必填決議

| ID | 議題 | 建議（未定案） | 決議／負責人 |
|---|---|---|---|
| D5-01 | 正式開發基準 | 若小組確認 MVP 為後續 runtime，選該分支核可的固定 SHA；否則保留 main 舊 Core 路線。兩者不可同時當唯一權威 | ＿＿ |
| D5-02 | 開工及文件規劃期 | 明確由決策者解除限制；分開核准唯讀、PoC、正式遷移及合併 | ＿＿ |
| D5-03 | CORE-3 / CORE-6 / CORE-7 分工 | Royee 候選：CORE-3 成本與失敗契約、CORE-6 續跑／冪等驗收；既有模組 owner 保留業務流程維護，CORE-7 owner 管任務基礎設施 | ＿＿ |
| D5-04 | 預算語意 | 決定 project/run 雙預算是否需同時限制；Hard Cap 或容許最後一筆超支的 Soft Cap；判定額度是否算在總上限內 | ＿＿ |
| D5-05 | 正式狀態與資料契約 | 是否維持 ADR-004 的六種 RunStatus、Ref/Envelope、四層冪等、路由鎖定、通知；如要改，先由 PM/SA 核可 ADR/SRS/API/BDD 同步 | ＿＿ |
| D5-06 | PostgreSQL 與執行器 | 是否維持 ADR-002、ADR-006 的 PostgreSQL checkpoint、Celery＋Redis、local_gpu/cloud；若 MVP 先留 SQLite，明訂只是階段性豁免與驗收界線 | ＿＿ |
| D5-07 | 安全與測試 | 機敏／未知資料不外送；Mock、隔離測試資料庫、無付費模型；正式 live 驗收另核准支出 | ＿＿ |
| D5-08 | 整合與回退 | 新分支命名、owner 審查、停止舊工作、切換與回退條件；不直接 merge MVP | ＿＿ |

未決 D5-01／02／03 時，只做唯讀及文件；未決 D5-04／05／06 時，不改共享 Model/Run/DB API 或做正式 migration。

---

## 0.2 2026-12-28 唯讀基準及架構差異

| 項目 | main | feat/mvp-merge |
|---|---|---|
| 固定 HEAD | [d9a9c564][v5-main] | [c6713eed][v5-mvp]（台灣時間 12/28 13:50） |
| 比較關係 | 共同祖先即 main HEAD | ahead 764 / behind 0；含匯入的 commit 歷史 |
| 後端 | `backend/src/insightdock/` | `_import/idea2poc/backend/` |
| 資料 | PostgreSQL port 或記憶體替身 | SQLite 業務 DB ＋分離的 LangGraph SQLite 快照 |
| 編排 | RunService＋應用層狀態機 | Project-level LangGraph、ThreadPoolExecutor、project_id lock |
| 模型 | Core ModelGateway | `agents/common/llm.py`、`llm_tools.py`（共享預算入口） |
| 內測 | PREC handler | `_import/product_hatcher` 獨立 tester；後端 testing/agent_steps 路由 |
| 部署 | docker-compose.yml | [compose.yaml][v5-compose]（tokens/backend/preview/tester/frontend），[compose.real.yaml][v5-real] |
| CORE SRS | [v0.2][srs] | [同一 blob][v5-srs]（SHA `7c63c0143a81afb20f064cf35e17c7de6ee66c99`，CORE-3/6/7 仍未開始） |

**根本變更證據：** [b82fcea4][v5-removal] 的 commit 訊息明確移除 previous demo backend、frontend、compose；並說它們保留在 `archive/insightdock-demo-2026-12-25`。本輪未獨立解析該 tag 指向的 commit；需於切換前確認。MVP 根目錄沒有舊 backend，取而代之的是新版 Compose 指定的匯入路徑。原來的 [CLAUDE.md][v5-claude] 與 [component-coverage.md][v5-coverage] 仍主要描述舊架構，不能作目前 MVP runtime 的完成度證明。

最近提交聚焦 Persona 放棄／阻擋判定、遺失回覆、金額驗證、分析／結案報告；MVP 目前看起來進入功能串接及除錯，而非全面驗收。比較 API 只回傳前 300 個差異檔案，本輪另查根目錄、部署、核心入口及測試，未逐一審查 764 個 commit；未跑 pytest、Node 測試、Docker 或真實模型。未查到該分支的 PR 或 Actions run（並非證明任何本機測試沒跑）。開工時重查 HEAD、PR、工單、分工與測試紀錄。

### 新版整合矩陣（取代 v0.4 舊入口作為 MVP 路線的第一輪候選）

| 元件 | 已確認入口 | 同舊規格的關係 | 建議操作 |
|---|---|---|---|
| 0→1 Agent | `backend/agents/{pm,research,persona,uiux,dev}`，`app/graph.py` build_graph | PM 澄清→研究→Persona→證據及 MVP gate→UIUX→build/verify→trial/deliver；並非一對一 SRS 模組 | 沿用；SRS 映射找各 owner 核准，不重寫 |
| 0→1 Orchestrator | [app/orchestrator.py][v5-orch] start/resume/retry/reopen/state_at/has_snapshot | 已有 #0 類功能；project_id 而非 run_id | 優先評估沿用及 adapter；不可同時啟用 Alpha 的獨立 Orchestrator |
| 人工把關 | [app/graph.py][v5-graph] interrupt、gate_node；Orchestrator._settle | 已有真正 interrupt 與 waiting 狀態 | 補現行版本、核可者、時間、重複送出契約測試 |
| 1→100 內測 | [app/testing/runs.py][v5-runs] start/stop/resume/analyze/after_restart；[agent_steps.py][v5-steps] | 已有 run 級的版本、預算及分析；另外一條執行路徑，不是 0→1 LangGraph 的同一 graph | 先確認是否以既有 tester 為主，勿重寫瀏覽器測試；測試 run 與 CORE Run 映射不可直接假定相同 |
| 改版與結案 | `app/iteration/{changes,closing,fork,site_edit}.py`、`app/lifecycle.py` | 改版及交付流程候選 | 由 owner 確認真人採用決策、追溯及撤回的對應，不以 UI 或流程存在代替 US 驗收 |
| 模型與預算 | [llm.py][v5-llm]、[llm_tools.py][v5-llmtools]、[budget.py][v5-budget]、[usage.py][v5-usage] | 有 LLM 功能、預算、成本資料與事件 | CORE-3 先共用此入口與帳，補政策／持久化／路由，不另建平行 gateway |
| DB 與 checkpoint | [db.py][v5-db]、[snapshots.py][v5-snapshot] | SQLite 及 SqliteSaver；ADR-002 原要求 PG、run_id、獨立 schema | 選定正式 store 之後才做遷移；不雙寫兩套權威 DB |
| 前端、部署 | frontend/src/features/{start,discovery,testing,iteration}；[deploy/README.md][v5-deploy] | 新 API 及使用狀態已串接，舊 front API 不必然相容 | 先凍結 OpenAPI 與 UI 錯誤碼契約；保留網路隔離 |

所有表中 `app/`、`agents/` 都相對於 `_import/idea2poc/backend/`。舊分支 GUIDE/DLVR/HONG 等的詳細盤點保留於附錄；本輪未確認它們是否以相同契約接進新版，不能依歷史矩陣宣稱已整合。

### 0.2.1 細部問題清單（r1 補審，M01–M12）

以下是相同固定 MVP SHA 的局部靜態審查。P0＝正式付費／跨 Worker 上線前必須解決或由 SA 證明已有等效防護；P1＝正式換軌前驗證。M 編號為追蹤問題，B/G 為驗收 ID；不宣稱已重現事故、不預設修法已核准。

| ID／優先 | 實際程式證據 | 風險與處理方向（待驗證／決議） | 工作包／驗收／協作者 |
|---|---|---|---|
| M01 P0 | [main.py L50–63][r-main] 啟動即 book_cut_off 且標 running project 中斷；[db.py L456–462][r-cutoff] 批量補記／刪除在途 | 新 Worker 啟動可能誤處理其他活 Worker 的任務及費用；改為 dead lease fencing 後按 attempt 恢復，禁止全域 sweep | W3b/W5；B06/G03/G05；DB、CORE-7 |
| M02 P0 | [db.py L431–470][v5-db-usage] add_usage/landed 分操作；[llm.py L927–1009][v5-hold] Hold 使用 UUID；未證實每次 provider attempt 有穩定獨立帳鍵 | crash window／重試可能重扣或失去明細；logical call 與實際 attempt 分離，唯一帳鍵、冪等結算／未知費核對 | W3b/W5；B05/B06/G04；LLM、DB |
| M03 P0 | [Hold.before][v5-hold] 最後一筆放行；[budget.py][v5-budget] project/run 與 judge +20% | cap＝0、跨 scope、跨行程和最後一筆上限須定義；不可假設 0 代表停付費或無限額；依 D5-04 測預算原子性 | W3a/W5；B01–B04；LLM、PM/SA |
| M04 P0 | [runner.py L56–85][v5-runner] timeout/Future.cancel | 已執行 thread 可能仍在跑；舊 epoch 不得新送、提交副作用或 canonical checkpoint；已發費用仍須核帳 | W3c/W5；B07/B08/G05；CORE-6/7、LLM |
| M05 P0 | [orchestrator.py L19–45][v5-orch] project lock、thread_id=pid、SQLite 與 threadpool | process-local lock 不是跨 Worker 排他；同 project 不同 run 可能串 checkpoint；選 run_id、固定 graph revision、分散式 lease 和 checkpoint fencing | W4/W5；G02/G03/G05；Orchestrator、CORE-7 |
| M06 P0 | [graph.py L40–135][r-node] agent_node 在 return 前寫 artifact/task、訊息／事件；usage context 僅傳 pid/agent/tid | checkpoint 前 crash 可能重複副作用與成本；持久 node visit key、effect receipt、唯一結果、outbox 及文件 manifest；不可只靠 checkpoint | W3b/W4/W5；B06/B08/G04；Orchestrator、DB/LLM |
| M07 P0 | [graph.py L330–360][r-gate] gate interrupt；mark_checkpoint_applied 先於 apply/節點 checkpoint | 決策標 applied 後故障可能漏套用或重做；accepted/applied/advanced 分離、交易化 effect receipt 與 durable dispatch，過期 Ref／actor 檢查 | W4/W5；G01/G02/G04；流程、DB |
| M08 P1 | [orchestrator.py][v5-orch] _settle 依 snap.next；retry/resume/reopen 分路；[graph.py L276–312][r-regen] regeneration | 無下一節點不必然是合法 DONE；歷史 reopen／重新生成是新邏輯 generation，與 crash retry 不同，不得沿用舊副作用鍵；兩種操作均需授權 | W4/W7；G02/G04/G06/B12；流程、Core |
| M09 P0 | [usage.py L38–55][v5-usage] 原始輸出、[graph.py L40–135][r-node] 例外/traceback；graph state 含輸入、回覆與 artifact；[snapshots.py][v5-snapshot] serializer | 可能留存受限原文、錯誤或快照；驗資料分級、最小化、加密/ACL/保留及日誌遮罩；不要因 serializer 有設定即認定安全 | W3/W4/W7；B10/B11/G06；安全、DB |
| M10 P0 | [usage.py][v5-usage] try_register_sink 捕捉例外；[llm.py][v5-llm] Hold._list 的 journal 缺失分支；[main.py][r-main] dotenv | 查證 sink/journal 不可用時所有付費入口 fail-closed；KEY/環境清理＋transport 隔離，不能只設 LLM_MOCK | W2/W3a；B09/B11；LLM、QA |
| M11 P1 | [testing/runs.py L125–155、179–197][r-test-run] 版本快照、_watching 與 CAS resume；[after_restart][r-test-restart] 向 tester 查詢 | 保留現有內測版本/CAS/外部 tester 回復；不同流程不可強塞進 0→1 graph。驗跨 process admission、重複 callback 與同一成本權威 | W4/W5/W7；B03/G02/G05/G06；tester、CORE-7 |
| M12 P1 | [CLAUDE.md][v5-claude]、[coverage][v5-coverage] 與實際 MVP 路徑不符；[SRS][v5-srs] 舊切片進度 | 容易重複認領／錯用舊測試或宣布已完成；決策後同步文件、狀態映射、owner、PR，保留歷史基準 | W0/W1/W7；G06；PM/SA、QA |

**跨文件追蹤：** CORE-3 v0.3 主接 M01–04、M09–10 與 M06/M11 計費邊界；CORE-6 v0.1 主接 M05–08、M11 及 M01/M04/M09 的續跑、安全邊界；M12 全組。每個 M 結案附固定 test SHA、case、結果、owner；待驗證不得標已修復。若先做 SQLite demo，只能結案其實際覆蓋子項。

## 0.3 CORE-3：從重做功能轉為補強和驗收

| FR | 既有證據（靜態） | 剩餘工作／建議 owner |
|---|---|---|
| FR-CORE-10 | Orchestrator.retry 呼叫 graph.invoke(None)，錯誤事件及 retry；runner timeout | 驗已完成節點不重跑、可人工替代且不阻斷後續；Royee＋流程 owner |
| FR-CORE-12 | 模型 fallback、重試機制及容器測試隔離；不能當成機敏路由 | 敏感／未知資料 fail-closed，只能地端；地端故障不得雲端，人工結果標記；模型 owner＋資料負責人 |
| FR-CORE-13 | budget.py 專案及輪次，llm.Hold，usage sink、llm_in_flight | 跨 process 原子保留、未知費用核帳、單一成本權威、每實際 attempt 的穩定 ID 與 route；Royee＋DB／LLM owner |
| FR-CORE-16 | 內測 persona / task 結果、completed/failed/paused_budget | 各未達項原因、PARTIAL 不可視為 DONE，回歸正式下游決策保護；tester＋Core owner |
| FR-CORE-19 | SSE error、budget_exceeded、run_paused | 不能把 SSE 當永久通知；補持久、全體專案成員各一次、可離線查看、僅 ID／代碼、授權與去重；Core/前端 owner |
| FR-CORE-21 | 有模型 fallback，尚未確認手動 route_override 新 run | 雲端不可用僅人工觸發新地端 run，保留原 ERROR、操作者、retry_of；模型 owner／CORE-6、7 協作 |

### 成本控制：勿重複做已有機制

- [llm.py L927–1009][v5-hold] 的 Hold 已利用 Condition 做行程內 reservation；尚未覆蓋跨行程／跨 Worker。
- `Hold.before()` 當沒有其他在途請求時可放行最後一筆，故設計是「最多最後一筆超支」而非嚴格 hard cap；[test_cost_accounting.py][v5-cost-test] 明確有此測項。SRS 要求達案預算後停止新增計費，硬上限更嚴格，是本提案待決政策（不是已核可的 SRS 變更）。
- [budget.py L31–72][v5-budget] 內測上限與專案上限分開，判定額度預設 +20%（JUDGE_EXTRA），要決定是否納入專案總額，避免兩套 scope 不相加。
- [db.py L431–470][v5-db-usage] 有在途 journal、未知成本及重啟補記；`add_usage` 與 `landed` 位於分開 DB 操作，程序在兩者之間中斷有重複核帳風險，須用測試重現而非宣稱已發生。request key 需對應 usage 唯一鍵，核帳與移除 reservation 同交易，或實作可冪等 reconcile。
- [runner.py L56–85][v5-runner] Future timeout/cancel 不保證正在跑的 thread 終止；retry 或重投需 lease/fencing、舊 attempt 不得繼續發新請求或提交結果（已送出的 provider 費用仍需核帳）。
- [usage.py L38–55][v5-usage] 可保存原始模型輸出供重現。須驗 NFR-CORE-03（日誌及使用紀錄不得包含受限制內容），不能依「有遮罩函式」就宣稱合規。
- `llm.py` 的失去回覆上限一次再問、LiteLLM `num_retries=0`、`compose.real.yaml` 的 LLM_MAX_RETRIES=1 值得沿用；仍需跨整次 run/attempt、fallback、工具回合、Worker 重投的總上限及 deadline。注意明確的 provider 失敗與「已送出但回覆遺失」不同。

### 提議架構（需 D5-04／05／06 核准）

若選 MVP 路線，**擴充既有 llm / llm_tools 的共用 budget provider 與 journal，不建立第二 ModelGateway runtime**。若 SRS 需要 Core port，將 port 作為該共用層的唯一 facade／adapter，由既有 provider 實作；不得繞過任何預算或路由檢查。

一次 attempt：固定 project/run/node/round/call_key/attempt_id、執行 epoch 及資料分級路由 → 在權威 store 交易中檢查 settled actual＋尚未結算 reserved／unknown exposure（同一 attempt 只計一次）＋本次 worst-case cost → reserve（Hard Cap 時放不下直接拒絕；Soft Cap 須執行核准界線）→ 外部呼叫一次 → 同交易結算／更新 unknown 與 reservation → 回傳結果或可追溯錯誤。已確定失敗且未計費才釋放；timeout 或 crash 先標 unknown 並按核准政策保留成本。禁止用重新送出請求當成核帳方法。provider 未提供冪等或查詢時，不承諾 exactly-once billing；驗收聚焦可控的送出、持久記帳與不重複結果。

## 0.4 CORE-6：保留既有 LangGraph，優先驗收

[orchestrator.py L19–45][v5-orch] 使用 SQLite 的分檔 checkpoint、ThreadPoolExecutor(max_workers=8)、project lock、thread_id=pid、recursion_limit=100。[graph.py L1067–1127][v5-graph] 已串接完整業務 graph；interrupt 見 L239、L344。主入口啟動時將 running project 標成 failed 並批次補記在途費用（M01，不能原樣套用多 Worker），使用者可 retry；內測 `runs.after_restart()` 會向 tester 核對仍存在的 run；兩種復原路線不同，不能當成通用的跨 Worker 自動重排。

| 契約 | 現況 | 核准後工作 |
|---|---|---|
| FR-CORE-14 人工 interrupt | 實作存在，waiting project | 驗操作人、時間、指定版本核可與重送，不佔 Worker；沿用原 graph 及 gate |
| FR-CORE-17 持久續跑 | SQLite SqliteSaver，project_id thread；retry/resume/reopen | 同一 project 多次 run 的 checkpoint 身分策略；若維持 ADR-002，採 run_id、PG checkpointer、獨立 schema；固定 input_refs，已完成節點不重跑、副作用冪等 |
| FR-CORE-22 換軌相容 | project: created/running/waiting/delivered/failed，內測另有 paused_budget/completed/stopped/failed 等 | 明定正式六狀態投影／映射（特別是停止、PARTIAL、BLOCKED_BUDGET）；不得直接合併狀態列舉或假造核可 |
| 跨 Worker 安全 | process-local lock/threadpool | 建立分散式執行權與 fencing，CORE-7 負責派送；Run 表是對外狀態／執行權威，checkpoint 是流程續跑位置；副作用 receipt 與 ledger 為各自權威；所有 canonical checkpoint 寫入受 epoch fencing，不假設 PG saver 自動提供；避免雙引擎雙寫 |

**兩階段 PoC 改版：**
- **PoC-A（既有引擎驗證優先）**：若選 MVP，隔離 checkout／Mock runner，以既有 LangGraph 實作三節點測試或最小既有 graph 的替身節點；測 interrupt/resume、失敗 retry、重複 submit、同 project 不同 run 隔離；先量測和補現有測試，非建立第二個正式引擎。
- **PoC-B（跨行程/持久化）**：只有 PoC-A 通過且 D5-06 核准才做。隔離 PostgreSQL／checkpoint schema、依決議採 CORE-7 目標 Worker，終止第 2 節點的 Worker（先測安全未送出位置）、重啟／重投，證明第 1 節點只執行一次；可恢復情境結果物件與無故障等價；已送且費用未知時先停於核帳／人工政策，不盲目重送，原 input_refs 版本固定，舊 lease 不可寫入。若只核准 SQLite MVP，不宣稱 PG/Celery 需求完成，另列豁免及技術債。
- Alpha 的 graph pattern、暫停／續跑、測試思路及失敗情境可參考；不搬 Alpha 的記憶體 run mapping、假模型、dispatcher、ledger 或第二套狀態。原 v0.4 方案 B（core 定義 port / platform 實作）保留為正式契約候選，不直接套用到 MVP 尚未核可的目錄布局。

## 0.5 開發工作包、先後及責任邊界

| 順序 | 工作包 | 交付／退出條件 | 建議主責（待認領） |
|---|---|---|---|
| 0 | 基準與分工鎖定 | D5-01/02/03、固定 HEAD、owner 提供可用 API 及目前測試結果；重查 #139/#116/#187 及 CORE-3 工單 | PM/SA/全組 |
| 1 | 兩套契約對照 | MVP OpenAPI、狀態、版本、模型路由、project/run 成本 scope 對照 ADR/SRS；缺口／豁免清單 | Royee＋各 owner |
| 2 | 建立紅燈測試 | 重用現有測試與 mock；補本節矩陣未覆蓋案例，明確預期結果；不先改 runtime | Royee／QA |
| 3 | CORE-3 局部防護 | 依核准政策修既有預算入口、call/attempt 識別、超時與核帳；單行程及模擬跨行程測試 | Royee＋LLM/DB owner |
| 4 | CORE-6 PoC-A | 既有 graph 的 interrupt/retry/reopen、版本、冪等通過；確定是否擴充既有 engine | Royee＋Orchestrator owner |
| 5 | CORE-6/7 PoC-B | PostgreSQL checkpoint、跨行程重投與 fencing、雙佇列/心跳協調；不得假定已具備 | CORE-6/7 owners＋Royee |
| 6 | CORE-3 完整政策 | 持久通知、人工/地端重試、PARTIAL 下游保護、多 Worker 成本核帳；依賴步驟 5 的工作不得提前宣稱完成 | CORE-3 owner＋產品/前端 |
| 7 | 換軌回歸與合併審查 | 正式 CORE-1/2/4 原契約及 FR-CORE-22、兩條產品路線與安全邊界全數驗收；PM/SA sign-off 才提出 PR | QA、各 owner |

步驟 3 的低耦合測試、防護設計可與 PoC-A 平行，但 CORE-3 完整驗收依賴 CORE-6／7。候選 A（MVP 作基準）：優先在已核可的 MVP SHA 的獨立分支改既有實作；候選 B（main 作基準）：沿用附錄 v0.4，將新 MVP 程式視為參考/adapter 候選，不直接合併。雙方都不是本文件授權的操作。

## 0.6 QA 驗收矩陣（提案，尚未執行）

現存 MVP 相關測試： [test_flow.py][v5-flow-test]、[test_budget_real_llm.py][v5-budget-test]、[test_cost_accounting.py][v5-cost-test]、[test_mvp_contract.py][v5-contract-test]、[test_c3_runs.py][v5-c3-test]。檔案存在不等於本輪 PASS；其中 test_c3_runs 是匯入專案的 C3 內測階段，**不是 InsightDock CORE-3 的驗收證書**。

| ID | 測試情境 | PASS 標準 |
|---|---|---|
| B01 | 預算已達上限、再發模型請求 | provider 呼叫數為 0；返回明確阻擋狀態／錯誤碼；純人工操作可繼續 |
| B02 | 同 project 多 thread 並行，剩餘預算只容一筆 | Hard Cap：所有 settled＋reserved ≤核定上限；Soft Cap：只容核定的一筆或額外判定額度，總超支有界 |
| B03 | 同 project 不同 Worker/不同 process 同時 reserve | 不可各自放行；持久帳的原子 transaction、唯一 attempt 鍵；依 D5-04 核定政策驗證 |
| B04 | project / run / judge scope | 在各自與總額政策下扣帳一致；judge 不可無限制繞過預算 |
| B05 | 回覆遺失／成功回覆無 usage／provider 已可能計費 | 保留未知／保守估算，不當 0 元；有限重試，舊 attempt 不消失 |
| B06 | reserve 後崩潰、usage commit 後 journal 未移除、重啟兩次 | 每 attempt 恰一份權威 exposure（可 reconciliation），不重複補扣；活 lease 不受重啟掃描，未知費不得靜默釋放 |
| B07 | SDK、fallback、工具回合、Worker 重投連續錯誤 | 全流程上限、deadline 可控；provider 呼叫數符合核定上限；不無限迴圈 |
| B08 | timeout 後立即 retry、舊 thread 延遲完成 | 舊 attempt 不能發新計費請求或提交晚到結果；先前已付費正確入帳 |
| B09 | 帳本不可寫／讀不到 | fail-closed，未取得合法 reservation 不打 provider |
| B10 | 敏感或未知輸入，地端失敗／重試；雲端失敗 | 機敏外送 0 次；只有人工批准才產新 onprem run，原 ERROR 保留，無自動跨路由 |
| B11 | ERROR/BLOCKED_BUDGET/PARTIAL 重複事件、使用者離線 | 每位授權成員每次 failure 唯一持久通知；無受限內容、正確狀態與連結 |
| B12 | 不完整結果及人工替代 | PARTIAL 列出原因、不觸發 DONE-only；manual 作法有來源且不依賴失敗 AI 結果 |
| G01 | 三節點中人工 interrupt，核可前／後 | 後續節點未提前執行、Worker 釋放、核可有版本與操作人；核可後續跑 |
| G02 | 重複核可、重複提交、過期核可 | 同 request key 只一份結果；過期版本阻擋；不同 run 不串 checkpoint |
| G03 | Worker 於節點 2 終止、重啟或重投 | 節點 1 執行次數仍為 1；安全中斷位置節點 2 續跑，結果數等同正常路徑；已送出未知費用依 B05/B06 停止盲重送 |
| G04 | 過程新增輸入版本；已寫結果但 checkpoint 未提交 | 續跑沿用原 input_refs/graph revision；重投不重複副作用／模型 attempt 紀錄，gate 已受理未套用可復原，舊 epoch 無法覆寫 canonical checkpoint |
| G05 | 心跳消失／有心跳但無進展、local_gpu 佔滿 | CORE-7 依核准門檻重排／終局 stalled；cloud 不受 GPU 阻擋；重投有界 |
| G06 | 引擎換軌與前端重新整理／多次點擊／API 重送 | 六狀態、四層冪等、CORE-1/2/4 行為回歸全 PASS；服務不崩潰；同 request key 不產生多份結果／費用 |

**測試策略：** 先 Mock／scripted AI，清除真 Key 及 dotenv，再以 transport 與網路隔離阻斷任何 real provider；只限隔離工作區與臨時 DB，使用受控測試替身與可控時鐘。MVP 路線可由 owner 確認下列候選命令及依賴後本機執行，非本輪執行結果：

```bash
# MVP 分支隔離工作區；先確認測試 conftest 的假模型隔離
uv run --project _import/idea2poc/backend python -m pytest -q \
  _import/idea2poc/backend/tests/test_flow.py \
  _import/idea2poc/backend/tests/test_mvp_contract.py \
  _import/idea2poc/backend/tests/test_c3_runs.py \
  _import/idea2poc/backend/agents/common/tests/test_cost_accounting.py
# test_budget_real_llm.py 先由 owner 確認所有 provider mock / 無按量 API 呼叫，再加入
# 部署配置唯讀驗證（確認依賴）；不需啟動容器
python -m pytest deploy/test_compose.py
```

跨行程 PostgreSQL/Celery 測試要在核可 PoC-B 後新增及執行；不要把 thread 模擬當成 process kill 實證。舊 main 的測試位置只適用候選 B（附錄 §5）；正式 CORE-1/2/4 契約對新 MVP 需做轉接或重建測試 harness，不可刪除原驗收項目來通過測試。任一服務崩潰、費用無界、機敏外送、重複結果或錯誤標 DONE：**FAIL，退回修正再驗**。

## 0.7 切換、回退及文件同步

- 不在 main 或 feat/mvp-merge 直接開工；需小組核准另建個別工作分支，固定 base SHA，清楚單任務與 owner，禁止直接 merge/rebase 他人分支。
- 如採 MVP，先對舊 Run/Ref/API 與新 project/checkpoint/test run 建立對照；決策者核可契約改版前維持規格要求。確認舊版歷史 tag、備份、測試資料庫及既有 working branch。
- 未核准遷移，不把舊 PostgreSQL 與 MVP SQLite 強行雙寫，不混用 checkpoint identity，不改共享契約。正式遷移前需對照資料、狀態、版本、權限、帳本及未知費用；明定進行中任務停止/排空與回退程序。
- 回退不得重送未知是否已計費的請求；先核帳和撤銷 lease，保存 checkpoint 與事件，確認新舊執行器僅有一個活躍。
- 文件規格須由權責人同步 SRS/ADR/API/BDD、WBS、部署文件、CLAUDE.md 及 integration coverage，並正式更新 Issue；本輪不修改 GitHub、不更新工單、不提交 PR。
- 同步修訂 [CORE-3 實作計畫][v5-cost-plan] v0.3，並產出 [CORE-6_Implementation_Plan.md v0.1][p6]；兩者以本修訂為準，舊路徑與無 reservation 的描述僅適用歷史 main。v0.4 的 7 種成本反例與舊矩陣完整保留在下方。

## 0.8 本輪程式碼與文件證據索引

以下連結固定 SHA，除比較頁外不追隨分支 HEAD。

[v5-main]: https://github.com/Zenobia000/ai-product-design/tree/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab
[v5-mvp]: https://github.com/Zenobia000/ai-product-design/tree/c6713eed74fd43430b8ed73c32383340a62be93e
[v5-removal]: https://github.com/Zenobia000/ai-product-design/commit/b82fcea49802dcc32884346be425c2df52391dfa
[v5-compare]: https://github.com/Zenobia000/ai-product-design/compare/main...feat/mvp-merge
[v5-srs]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/docs/18_srs/00-CORE-core-shared-capabilities.md
[v5-claude]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/CLAUDE.md
[v5-coverage]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/docs/integration/component-coverage.md
[v5-compose]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/compose.yaml
[v5-real]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/compose.real.yaml
[v5-deploy]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/deploy/README.md
[v5-orch]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/orchestrator.py
[v5-graph]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/graph.py
[v5-db]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/db.py
[v5-db-usage]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/db.py#L431-L470
[v5-snapshot]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/snapshots.py
[v5-llm]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/agents/common/llm.py
[v5-hold]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/agents/common/llm.py#L927-L1009
[v5-llmtools]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/agents/common/llm_tools.py
[v5-budget]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/budget.py
[v5-usage]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/usage.py
[v5-runner]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/runner.py#L56-L85
[v5-runs]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/testing/runs.py
[v5-steps]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/testing/agent_steps.py
[v5-flow-test]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/tests/test_flow.py
[v5-budget-test]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/tests/test_budget_real_llm.py
[v5-cost-test]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/agents/common/tests/test_cost_accounting.py
[v5-contract-test]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/tests/test_mvp_contract.py
[v5-c3-test]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/tests/test_c3_runs.py
[r-main]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/main.py#L50-L63
[r-cutoff]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/db.py#L456-L462
[r-node]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/graph.py#L40-L135
[r-gate]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/graph.py#L330-L360
[r-regen]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/graph.py#L276-L312
[r-test-run]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/testing/runs.py#L125-L197
[r-test-restart]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/testing/runs.py#L478-L494
[v5-cost-plan]: https://chatgpt.com/library?file_id=libfile_ac9fdc79ecb88191a047b85809b6002e&account_id=7ed1e4f9-1306-466a-beb6-6b928028d0d6

[p6]: https://chatgpt.com/library?file_id=libfile_758c9c6d3c6481919baedd6c17130f4d&account_id=7ed1e4f9-1306-466a-beb6-6b928028d0d6

---

# 附錄 A｜v0.4 原始整合評估計畫（歷史快照，完整保留）

**以下為 2026-12-23 的原稿。** 當中以 main 為唯一基準及舊路徑施工的語句只代表當時建議，已由 v0.5 的 D5-01 決策閘門取代；若小組選擇候選 B（舊架構），才以本附錄為起點重新查核。所有舊表及連結保留以便追溯，不是 2026-12-28 的 MVP 實況或開工授權。

# InsightDock｜Agent #0 與 CORE-6／3／7 整合評估計畫

**小組討論稿 v0.4 · 2026-12-23 · 文件規劃期／待小組決議，尚未實作或驗收**

> **以小組 `origin/main` 為唯一整合基準。** 先確認解除文件規劃期的開發限制及小組分工，再核可 PoC-A。 以 PREC 預檢示範三個節點，先用記憶體模擬中斷，確認續跑、人工核可與重複提交的行為。若結果符合預期，再用 PoC-B 驗證 Worker 行程真正終止後，能否從 PostgreSQL 檢查點恢復。
>
> **本次要決定**　是否解除開發限制、誰主責 CORE-6／3／7、先做到哪一階段、處理規格差異的窗口、各模組介面與整合窗口，以及從最新 main 建立哪個獨立工作分支。兩階段都通過後，仍須完成 CORE-6 的契約回歸與跨模組驗收。

**v0.4 修訂摘要**　將 2026-12-23 的 [Integration_Matrix.md v0.1][matrix] 審查結果納入原計畫：同一 main SHA，六個已掛載業務 Service、目前唯一已註冊的 PREC 長任務、已有但未合入的 DLVR／GUIDE／HONG 程式，以及 Alpha 與 Luke 整合界線。新增 §2.4 實際介面矩陣、§3.2 Adapter 原則、§4.3 整合順序、§5.6 模組驗收，並補會議決議及回退範圍。原 v0.3 的方案 B、兩階段 PoC、七種計費反例、CORE-3／6／7 責任與開工限制全部保留。遇到矩陣較概括的說法，以本稿原有 ADR-002 §6、實際契約及兩階段核准條件為優先討論基準；矩陣是技術附錄，不是開工授權。

**v0.3 修訂摘要**　以 2026-12-23 再次唯讀讀取的 main（`d9a9c56`，PR #188）為基準，補入 CORE-3／6／7 逐項程式碼與測試證據、現行 Worker 與契約缺口、ADR／SRS／API 差異、文件規劃期開工條件，以及待小組確認的分工和驗收清單。保留 v0.2 的兩階段 PoC、七種計費情境、架構選項與回退方案。

**v0.2 修訂摘要**　整合 Claude v2 與 Codex 第二輪交叉審查。第 3 節釐清 API 與 Worker 的分工，第 4、5 節拆分兩階段驗證並列出七種計費情境，第 7 節補上進行中任務的回退方式。第 8 節可直接記錄決議。

## 1. 會議先決定這四件事

| 決議 | 建議方案 | 會議紀錄 |
|---|---|---|
| 開工許可（前置閘門） | [CLAUDE.md L7][freeze] 明定文件規劃期；先請小組／決策者明確確認開始開發，未解除前僅作文件與唯讀評估 | 許可＿＿　確認人／日期＿＿ |
| 分工 | Royee 提供 #0 設計與 PoC，與 CORE-6 負責人協作；CORE-3／7 各自認領，不能預設由 Royee 全包 | CORE-6＿＿　CORE-3＿＿　CORE-7＿＿　Royee 角色＿＿ |
| 技術範圍 | 建議方案 B。先核可 PoC-A，PoC-B 需確認隔離測試庫及 Worker 環境。兩階段都不更改正式 PREC 行為 | 範圍＿＿　PREC 窗口＿＿ |
| 分支與協作 | 以開工時重新確認的 `origin/main` 為唯一整合基準，從其 commit 開獨立分支；`royee/backend` 僅參考。現有 `royee/adr-work` 已經透過 PR #188 合入此次 main 快照，不另以舊分支作基底 | 基底 SHA＿＿　工作分支＿＿　D01／CORE-7 窗口＿＿ |

僅同意評估時，交付範圍到本文件為止。核可 PoC-A 不會自動啟動 PoC-B。正式遷移、共用契約變更及合併另行審查。

## 2. 目前掌握的事實

本稿整合 Claude v2、前次 GitHub 唯讀查核與 2026-12-23 追加的 main 原始碼、SRS、ADR、API 草案及測試靜態審查。此次追加審查重新讀取 `main`，HEAD 仍為 [d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab][head]（2026-12-22 14:08 台灣時間，Merge PR #188）。文中程式連結固定在該 commit；Issue／Alpha 資訊為 v0.2 的歷史快照，本輪未重新檢查每個工單或 Alpha。未執行 pytest、未修改 GitHub，不能把測試存在當成此次測試通過。開工時應再核對最新 HEAD。

| 用途 | 版本 | 已確認的範圍 |
|---|---|---|
| 整合評估基準 | [main · d9a9c56][main] | 已有 Run、模型閘道、任務佇列及 PREC 處理器。當時的 [pyproject.toml][py] 要求 Python ≥ 3.12，尚未宣告 LangGraph、Celery、Redis 依賴 |
| 來源 | [royee/backend · 8421ae3][alpha] | Alpha 已有 LangGraph 組圖、人工暫停與恢復。預設使用記憶體檢查點及示範資料。Claude 的 Git 比對顯示兩分支無共同祖先，建議逐項適配，保留原分支 |

### 工單、分工與先後關係

| 工單 | GitHub 標籤 | 交付內容 | 本案需要協調的事項 |
|---|---|---|---|
| [#40 D01][i40] | Wave 1 | Router、handler、物件種類自動註冊 | 確認註冊方式，避免同時修改共用入口 |
| [#116 CORE-7][i116] | Wave 1 | Celery、Redis、雙佇列、心跳與重投 | 對齊何時重投、如何辨認同一次 run、誰負責移除舊復原機制 |
| [#139 CORE-6][i139] | Wave 2 | LangGraph 編排、人工把關、檢查點續跑 | 本提案主要對應 FR-CORE-14、17、22 |
| [#153 X01][i153] | Wave 3 | 遷移 PLAN、TRIA、REDS、CMPR、KICK、PREC、CORE 既有流程 | 待 CORE-6／7 介面確認，再安排模組遷移及全面回歸 |
| [#187 Integration][i187] | 未指定 | Royee 的 Alpha 成果索引及重用評估入口 | 已交叉引用 #139，採用範圍與認領仍由小組決定 |

- 五張卡在查核時皆為 Open，未見個人 Assignee 或留言。#116、#139、#153 的執行角色均為「工程開發2」，審查等級為 R2。角色不能用來判定由哪位組員負責。
- Claude 依任務相依圖列出 CORE-7／CORE-6／X01 為 0／1／2，GitHub 標籤為 1／2／3。本稿採標籤呈現波次。D01 是 CORE-6 的前置工作、X01 依賴 CORE-6／7，這兩項來自任務相依圖，實際日程請小組確認。
- Claude 當時列出 112 個遠端分支，在主線及受查分支的 `backend/` 等路徑未見 CORE-6／7 引擎實作。Alpha 的 LangGraph 位於另一個目錄 `insightdock-backend/`。Codex 在該倉庫查無開放中的 PR。這些資料無法排除本機開發或口頭認領。Claude 依相依圖估計有 19 張下游工單受影響，排程前應再核對。
- [SRS][srs] 的「未開始」對應整個需求切片。主線已有預算閘、模型路由、`PARTIAL` 與人工核可等部分行為，實作前應逐條比對。

### 2.1 CORE 的含義與最新 main 的實際差距

CORE 是共用核心能力（Core Shared Capabilities）；CORE-3、CORE-6、CORE-7 都是 SRS 開發切片，而非 Agent 編號。SRS v0.2 [切片表][slices] 記載首版 3／7：CORE-1、2、4 已完成（原引擎，API 端到端僅記憶體版；PostgreSQL 儲存契約另有歷史驗證）；CORE-3、6、7、8 未開始；CORE-5 延後不計入。**切片未開始不等於程式碼全無。**

| 切片／FR | 新版需求 | main 已確認的程式碼 | 實作差距／驗收 |
|---|---|---|---|
| CORE-3／10 | 失敗節點續跑、人工降級 | [choose_fallback][fallback] 將 ERROR 轉回 RUNNING、儲存並重新入列；manual 終局 | 舊處理器重執行；未具 checkpoint 續跑 |
| CORE-3／12 | 地端故障不得外送、可重試／人工；通知 | [ModelGateway][gw] 路由檢查、[fallback] 不提供改走外部；[test_core3.py L114–132][test3] 驗外部呼叫數為零 | 保留現有規則；新增通知並重測 |
| CORE-3／13 | 路徑、用量、耗時、成本及預算閘 | [ModelGateway][gw] 先檢查專案成本上限，紀錄用量；[execute_next][execute] 映射 BLOCKED_BUDGET | 沿用閘道；新引擎重投、並行與未知扣款仍待驗 |
| CORE-3／16 | PARTIAL 不等同 DONE、逐項列原因 | [Run 契約][run-contract] 驗證 partial_reasons 與 result_refs；[require_done][done] 阻擋非 DONE 下游；[runs.py][partial] 轉移 PARTIAL | 保留；PARTIAL 重試契約待澄清 |
| CORE-3／19 | ERROR、BLOCKED_BUDGET、PARTIAL 主動平台內通知全部專案成員，每人一次、只含代碼與 ID | 受查 [Run 契約][run-contract]、[API][api-actions]、[執行路徑][partial] 未見完整通知物件與通知流程 | 需實作通知、去重、未讀／已讀及權限驗收；不做 Email／Slack |
| CORE-3／21 | 雲端故障後由人按改用地端重試，建立新 run，原 run 保持 ERROR | [available_actions][api-actions] 只有 retry、manual；[fallback API][api-fallback] 無 retry-onprem | 需獨立端點、error_code、route_override、retry_of、任務冪等；不自動切換 |
| CORE-6／14 | LangGraph interrupt() 暫停，核可後續跑 | [resume_run][resume] 比對等待目標、正向決策再入列；[test_run_gate.py][gate-test] 驗暫停與核可 | 舊 AwaitHuman／狀態機；尚非 LangGraph interrupt |
| CORE-6／17 | 完成節點持久化；Worker／服務中斷後接續；輸入版本固定且不重複寫入 | [execute_next][execute] 取 run、依 TaskType 找 handler、呼叫 RunContext；[PREC job][prec] 先查既有報告再呼叫 gateway | 尚未接入 LangGraph／持久化 checkpoint；須做跨行程 PoC |
| CORE-6、7／22 | 換軌後原契約與六狀態、四層冪等不變 | [RunStatus][ops]、[test_runs.py][runs-test] 基礎受理／去重／錯誤狀態測試存在 | 必須在新引擎重跑 CORE-1／2／4；舊引擎測試不代表新版過關 |
| CORE-7／18 | 心跳、自動重排、重排用盡 ERROR | [recover_stalled][stalled] 檢查 updated_at 與待處理 job；[settings.py][settings] 預設 300 秒 | 舊判斷須由獨立心跳機制取代，區分無心跳／無進展 |
| CORE-7／20 | Redis／Celery 分 local_gpu 與 cloud，固定受理路由、限制並行 | [main.py][main-service] 組裝 PostgreSQL 或記憶體任務表；[worker.py][worker] 自製輪詢，只註冊 PREC；[pyproject.toml][py] 無 LangGraph／Celery／Redis 依賴 | 尚未接入新佇列；CORE-6／7 介面須共同設計 |

依 [SRS FR-CORE-10～22][frs]、[ADR-002 §6][adr2]、[ADR-006 §6][adr6]，CORE-3 依賴 CORE-6 與 CORE-7。CORE-6 主要對應 Agent #0 流程編排；CORE-3 是失敗政策；CORE-7 是背景任務派送、心跳與資源控制。Model Gateway 與研究物件儲存仍為共享服務，不應由 #0 複製或繞過。

**具體原始碼與測試反例：**

```python
# core/runs.py L153–159：舊版重試（原 run 重入列）
retried = transition(
    run, RunStatus.RUNNING, error_reason=None, fallback=Fallback.retry,
    progress="重新執行中", updated_at=self._clock(),
)
self._repo.save_run(retried)
self._queue.enqueue(run_id)
return retried
```

```python
# tests/unit/test_run_gate.py L60、64：現有恢復的測試斷言
assert done.status == RunStatus.DONE and trace == ["pre", "pre", "post"]
assert len(pre_results) == 1
```

上述舊測試要求前置步驟重跑、但不重複寫入；新 FR-CORE-17 要求**已完成的前一節點執行次數仍為 1**。不得以刪除舊斷言來宣稱換軌完成；應保留原 handler 路徑的行為測試，另外在新引擎路徑證明新語意（interrupt 所在節點、尚未完成節點本身可能重跑）。

### 2.2 待小組確認的規格差異與開工阻擋

| 編號 | 問題／證據 | 建議處理 |
|---|---|---|
| R-01 | [API 草案 §3.2–3.3][retry-spec] 一處規定只有 ERROR 可 retry，另一處規定 PARTIAL 只重跑失敗節點 | 明定 PARTIAL 是否可重試、端點／狀態轉移及下游保護；未決前不要新增公開契約 |
| R-02 | SRS §6.2 #15、API 草案仍列 checkpoint／狀態歸屬待決；[ADR-002 §6][adr2] 已接受新版方向並給具體規則 | 以當前 ADR §6 為討論基準：同一 PostgreSQL 實例獨立 schema（暫名 orchestration），官方 checkpointer，thread_id=run_id，流程中保留、結束後 30 天清除（假設值）；對外狀態以 Run 表為準、checkpoint 只供續跑、Celery 不持有流程狀態。請架構師同步文件、確認清除／重試政策 |
| R-03 | [ADR-006 §6][adr6] 接受 Redis＋Celery、心跳與雙佇列，舊 [300 秒預設][settings] 仍在 main | 心跳間隔 15 秒、45 秒無心跳、自動重排 3 次、local_gpu 1／cloud 4 均為已接受的假設；實測後調整。無進展門檻未定；注意 API 草案 last_heartbeat_at 與 ADR heartbeat_at 命名需對齊 |
| R-04 | SRS §6.2 #11 指出中斷續跑、心跳、主動通知、分佇列、改用地端重試缺專屬 BDD | 由 PM／SA 與 BDD 負責人補情境或確認可用契約測試替代；不得私自修改 PRD ／ BDD |
| R-05 | [CLAUDE.md L7][freeze] 明定 2026-12-21 起文件規劃期，等開始開發指示才改程式碼 | **開工阻擋**：小組確認解除限制、確認主責及基底前，只能評估、討論、整理文件；PoC 同樣須待許可 |

### 2.3 新版架構的工作切片關係（概念圖，非已實作）

```mermaid
flowchart TD
    API[FastAPI 受理／核可／查詢] --> RUN[Core RunService 與對外 Run 契約]
    RUN --> Q[CORE-7 Redis／Celery 任務派送]
    Q --> LOCAL[local_gpu Worker]
    Q --> CLOUD[cloud Worker]
    LOCAL --> GRAPH[CORE-6 LangGraph 編排／Agent 0]
    CLOUD --> GRAPH
    GRAPH --> CP[PostgreSQL checkpoint]
    GRAPH --> TASK[各模組節點]
    TASK --> GW[Model Gateway]
    TASK --> OBJ[版本化研究物件服務]
    GRAPH --> POLICY[CORE-3 失敗／重試／人工／通知政策]
    POLICY --> RUN
```

每個長流程 run 對應一張 Graph；單筆 CRUD、人工記錄不必進圖。這是責任方向，不是新的部署承諾。Agent #0 不應另維護與 RunService 競爭的狀態，不應直連模型、控制全部業務邏輯，也不能把 CORE-7 的工作自動視為 Royee 的認領範圍。

### 2.4 Integration Matrix v0.1：各組員現有程式與整合邊界（v0.4 新增）

**查核快照**：沿用第二次 2026-12-23 GitHub 唯讀審查（[完整矩陣][matrix]）。該輪 main HEAD 同為 [d9a9c56][head]，分三頁盤點 112 條分支、比較 24 條相關分支、檢查 main 全樹 1075 項（未截斷），讀取主要 routers/services/contracts/handlers/測試及具獨立提交分支的入口。沒有逐一檢查全部 docs/design/chore 分支，也未重新審 Luke 外部個人庫或實際執行程式。本文不再次查 GitHub；開工前須重新核對 HEAD、分支、工單與 owner。

以下狀態 A＝main 有可呼叫入口（不等於正式完成）；B＝分支有實作但尚未整合；C＝main 只有契約、空殼、文件或未證實入口。依 [main.py L88–112][router-main]，已掛載 KICK、PLAN、PREC、TRIA、REDS、CMPR 六個業務 router；依 [worker][worker]，目前只有 `TaskType.precheck` 對應長任務 handler。其餘同步 Service 不必硬塞進 Graph 或新增 TaskType。Adapter 只適配呼叫契約，業務邏輯與權限仍由既有服務負責。

#### 2.4.1 main 的六個 Service 與待接模組

路徑相對於 `backend/src/insightdock/`；HTTP 以 `/api/v1` 為前綴、P=/projects/{project_id}；u/p 為 user_id/project_id；bool 表示 reused 而非成功與否。以下入口為原始碼證據，不是新的介面提案。

| 模組／狀態 | 實際檔案／入口證據 | 輸入 → 輸出 | 依賴與前置條件 | #0 適配方式 |
|---|---|---|---|---|
| KICK / A（SRS 仍未開始） | [modules/kick/service.py L62–108](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/kick/service.py#L62-L108)、[modules/kick/service.py L139–168](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/kick/service.py#L139-L168)；[modules/kick/api.py L95–145](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/kick/api.py#L95-L145) | create_project(u,name,SetupInput,criteria_confirmed,key) → (KickView,bool)；register_setup(u,p,setup,confirmed,key) → (KickView,bool)；edit_setup(u,p,expected_prev_version,setup,confirmed) → KickView | ObjectService、AccessService、ProjectService、clock；真人登錄與確認 | 直連 service；保留 gaps，未 ready 時等待人補齊。HTTP POST /kickoff-projects、P/kickoff-setup、P/kickoff-setup/versions |
| PLAN / A | [modules/plan/service.py L30–95](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/plan/service.py#L30-L95)；[modules/plan/api.py L22–46](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/plan/api.py#L22-L46)、[modules/plan/api.py L80–108](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/plan/api.py#L80-L108) | create_plan(u,p,fields,key) → (PlanView,bool)；get_plan/list_plans → view(s) | ObjectService、AccessService；原型版本 Ref、測試計畫欄位驗證 | 直接使用 PlanService；只讓 complete plan 接 PREC。POST/GET P/test-plans |
| PREC / A（模型替身＋種子 trace） | [modules/prec/service.py L59–94](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/prec/service.py#L59-L94)；[modules/prec/jobs.py L41–117](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/prec/jobs.py#L41-L117)；[modules/prec/api.py L97–122](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/prec/api.py#L97-L122) | start(u,p,prototype_ref,test_plan_ref) → (PrecheckView,bool)，含 Run/report/candidates；PrecheckJob(ctx:RunContext) → Sequence[Ref] 或 PartialResult | ObjectService、AccessService、RunService；job 另依 Gateway、TraceProvider；完整計畫、authorized domains、真人啟動 | **第一個長流程整合候選**：呼叫 start、保存 run_id，經既有 handler 執行；查狀態及 result_refs；候選不是人證據。POST/GET P/prechecks |
| TRIA / A | [modules/tria/service.py L56–95](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/tria/service.py#L56-L95)、[modules/tria/service.py L133–213](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/tria/service.py#L133-L213)；[modules/tria/api.py L112–205](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/tria/api.py#L112-L205) | register_evidence(u,p,fields,key) → (Evidence,bool)；link_evidence(u,p,issue_id,evidence_raw,expected_prev_version) → (Issue,bool)；judge(u,p,issue_id,fields,key) → (Judgment,bool) | ObjectService、AccessService；真人證據、研究員判定，固定版本 | 人工節點不自動產生結論；使用新 Issue Ref，保留 Judgment。POST P/evidence、P/issues/{issue_id}/evidence-links、P/issues/{issue_id}/judgments |
| REDS / A | [modules/reds/service.py L58–149](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/reds/service.py#L58-L149)；[modules/reds/api.py L103–157](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/reds/api.py#L103-L157) | submit(u,p,issue_id,Submission,key) → (ProposalView,bool)；decide(u,p,proposal_id,outcome,proposal_ref,reason,key) → ProposalView | ObjectService、AccessService、DecisionService、TRIA；支持判定、真人提交及核可 | 提案、核可兩節點；以 proposal_ref 等待人工，成功後才交複測；不得把 AI 草稿當核可。POST P/issues/{issue_id}/proposals、P/proposals/{proposal_id}/approval |
| CMPR / A | [modules/cmpr/service.py L55–174](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/cmpr/service.py#L55-L174)、[modules/cmpr/service.py L202–232](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/cmpr/service.py#L202-L232)；[modules/cmpr/api.py L114–162](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/cmpr/api.py#L114-L162) | compare(u,p,ComparisonDraft,key) → (ComparisonView,bool)；decide(u,p,comparison_id,outcome,reason,comparison_ref,key) → ComparisonView | ObjectService、AccessService、DecisionService、REDS、TRIA；baseline/retest Round、可比條件與核可複測版本 | 保存對照 Ref；等待真人採用決策，不替使用者採用。POST P/comparisons、P/comparisons/{comparison_id}/decision |
| DLVR / C in main、B branch | main 只有 `modules/dlvr/__init__.py`，交付物契約 [core/contracts/delivery.py L17–89](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/contracts/delivery.py#L17-L89)；分支詳本稿 §2.4.2 | main 無完整 start/draft service；CORE 匯出及 mark-official 為獨立入口 | 需要採用決策及追溯資料 | 先接 mock port；正式分支整合後再注入 |
| GUIDE / C in main、B branch | main 未掛 GUIDE router；分支詳本稿 §2.4.2 | 讀階段狀態與下一步，非運行引擎 | Core services | 只作狀態投影，不能成為第二套流程權威 |

**不可變更的共用契約**：[envelope.py L15–90](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/contracts/envelope.py#L15-L90) 的 Ref(id,version) 與 Envelope 版本化依賴；[container.py L23–64](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/container.py#L23-L64) 組裝現有 CoreServices；[ports.py L23–122](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/ports.py#L23-L122) 的 Repository / JobQueue / ModelClient port；[idempotency.py L12–36](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/idempotency.py#L12-L36) 的 task_key、creation_scope、node_key、payload_hash。現有 API 和 Worker 分別組裝服務，有 DATABASE_URL 才用 PG 及跨行程任務表；不用兩個記憶體 repository 假裝共享。模組不直接取得 repo（[test_module_boundaries.py L34–49](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/unit/test_module_boundaries.py#L34-L49)）。

**程式與 SRS 差異**：KICK 的 SRS 標未開始但 service 存在；PREC-1 已有 SeedTraceProvider 與預設 fake 模型，不能視為實際瀏覽器與真實模型全功能。ONPR 在 main 雖列舉 TaskType.onprem_analysis，但未註冊 handler，直接受理後會成 ERROR，不能視為可用功能。ModelGateway.complete 回傳 ModelResult，而不是 None；已有 cost budget gate，檔頭舊註解已過時。配置皆 onprem、fake、budget null（[model-routing.yaml][routing-config]）；budget 只檢查已成功呼叫累計金額，非並行原子扣額。RunService.create_run 的 sensitivity 參數未存 Run，PREC 從 PrototypeVersion 取得：跨模組傳遞必須以固定 Ref 與最嚴格敏感級別為準，不能以呼叫者提供的單一欄位繞過閘道。

#### 2.4.2 分支差距、轉接責任及阻擋條件

| Branch（固定 SHA） | HEAD 前 12 碼 | ahead / behind | 相對 main |
|---|---|---:|---|
| [`HONG_design_agent`](https://github.com/Zenobia000/ai-product-design/tree/7c424e4b4612cc939aa3a2b6e2ff0ca4eb2fa783) | `7c424e4b4612` | 4 / 335 | 獨立設計工作流，需契約轉接 |
| [`feat/dlvr-1`](https://github.com/Zenobia000/ai-product-design/tree/b7d3222a6ccb435592eebd69e450a73e403c517b) | `b7d3222a6ccb` | 1 / 145 | 有交付物 handler，尚未進 main |
| [`feat/frontend-guide-shell`](https://github.com/Zenobia000/ai-product-design/tree/136351e7c5a21a577a40507fb89b6660f5f5d7a1) | `136351e7c5a2` | 1 / 157 | 前端 GUIDE 配套，尚未進 main |
| [`feat/guide-backend`](https://github.com/Zenobia000/ai-product-design/tree/6f5265f9fd2cf4a691da025d07d612096ce29745) | `6f5265f9fd2c` | 7 / 145 | 有 GUIDE service，尚未進 main |
| [`merge/luke_poc`](https://github.com/Zenobia000/ai-product-design/tree/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab) | `d9a9c564b0ce` | 0 / 0 | 同一快照 |
| [`royee/backend`](https://github.com/Zenobia000/ai-product-design/tree/8421ae3626af30e1067e58320aa41b3e950f199d) | `8421ae3626af` | — / — | 無共同祖先，不能直接合併 |

比較以 main 為 base；ahead/behind 是 commit graph 距離，不是功能完成比例。其餘無 ahead 的已查 feat 開發分支以 main 檔案為準；`royee/backend` 無共同祖先，不直接 merge；`merge/luke_poc` 與 main 完全相同，名稱不能證明獨立 POC 已成 runtime。完整 24 條分支見矩陣 §7。

| 分支／優先級 | 已確認入口與輸入輸出 | 依賴／差距 | 適配條件 |
|---|---|---|---|
| feat/dlvr-1（B，P1） | [modules/dlvr/service.py L93–125](https://github.com/Zenobia000/ai-product-design/blob/b7d3222a6ccb435592eebd69e450a73e403c517b/backend/src/insightdock/modules/dlvr/service.py#L93-L125) `DeliverableService.start(u,p,adoption_ref)`→(DeliveryView,bool)；[modules/dlvr/jobs.py L34–69](https://github.com/Zenobia000/ai-product-design/blob/b7d3222a6ccb435592eebd69e450a73e403c517b/backend/src/insightdock/modules/dlvr/jobs.py#L34-L69) DeliverablesJob(ctx)→Sequence[Ref]；[modules/dlvr/service.py L184–225](https://github.com/Zenobia000/ai-product-design/blob/b7d3222a6ccb435592eebd69e450a73e403c517b/backend/src/insightdock/modules/dlvr/service.py#L184-L225) export_markdown→ExportResult | adoption→Comparison→Round→核可提案、Issue、Evidence 回查（[modules/dlvr/service.py L241–279](https://github.com/Zenobia000/ai-product-design/blob/b7d3222a6ccb435592eebd69e450a73e403c517b/backend/src/insightdock/modules/dlvr/service.py#L241-L279)）；已有 generate_deliverables task type（main 尚無）、新 router/worker 註冊；匯出目前僅決策報告 Markdown | 等 owner 對齊 main 並確認分支整合，再接 start→handler→draft Ref；不自行造 Deliverable 或以非 adopt 決策放行；驗證撤回匯出與部分 side effect 重投 |
| feat/guide-backend（B，P2） | [modules/guide/service.py L64–99](https://github.com/Zenobia000/ai-product-design/blob/6f5265f9fd2cf4a691da025d07d612096ce29745/backend/src/insightdock/modules/guide/service.py#L64-L99) GuideService.stage(u,p)→StageReport；[modules/guide/stage.py L176–210](https://github.com/Zenobia000/ai-product-design/blob/6f5265f9fd2cf4a691da025d07d612096ce29745/backend/src/insightdock/modules/guide/stage.py#L176-L210) compute_stage(Snapshot)→StageResult；[modules/guide/api.py L45–75](https://github.com/Zenobia000/ai-product-design/blob/6f5265f9fd2cf4a691da025d07d612096ce29745/backend/src/insightdock/modules/guide/api.py#L45-L75) GET P/guide/stage→StageOut | Object/Access/Decision/Run/Export/Gateway/clock；snapshot 讀現況，無模型；需新增 latest_call（[core/model_gateway.py L75–82](https://github.com/Zenobia000/ai-product-design/blob/6f5265f9fd2cf4a691da025d07d612096ce29745/backend/src/insightdock/core/model_gateway.py#L75-L82)）；HNDF 假設未實作 | GUIDE 是 read model，不能代替 CORE-6 checkpoint；對齊最新 contracts、撤回規則和前端 |
| feat/frontend-guide-shell（B，P2） | [frontend/src/features/guide/queries.ts L17–30](https://github.com/Zenobia000/ai-product-design/blob/136351e7c5a21a577a40507fb89b6660f5f5d7a1/frontend/src/features/guide/queries.ts#L17-L30) GET P/guide/stage；[frontend/src/api/manual.ts L115–135](https://github.com/Zenobia000/ai-product-design/blob/136351e7c5a21a577a40507fb89b6660f5f5d7a1/frontend/src/api/manual.ts#L115-L135) GuideStageOut | 依賴 GUIDE API；main 尚未掛這個入口 | 和 GUIDE backend 一起驗收，勿讓前端輪詢觸發重複工作 |
| HONG_design_agent（B，P2） | [design_agent/design_master/core/workflow.py L116–159](https://github.com/Zenobia000/ai-product-design/blob/7c424e4b4612cc939aa3a2b6e2ff0ca4eb2fa783/design_agent/design_master/core/workflow.py#L116-L159) DesignMasterWorkflow；run(task_id?,max_steps=20)→RunReport [design_agent/design_master/core/workflow.py L549–600](https://github.com/Zenobia000/ai-product-design/blob/7c424e4b4612cc939aa3a2b6e2ff0ca4eb2fa783/design_agent/design_master/core/workflow.py#L549-L600)；select、prototype_confirm、handoff [design_agent/design_master/core/workflow.py L697–744](https://github.com/Zenobia000/ai-product-design/blob/7c424e4b4612cc939aa3a2b6e2ff0ca4eb2fa783/design_agent/design_master/core/workflow.py#L697-L744)、[design_agent/design_master/core/workflow.py L993–1027](https://github.com/Zenobia000/ai-product-design/blob/7c424e4b4612cc939aa3a2b6e2ff0ca4eb2fa783/design_agent/design_master/core/workflow.py#L993-L1027)、[design_agent/design_master/core/workflow.py L1048–1072](https://github.com/Zenobia000/ai-product-design/blob/7c424e4b4612cc939aa3a2b6e2ff0ca4eb2fa783/design_agent/design_master/core/workflow.py#L1048-L1072) | 自己的 repo、ResearchInputPort、ReviewPort、DesignOutputPort、LLMProviderPort、cloud_provider；ResearchPackage（project_id/task_id/research_version/structured/sensitivity）[design_agent/design_master/ports/contracts.py L64–92](https://github.com/Zenobia000/ai-product-design/blob/7c424e4b4612cc939aa3a2b6e2ff0ca4eb2fa783/design_agent/design_master/ports/contracts.py#L64-L92)；HandoffPackage/HandoffResult [design_agent/design_master/ports/contracts.py L181–205](https://github.com/Zenobia000/ai-product-design/blob/7c424e4b4612cc939aa3a2b6e2ff0ca4eb2fa783/design_agent/design_master/ports/contracts.py#L181-L205)；formal adapter 明確 not_configured（[design_agent/design_master/adapters/formal/not_ready.py L24–59](https://github.com/Zenobia000/ai-product-design/blob/7c424e4b4612cc939aa3a2b6e2ff0ca4eb2fa783/design_agent/design_master/adapters/formal/not_ready.py#L24-L59)） | 候選 DIRC/PROT/HNDF 轉接，不宣稱對應已定案。請 owner 提供 research package→main Ref、handoff receipt→版本化 Prototype/交接物件、人工核可、敏感路由映射；不可直接啟用其獨立 provider 繞過 main Gateway |
| royee/backend（B，參考，不整庫移植） | [insightdock-backend/app/agents/agent_00_orchestrator/agent.py L30–74](https://github.com/Zenobia000/ai-product-design/blob/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/app/agents/agent_00_orchestrator/agent.py#L30-L74) ResearchWorkflow(checkpointer?,ledger?,gateway?)；start/get/submit/retry/submit_manual/set_budget [insightdock-backend/app/agents/agent_00_orchestrator/agent.py L100–220](https://github.com/Zenobia000/ai-product-design/blob/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/app/agents/agent_00_orchestrator/agent.py#L100-L220)；TaskDispatcher.dispatch [insightdock-backend/app/agents/agent_00_orchestrator/dispatcher.py L17–75](https://github.com/Zenobia000/ai-product-design/blob/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/app/agents/agent_00_orchestrator/dispatcher.py#L17-L75) | 預設 InMemorySaver、ThreadPoolExecutor、自己的 _runs、_idempotency、UsageLedger；ResearchRunCreate / GateSubmission / ResearchRun 與 main Run/Ref 不同；有 mock_agents [insightdock-backend/app/agents/agent_00_orchestrator/mock_agents.py L12–137](https://github.com/Zenobia000/ai-product-design/blob/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/app/agents/agent_00_orchestrator/mock_agents.py#L12-L137) | 只重用 LangGraph graph pattern、節點分離、測試思路；把 state/ledger/dispatcher 接 main Core 契約，不能把自己的 run DB/gateway 視為權威；無共同祖先 |
| merge/luke_poc（與 main 相同 SHA） | 目前快照無獨立 POC 目錄或上述擴充模組 service | 分支名不是程式已整合證明，本次不另審 Luke 外部個人庫 | 請 owner 指出可接的固定路徑及 commit，未提供不得猜入口 |

補充風險：DLVR 的 `all(existing)` 只在全部既有交付物存在時跳過模型；只寫入部分物件後中斷可能再次呼叫，應納入 §5.1 A/G 情境與 call_key 測試。GUIDE 的 AI status 無最近呼叫時可能仍標 available，非 health check；僅作狀態投影而非流程權威。

#### 2.4.3 其餘 SRS 模組：待 owner 提供正式介面

不把 SRS、空目錄或 task type 當成已實作。以下未確認可呼叫入口，僅能先定義測試替身或明確 unavailable；任何對正式 runtime 的接入均另案審查。

| 模組 | main 現況 | 入口 | 規格進度／證據 | 適配 |
|---|---|---|---|---|
| DIRC 方向核可／首版原型 | 僅 __init__.py | 無可確認的 service/handler；不造函式 | [SRS 0／4（DIRC-1：未開始；另有 1 個延後項，不計入分母） L24–24](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/03-DIRC-direction-approval-first-prototype.md#L24-L24) | 等 owner 交契約；HONG 可評估為候選，不視為已整合 |
| ONPR 機敏分析 | 僅 __init__.py；TaskType.onprem_analysis 已列舉 | 無可確認的 service/handler；不造函式 | [SRS 0／4（另 1 個延後）（ONPR-1：未開始） L20–20](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/03-ONPR-onprem-sensitive-analysis.md#L20-L20) | 等 owner 交契約；不自行代替實作 |
| HNDF 0→100 交接 | 僅 __init__.py | 無可確認的 service/handler；不造函式 | [SRS 0／4（HNDF-1：未開始；HNDF-5 為延後項，不計入首版完成條件） L22–22](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/05-HNDF-zero-to-hundred-handoff.md#L22-L22) | 等 owner 交契約；HONG 可評估為候選，不視為已整合 |
| INTV 訪談 AI 副駕 | 無同名 modules 服務目錄 | 無可確認的 service/handler；不造函式 | [SRS 0／3（INTV-1～3 皆未開始） L26–26](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/02-INTV-interview-ai-copilot.md#L26-L26) | 等 owner 交契約；不自行代替實作 |
| SYNT AI 測試人設 | 無同名 modules 服務目錄 | 無可確認的 service/handler；不造函式 | [SRS 0／4（SYNT-1～4 皆未開始） L26–26](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/02-SYNT-ai-test-personas-and-pretest-visualization.md#L26-L26) | 等 owner 交契約；不自行代替實作 |
| RPRT 第一輪報告 | 無同名 modules 服務目錄 | 無可確認的 service/handler；不造函式 | [SRS 0／5（RPRT-1～5 皆未開始） L26–26](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/03-RPRT-first-test-report.md#L26-L26) | 等 owner 交契約；不自行代替實作 |
| CLIP 精華片段 | 無同名 modules 服務目錄 | 無可確認的 service/handler；不造函式 | [SRS 0／6（CLIP-1～3、CLIP-5～7 皆未開始；另有 1 個延後項 CLIP-4，不計入分母。建議合併順序：CLIP-5→CLIP-6→CLIP-1→CLIP-3，CLIP-7 與 CLIP-2 可平行） L26–26](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/04-CLIP-highlight-clip-delivery.md#L26-L26) | 等 owner 交契約；不自行代替實作 |
| INTK 對話建案 | 無同名 modules 服務目錄 | 無可確認的 service/handler；不造函式 | [SRS 0／5（INTK-1：未開始） L27–27](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/07-INTK-conversational-intake.md#L27-L27) | 等 owner 交契約；不自行代替實作 |
| PAIN 社群痛點 | 無同名 modules 服務目錄 | 無可確認的 service/handler；不造函式 | [SRS 0／4（PAIN-1：未開始） L28–28](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/07-PAIN-community-pain-points.md#L28-L28) | 等 owner 交契約；不自行代替實作 |
| PERS 人設辯論 | 無同名 modules 服務目錄 | 無可確認的 service/handler；不造函式 | [SRS 0／5（PERS-1 未開始） L27–27](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/07-PERS-persona-debate.md#L27-L27) | 等 owner 交契約；不自行代替實作 |
| SURV 差距問卷 | 無同名 modules 服務目錄 | 無可確認的 service/handler；不造函式 | [SRS 0／8（SURV-1 未開始；比建議的 7 片多切一片，見 §1.5） L28–28](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/07-SURV-gap-survey-results.md#L28-L28) | 等 owner 交契約；不自行代替實作 |
| CNPT 概念書 | 無同名 modules 服務目錄 | 無可確認的 service/handler；不造函式 | [SRS 0／6（CNPT-1：未開始） L28–28](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/07-CNPT-concept-brief.md#L28-L28) | 等 owner 交契約；不自行代替實作 |
| PROT 自動原型 | 無同名 modules 服務目錄 | 無可確認的 service/handler；不造函式 | [SRS 0／7（PROT-1：未開始） L27–27](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/07-PROT-auto-prototype.md#L27-L27) | 等 owner 交契約；HONG 可評估為候選，不視為已整合 |

**整合紅線**：不重寫組員業務模組、不私改其 API、不擅自合併、不強制移植 Alpha、不建立第二套 Run／Decision／Repository／Gateway／BudgetLedger。由 owner 公布可用版本、輸入輸出、失敗模式、授權與測試，Royee 只負責約定的編排與介面銜接（認領待定）。

## 3. 架構選擇與責任分界

| 比較項目 | 方案 A · LangGraph 直接放在 core | 方案 B · core 定義介面，platform 實作 |
|---|---|---|
| 依賴方向 | core 依賴 LangGraph，PostgreSQL 檢查點由外部注入 | core 定義 `FlowEngine`，platform 實作，入口負責組裝 |
| 開發與維護 | 初期程式較少，框架升級可能影響核心流程 | 需維護介面與轉換邏輯，可隔離框架型別 |
| 測試 | 流程測試直接執行圖 | 核心單測可用測試替身，續跑驗收另跑真實引擎 |
| 對既有模組的影響 | 需防止框架型別進入模組 | 可維持既有 handler 邊界，後續分批遷移 |

**建議採方案 B。** 主線已有隔離模型客戶端的做法。主要代價在於必須定義暫停、恢復、失敗及結果的共同語意，並驗證兩種引擎在相同輸入下符合契約。

```mermaid
flowchart TD
    Entry["API 與 Worker 入口"] --> Run["Core RunService"]
    Run --> Port["core.ports 的 FlowEngine"]
    LG["Platform 的 LangGraph 實作"] -.->|實作| Port
    Fake["單元測試替身"] -.->|實作| Port
    Entry -->|組裝並注入| LG
    LG --> Checkpoint["PostgreSQL 獨立 schema"]
    Node["PREC 測試節點"] --> Gateway["Core ModelGateway"]
    Node --> Objects["Core ObjectService"]
    Entry -->|組裝| Node
    Node -.->|由入口傳入| LG
```

上圖表示組裝與依賴方向。入口將節點函式傳給引擎，platform 不直接匯入 PREC 或其他業務模組。

| 責任 | 建議契約 |
|---|---|
| 對外狀態 | [RunStatus][ops] 只有 **六種**，沿用 `RUNNING`、`AWAITING_HUMAN`、`DONE`、`PARTIAL`、`ERROR`、`BLOCKED_BUDGET`。不搬入 Alpha 的 `RunMeta` 或第二套狀態推導 |
| 流程位置 | LangGraph 保存節點位置、版本化 `Ref` 與必要旗標。依 ADR-002 §6，thread_id = run_id；沿用同一 PostgreSQL 實例獨立 schema。大型內容及核可紀錄由主線物件服務保存，checkpoint 不含受限制全文；對外狀態以 Run 表為準 |
| 暫停 | 圖內用 `interrupt()`，由 platform 回傳 `Paused(target_ref, role)`。Core 將它映射為 `AWAITING_HUMAN`。舊式 handler 保留 `AwaitHuman`，兩條路徑沿用 [execute_next][execute] 的狀態語意 |
| 恢復 | [resume_run][resume] 檢查等待狀態、核可版本及放行結果，保存決策引用並重新排入佇列。取出任務的 Worker 才呼叫 `FlowEngine.resume`。一般故障重投不提供人工核可答案 |
| 模型與錯誤 | 節點呼叫 [ModelGateway.complete][gw]，沿用路由、預算及用量紀錄。先解析 JSON 再驗證 schema。保留原生例外，禁止轉成通用 `AgentTaskError` 或退回示範資料 |
| 任務派送 | PoC-A 由測試程式驅動 `execute_next`。PoC-B 以獨立行程沿用 [Worker][worker] 的處理方式。正式佇列、心跳、重投由 CORE-7 負責，不引入 Alpha 的執行緒池 |

**分層限制。** [import-linter 規則][lint] 禁止 platform 匯入 `core.runs`、`core.model_gateway` 及業務模組。建議把引擎介面放在 `core.ports`，共用資料型別放在允許的契約層。`AwaitHuman` 留在 core，`Command`、檢查點實作及框架型別留在 platform。

### 3.1 暫停與恢復介面草案

以下名稱供討論，尚未加入主線。建議由測試或模組組裝函式注入所需服務，platform 只呼叫節點函式，不直接依賴業務服務類別。

| 介面 | 職責 |
|---|---|
| `FlowDefinition` | 宣告節點、條件邊與核可目標。LangGraph 專用型別留在 platform |
| `FlowEngine` | 由 Worker 呼叫 `start(run, definition)` 啟動，或 `resume(run, definition, decision_ref)` 恢復已核可的節點。故障重投依同一 run 的檢查點續跑，另測其入口，避免誤當新任務 |
| `FlowOutcome` | `Completed(result_refs)`、`Paused(target_ref, role)`、`Partial(result_refs, reasons)`。由 core 寫入對外狀態。領域錯誤沿用 `core.errors` |

**核可後的執行順序**

```mermaid
sequenceDiagram
    participant API as 核可 API
    participant Q as 任務佇列
    participant W as Worker
    participant E as 流程引擎
    API->>API: 驗證決策與等待版本
    alt 版本不符或駁回
        API->>API: 拒絕恢復並保持等待
    else 有效核可
        API->>API: 保存決策引用及更新狀態
        API->>Q: 將原 run 重新入列
        Q->>W: 交付原 run
        W->>E: 讀取已核可的決策並恢復
        E-->>W: 回傳流程結果
        W->>W: 由 RunService 套用狀態轉移
    end
```

API 透過 RunService 驗證核可，完成入列後即可回應。Worker 在自己的行程內透過 RunService 更新執行結果。應另測「決策已保存但入列失敗」及「同一核可被重送」，確保能補送且只推進一次。

### 3.2 Adapter 的放置、流程權威與契約確認（v0.4 新增）

延續方案 B：`core.ports` 定義 FlowEngine，platform 的 LangGraph 引擎只接受經入口組裝的節點函式，不直接匯入業務 service。Adapter 不是全新業務層，也不替既有 Service 造第二套方法。同步 service 由合法 API／組裝層呼叫，只有長流程才進 FlowEngine；PREC 的 start 為受理入口，Worker 執行對應 handler，不能在節點內再次 start 同一工作形成重複入列。

| 介面契約欄位 | owner 與 #0 共同確認的要求 |
|---|---|
| 接口位置 | 固定 SHA、模組路徑、函式簽章、sync／async、注入的 service、註冊時點（D01） |
| Input | 真正操作者、project_id、固定版本 Ref、必要 metadata、敏感等級；先由既有 service 驗證，不憑空建 ID |
| Output | 既有 service view／Ref／Run／PartialResult（只在 handler 適用）；統一由 core 映射對外狀態，不抹除領域錯誤 |
| 人工 gate | 使用已持久化的 Decision Ref、正確等待版本、真人權限；#0 不代人判斷／核可；AI 候選不是人證 |
| Side effects | task_key、creation_scope／node_key 與既有 node_result；模型依 §5.1 call_key 去重，不能只靠節點結果來保證不重複計費 |
| 異常 | 錯誤由目前 DomainError 及新版 CORE-3 政策處理；非 DONE 不放行需要成功結果的下游；GUIDE 只讀 Run 狀態 |

```mermaid
flowchart TD
    UI[API 與人工操作] --> RUN[Core RunService]
    UI --> SVC[現有業務 Service / 短流程]
    RUN --> Q[CORE-7 任務派送]
    Q --> ENTRY[Worker 組裝入口]
    ENTRY --> ENGINE[Platform LangGraph FlowEngine]
    ENTRY --> NODE[經組裝的節點 Adapter / handler]
    ENGINE -->|執行已注入節點| NODE
    ENGINE --> CP[PostgreSQL checkpoint]
    NODE --> SVC
    NODE --> GW[Core ModelGateway]
    NODE --> OBJ[Core ObjectService]
    SVC --> OBJ
    ENGINE -->|FlowOutcome| RUN
```

此概念圖不表示目前已實作。仍以 ADR-002 §6 的 Run 表對外權威／checkpoint 續跑用途／thread_id=run_id／同一 PG 實例獨立 schema 及 30 天暫定保留為討論基準；不以矩陣中的概括「graph state」替代 Run 表。和 SA 對齊剩餘規格差異，不自行定案。

## 4. 最小驗證範圍與示範方式

優先選 **PREC 預檢**。[現有處理器][prec] 已有固定輸入、預檢規則、模型呼叫、輸出驗證及重投時查找既有報告的邏輯。Claude 查核時 DLVR 草稿仍在 `feat/dlvr-1`，選 PREC 可減少同時改動相同檔案的機會。

在測試環境把流程注入既有 `TaskType.precheck` 的處理器註冊表。主線 [TaskType][ops] 只有 `precheck` 和 `onprem_analysis`。本案不新增公開任務類型，不修改正式 PREC 的核可規則。第三節點為驗證用把關點。

```mermaid
flowchart TD
    N1["N1 依固定版本載入輸入"] --> N2["N2 分析、驗證並寫入結果"]
    N2 --> N3["N3 等待指定版本核可"]
    N2 -.->|Worker 中斷| Retry["重啟並讀取檢查點"]
    Retry -->|先查既有結果| N2
    N3 -->|有效核可| Done["DONE 並回傳結果引用"]
    N3 -->|駁回或版本不符| Hold["拒絕恢復並維持等待"]
    N2 -->|預算用盡| Budget["BLOCKED_BUDGET"]
    N2 -->|地端不可用或輸出無效| Error["ERROR"]
```

### 4.1 分兩階段驗證

| 項目 | PoC-A · 模擬中斷 | PoC-B · 真實行程中斷 |
|---|---|---|
| 要回答的問題 | 從 N2 續跑時，是否保留正確版本、結果與核可順序？ | 原行程與記憶體消失後，另一個 Worker 能否接手？ |
| 測試環境 | 記憶體 repository、可計次的假模型、測試用 handler。流程測試用真實 LangGraph 與記憶體檢查點，假引擎只測 core 介面 | 獨立 Worker、真實 LangGraph、隔離 PostgreSQL 儲存與檢查點、跨行程佇列及可計次的假模型 |
| 中斷方法 | 在 N2 指定位置注入失敗，保留記憶體檢查點，依測試路徑重試 | 確認 N1 已寫入檢查點後，在 N2 執行中終止 Worker 行程，啟動另一行程重投同一 run |
| 通過證據 | N1 執行一次，輸入固定，重送無重複結果。暫停後處理函式返回，無核可就不繼續 | 新舊行程識別不同，檢查點可讀。N1 仍只執行一次，等待核可時同一 Worker 能處理另一項工作 |
| 仍需另驗 | 跨行程持久化、真實 Worker 釋放與自動重投 | 若以測試佇列手動重投，仍須與 CORE-7 驗證 Celery＋Redis 的心跳及自動重投。兩階段均無法證明實際扣款 |

**進入 PoC-B 的條件**　小組同意第二階段、PoC-A 證據完成檢視，並備妥隔離測試庫與可中止的專用 Worker。環境未備妥時，保留 PoC-A 結果，將 PoC-B 列為未驗證。

### 4.2 現場示範腳本

1. 用固定輸入 v1 完成不中斷的對照流程。記下節點執行次數、結果物件數、模型請求數及核可紀錄。
2. 在隔離的測試專案建立另一個 run，避免受理層去重命中對照組。依階段在 N2 模擬中斷或終止 Worker。另建輸入 v2，重投原 run。
3. 確認 N1 只執行一次，N2 仍讀 v1，結果物件數與對照組相同。分別列出模型請求、用量紀錄及結果物件數。
4. 在 N3 暫停。PoC-A 確認處理函式已返回，PoC-B 再讓同一 Worker 完成另一筆任務。送出錯版或駁回決策，確認原 run 沒有前進。
5. 對等待中的版本送出有效核可，確認 Worker 從該點繼續，核可者與時間可追溯。重送相同決策，確認沒有再次產出結果。

**兩種版本規則需分開討論。** 續跑輸入固定使用受理時的 `input_refs`。核可則須對準 `awaiting_target_ref`。若等待 v1 期間已經發布 v2，單看 `resume_run` 的目標比對還不足以證明整個核可流程會阻擋舊版；須連同 Decision 建立處與契約測試檢查。ADR-002 §6 與 NFR-02 要求錯版核可不得放行；[test_run_gate.py L85–92][gate-test] 已有舊版核可被阻擋的測試。建議核對 Decision 建立與 resume 兩階段是否完備，新增等待期間發布新版本的整合案例；由 PM／SA 明定重新送審與固定輸入版本的關係，不放寬既有限制。

### 4.3 模組整合順序與進場閘（v0.4 新增）

矩陣 §9 是候選排序，不是現有工單的正式排程，也不改變 §1、§4.1 的核准閘。矩陣的「三節點」概括描述在本 PoC 依 §4 的 N1 固定版本載入、N2 分析驗證寫入、N3 測試用人工把關為準；正式 PREC 行為不改。

| 階段 | 作業項目 | 依賴／通過才進下一階段 |
|---|---|---|
| P0-0 / 文件期 | 凍結參考 SHA；依 §2.4 確認各模組 owner、契約、D01 與 CORE-6／3／7 分工，確認開工時基底與工作分支 | R-05 未解除前只作唯讀文件評估；不建分支、不改程式 |
| P0-1 / 核准後 | 使用既有 CoreServices／Run／Ref／Decision，建立同版契約測試基線 | SA 核准方案 B、D01 註冊協調、隔離測試環境 |
| P0-2 / PoC-A | 以 PLAN 產完整測試計畫、PREC-1 受理；用測試註冊包住既有 handler，FakeModelClient + SeedTraceProvider | API／service 契約及重送去重；記憶體 checkpoint；N1/N2/N3 與 §4.1/§5.2 A 階段通過；無付費 API |
| P0-3 / PoC-B | 經另行核准，在隔離 PostgreSQL、獨立 Worker 中驗證真實行程中斷與接續 | 固定 Ref、N1 不重跑、N3 人工 gate 不占 Worker；七種計費反例按階段記錄 |
| P0-4 / CORE-3、7 協作 | 接失敗、人工重試、通知、心跳與雙佇列，保留 existing guards | §5.3、FR-CORE-22、R-01～04 決議；CORE-7 未就緒不能宣稱自動重投通過 |
| P1-1 / X01 | 待 CORE-6／7 介面確認；分批接 main 的 KICK、TRIA → REDS → CMPR；PLAN／PREC 亦納入完整遷移 | KICK 真人確認、TRIA 真人證據與 Judgment、REDS 當前版本核可、CMPR 複測及採用決策；不是 #0 自動產決策 |
| P1-2 | DLVR owner 對齊 main 後接 start／handler／draft Ref | generate_deliverables TaskType、註冊、採用決策、撤回匯出與 call_key 驗收 |
| P2 | GUIDE API＋前端、HONG 與 Luke／其他 0→1 模組 | 核准契約、版本映射、分級與正規入口；未就緒顯示不可用，替身只在測試 |
| Final | X01、FR-CORE-22、新引擎全面回歸、R2 審查及使用者核准 | 原 CORE-1／2／4 契約、端對端、跨行程、故障與回退都有可重現證據 |

前置條件未達的模組不阻礙隔離 PoC-A 文件討論；但是不能越過 D01／CORE-7 的正式整合相依、把所有分支一次合入或在未認領前排成 Royee 的工作。

## 5. 驗收與失敗情境

### 5.1 結果去重與模型計費

**一份報告不代表只呼叫模型一次。** [PREC][prec] 先查既有報告，再決定是否呼叫模型。若兩個執行者同時查到空結果，或模型已回應而報告尚未寫入，仍可能多送一次請求。依 Claude 對 [模型閘道][gw] 的靜態檢查，未見跨重投的模型請求去重鍵。下列為待重現的假設，尚未確認供應端行為。新版 [ADR-002 L147–153][adr2] 已指定節點內呼叫鍵 call_key = hash(run_id, node_id, item_id, prompt_template_version, schema_version, model, input_hash)，成功結果以 ID 引用重用，不重複呼叫／計費；失敗、逾時、輸出無效或模型／輸入／分級變動時按規格重新執行。這不保證供應端已受理但本機未保存結果的未知扣款情境（F）。需先協調 gateway 負責人，再實作與驗證 call_key。

| 編號 | 故障或重試情境 | 可能後果 | 驗證重點 |
|---|---|---|---|
| A | 模型已回應，用量紀錄已寫入，報告尚未寫入就當機 | 重投時可能再次付費，也可能因預算已耗盡而遭擋 | 比對請求、用量及結果數。分別測試預算足夠與不足 |
| B | 原工作仍執行，佇列已重投，兩個執行者都未查到結果 | 兩次請求可能都計費 | 同步兩個執行者的查詢時點，分別觀察模型次數及結果唯一性 |
| C | 舊的 `recover_stalled` 將慢速但仍在執行的工作重排 | 原工作與重排工作可能重疊 | 控制時鐘與佇列狀態，區分仍在執行與已中斷的任務 |
| D | 同一節點先呼叫模型再暫停，核可後從節點開頭重跑 | 同一核可可能觸發第二次請求 | 用反例重現，再確認示範流程中 N3 只做把關，核可不重跑 N2 |
| E | 輸出不符 schema，使用者主動按重試 | 新的一次分析可能合理計費 | 清楚標記人工重試，重新檢查預算，保留每次請求與錯誤紀錄 |
| F | 供應端已受理且可能扣款，本機尚未寫入用量紀錄就當機 | 帳上少算，剩餘預算可能高估 | 以假供應端獨立計次，對照本機紀錄。標記費用待核對，勿視為零成本 |
| G | 報告已寫入，run 狀態或檢查點尚未更新就當機 | 依既有報告可略過再次呼叫 | 驗證命中同一報告 ID 與版本，重投後請求數不增加 |

**測試方法**　對 A 至 G 分別記錄 run、節點、嘗試次數、假供應端收到的請求數、用量紀錄數與結果數。PoC-A 先控制事件順序，PoC-B 再重現跨行程中斷。B、C 的實際派送行為留待相應佇列環境驗證。模擬得到的次數應與實際量測分欄。

**小組可選的處理方式**

- 以 ADR-002 的 call_key 及儲存層紀錄辨認同一次分析。若供應端支援去重，再沿用相同請求鍵。明確要求重新分析時另建嘗試，避免一直取回無效輸出。
- 用限時租約或鎖限制並行，降低 B、C 的重複請求。這無法單獨處理 F 的未知扣款。
- 若需保存中間回應，先審查機敏內容、存取權與刪除期限。優先保留必要的版本引用，避免原文進入檢查點或日誌。
- 若先接受殘留風險，明訂哪些情境可自動重試、哪些需人工對帳。涉及 gateway 或共用契約的變更列入 R2。

### 5.2 分階段驗收清單

以下均為待測項目。每一項須標明測試環境及實際通過的階段。

- [ ] **FR-CORE-14**　等待時為 `AWAITING_HUMAN`，後續工作不執行。有效決策才恢復，核可者、時間、目標版本可追溯。
- [ ] **PoC-A · 續跑邏輯**　模擬中斷後，N1 只執行一次，固定輸入版本，結果物件不重複。A 至 G 的測試或待驗原因均有紀錄。
- [ ] **PoC-B · FR-CORE-17**　每個完成節點都留下檢查點。實際終止 Worker 後，另一行程能接手。等待核可期間可觀察到 Worker 處理其他任務。
- [ ] **恢復一致性**　另測圖已暫停但 run 尚未更新、決策保存後入列失敗、重複核可。不得跳過把關或多次推進。
- [ ] **分層與回歸**　測試環境沿用既有 handler 並通過 CORE-1／2 記憶體契約測試。檢查 platform 未匯入禁用模組，正式組裝未引用測試替身。
- [ ] **模型邊界**　機敏或未知分級的外部呼叫數為 0。地端失敗維持原生錯誤，預算耗盡轉 `BLOCKED_BUDGET`。無效 JSON 或 schema 不符時明確失敗。
- [ ] **資料最小化**　檢查點、錯誤訊息與用量紀錄不留逐字稿、原型全文、完整提示或模型原文。
- [ ] **測試證據**　提供版本、測試環境、實際指令、通過／失敗／跳過數及未驗證事項。分別呈現替身測試與真實 LangGraph＋PostgreSQL 跨行程測試。

### 5.3 CORE-3／7 相依驗收（待協作，非本 PoC 自動涵蓋）

- [ ] ERROR 人工重試：從失敗節點繼續，之前完成節點不重跑；人工降級不假裝成功；PARTIAL 重試依 R-01 決議。
- [ ] 地端故障與機敏／未知資料：外部呼叫數為 0，且測試分母非 0；雲端故障不得自行改路由。使用者選 retry-onprem 才建立新 run；重複送出回同一新 run，原 run 維持 ERROR。
- [ ] ERROR／BLOCKED_BUDGET／PARTIAL：所有專案成員各收到一筆平台內通知；離線後可追蹤、重投不重複、他案／他人不可標已讀，通知不含受限原文。
- [ ] 用量紀錄完整；預算閘達標後阻擋新增計費，人工仍可繼續；驗證重投及並行情境。
- [ ] 地端與雲端分佇列、並行上限及互不阻塞；以替身任務驗證，不要求購買付費模型服務。
- [ ] Worker 中斷後無心跳 → 自動重排並從 checkpoint 恢復；重排用盡 ERROR 並通知。持續有心跳但無進展只提示，不以總執行時間判定卡死。
- [ ] 對外狀態仍為六種，queued、stalled、no_progress 為 phase／推算旗標，不另創狀態；確認舊 300 秒規則及相關測試在替代功能完成後移除。

### 5.4 CORE-6 正式驗收仍需完成的工作

| 驗收範圍 | PoC 可交付的證據 | 正式驗收仍缺的證據 |
|---|---|---|
| FR-CORE-14 | 一個版本化把關點、拒絕錯版及駁回、核可後恢復 | 角色權限、多個把關點、正式決策紀錄及 BDD |
| FR-CORE-17 | A 驗證續跑邏輯，B 驗證真實行程中斷與等待時釋放 Worker | CORE-7 的心跳、自動重投與恢復流程 |
| FR-CORE-22 | 單一流程沿用六種狀態、節點層去重與既有 handler 回歸 | 新引擎完整契約、四層冪等規則、舊重排機制移除 |
| X01 | 提供 PREC 範例及介面草案 | 既有模組全面遷移、全套測試及 PostgreSQL 契約回歸 |

1. 依 [#139][i139] 與 [SRS FR-CORE-22][fr22] 在**新引擎路徑**重跑 CORE-1／2／4 相關契約，涵蓋 FR-CORE-08、09、14、NFR-CORE-04、05、六種對外狀態及四層冪等鍵規則。確認測試確實經過新引擎。
2. 與 [CORE-7][i116] 驗證心跳、雙佇列、重投及恢復。替代機制可用後，再移除舊的「RUNNING 且無任務」重排規則。與 [X01][i153] 協調資料庫任務表及舊設定的移除時點。
3. 核對 BDD「PM 核可複測版本」「重複送出只建立一份結果」「中斷後續跑」。SRS 曾列中斷續跑為缺口，請 BDD 負責人確認現況及補測方式。
4. 依 R2 完成自動檢查、Codex 與架構師審查，使用者核准後才合併。本稿的靜態評估不代表程式碼審查已完成。

**未來驗證指令**（在核可後的測試分支執行）

```bash
cd backend
python -m pytest tests/contract/test_repository_contract.py
python -m pytest
lint-imports
ruff check .
```

PostgreSQL 契約測試需有隔離的 `TEST_DATABASE_URL`。獨立 Worker 使用 `DATABASE_URL`，跨行程測試應指向同一隔離測試資料庫。缺少必要環境時將該路徑列為「未驗證」，不使用共用或正式資料庫代替。

| 測試數字 | 解讀 |
|---|---|
| Alpha 全後端 143 項 | [來源測試文件][tests] 記載預期 141 passed、2 skipped。本次未重跑 |
| Agent #0 共 27 項 | 已含在 143 項內。Claude 靜態計數與文件一致，其中 2 項依模型連線設定預期跳過。沿用測試情境，依主線契約重寫 |
| X01 的 638 項 | [#153][i153] 記載的歷史基準。開工時記錄當前基底的收集數、通過數與跳過原因，對照同版本回歸結果 |
| CORE 的 662 passed | [SRS L26][srs-progress] 記載 f1e3e71、獨立 PostgreSQL 容器的歷史測試結果；不是此次 main 的實測，也非新引擎驗收 |

### 5.5 本輪實際測試程式證據（未執行）

| 檔案（固定 main commit） | 已存在的斷言／覆蓋 | 換軌後要求 |
|---|---|---|
| [test_core3.py][test3] L57–77、92–99、114–132、148–167、188–208、234–277 | 重試、人工終局、地端停機外部呼叫 0、預算閘、PARTIAL 阻擋下游、注入不安全路由仍被擋 | 保留不變量；改為節點續跑語意，增加通知與手動地端重試 |
| [test_runs.py][runs-test] | 重複／並行提交、Worker 重投去重、ERROR 原因、跨專案隔離、PARTIAL 狀態 | 新引擎路徑必須重跑 |
| [test_run_gate.py][gate-test] L40–103 | 未核可不繼續，正確核可後恢復，舊／錯版或駁回不放行；舊 trace 為 pre、pre、post | 完成前置節點只執行一次、等待不佔 Worker；保留舊版測試直至切換完成 |
| [test_recover_stalled.py][recover-test] | 已死 Worker 的工作重排一次、仍在佇列及完成工作不重排、不重複副作用；五分鐘預設 | 新增可控時鐘心跳、長任務、重排上限及真實行程終止測試 |
| [BDD 02][bdd02] L71–138、[BDD 07][bdd07] L113–202 | 失敗／重試、人工繼續、地端故障與預算閘 | 保留既有 BDD，依 R-04 補新版缺口 |

開工後先收集主線基準，再執行新增測試與完整回歸；報告應記下 SHA、測試命令、替身／真實環境與結果。靜態審查只確認測試存在及其斷言，不主張本次 PASS。

### 5.6 Integration Matrix 衍生的介面驗收（v0.4 新增、均未執行）

下列為未來整合測試案例，延續上述 CORE 測試與 A～G 計費風險，不取代原驗收。F5／重複提交為正常使用者操作測試，不以正式環境進行破壞性測試。

| 驗收邊界 | 通過標準 | 證據／依賴 |
|---|---|---|
| KICK／PLAN → PREC | 未確認／不完整計畫、錯版 Ref、未授權原型範圍被 service 拒絕；正確輸入回同一 Run；F5 不重複建立工作 | [test_prec_api.py L74–159](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/integration/test_prec_api.py#L74-L159)、[runs-test] |
| PREC → TRIA | PARTIAL／ERROR／BLOCKED_BUDGET 不冒充 DONE；AI 候選不可當真人證據；研究員依法登錄 evidence/judgment | [done]、[service.py L133–213](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/tria/service.py#L133-L213) |
| TRIA → REDS → CMPR | 沒有支持判定、真人核可、核可複測版本或採用決策時拒絕相應下游；跨案、錯版及駁回不放行 | §2.4.1 service、[gate-test] |
| CMPR → DLVR／匯出 | 只有符合採用前置的決策才觸發交付；可回查 issue／evidence；證據撤回後不可繼續正式匯出舊報告 | DLVR 分支待正式整合；[test_retraction.py L64–115](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/unit/test_retraction.py#L64-L115)、[test_exports_and_key_sharing.py L21–94](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/unit/test_exports_and_key_sharing.py#L21-L94) |
| DLVR 重投 | 部分交付物已存後重投不重複產物或按既定 call_key 避免額外模型計費；未知扣款另行對帳 | §5.1 A/G、DLVR owner |
| GUIDE | 前端讀取 stage 不觸發重複任務或改寫流程狀態；未知／未配置不可顯示成真實模型已通過驗收 | GUIDE 分支待整合；Run 對外權威 |
| HONG／Luke／0→1 | 由 owner 提供明確入口及版本化 Ref 轉換契約；人工決策、分級、不直連 provider；尚未配置或未驗證應明確失敗／不可用 | 先介面評審、contract test，再用實際 service 驗收 |
| Module boundary | Adapter 不直接拿 repo、平台不匯入業務模組、服務不繞模型 Gateway | [test_module_boundaries.py L15–49](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/unit/test_module_boundaries.py#L15-L49)、[lint] |
| 安全與回退 | 未完成、待核可 run 不被兩套引擎接管；跨案不能讀寫；Worker 崩潰不能讓結果失去原因或資料泄漏 | §5.2、§7、CORE-7 共驗 |

**QA 交付門檻**：以同一隔離環境記錄測試版本、命令、input_refs、run_id、實際錯誤代碼、通過／失敗／跳過數。服務崩潰、重複受理造成多筆結果、跳過核可或機敏資料外送均不能標示 PASS；流程正常拒絕非法前置條件才是預期通過。未測不得宣稱完成。

## 6. Alpha 成果如何取用

下表只描述主線的採用方式。所有 Alpha 原始檔、測試及分支均保留。

| 來源 | 判定 | 處理方式 |
|---|---|---|
| LangGraph 版本範圍 | Reuse 候選 | 沿用 `>=1.0,<2` 作相容性評估起點，確認 Python 3.12、PostgreSQL checkpointer 與主線依賴後再選版 |
| [workflows][flows]、state reducers | Adapt | 保留組圖、條件邊、狀態合併模式，改存版本引用。三階段研究流程留在 Alpha |
| [approval.gate_node][approval]、[agent.submit][agent] | Adapt | 保留暫停與恢復模式。`interrupt()` 前避免副作用，決策交給主線保存 |
| [registry][reg]、planner、提交衝突及測試案例 | Reference | 參考派工與重送語意。正式註冊遵循 D01，業務規劃留在對應模組 |
| 分級、個資遮蔽、模型選擇與成本估算 | Reference | 敏感度升級規則與 ONPR／CORE 歸屬待定。沿用主線成本單位，Q-005 另議 |
| [ResearchWorkflow][agent] 的執行緒池、記憶體帳本、RunMeta | Discard | 主線沿用 RunService 與既有儲存，日後由 CORE-7 接管任務派送 |
| [dispatcher][dispatch]、[router][router] 的假閘道、自訂例外 | Discard | 直接沿用主線 gateway，避免雙重路由、計費及例外轉換 |
| [mock_agents][mocks] 與示範回傳 | Discard | 不進正式執行路徑。測試使用明確注入的替身 |

[planner][planner] 在 `ctx.ask()` 回傳 `None` 時才採用示範規劃。[註冊表][reg] 中其他多數任務直接綁定 mock 函式。單獨接通 `ctx.ask()` 無法讓整批業務 Agent 自動接上真實模型。

## 7. 變更範圍與回退

以下為核可後的候選路徑，並未建立或修改。第一階段先以測試組裝驗證，不把表內所有變更綁成同一件工作。

| 階段 | 路徑或交付物 | 邊界 |
|---|---|---|
| PoC-A | `backend/tests/flow_support.py`、`backend/tests/unit/test_flow_engine_fake.py`、`backend/tests/contract/test_flow_engine_contract.py` | 假模型、假引擎及測試流程只在測試區組裝。若要抽取 PREC 共用函式，先與負責人協調 |
| PoC-B | `backend/tests/integration/test_flow_resume_prec.py`、隔離測試庫的 checkpoint schema | 以獨立測試入口啟動 Worker，保留正式 `main.py`、`worker.py` 與註冊表 |
| 依賴與分層 | `backend/pyproject.toml` | 確認 Python 3.12 及檢查點套件相容性。提議禁止正式套件引用 tests、禁止 core／modules 直接引用 LangGraph。先確認檢查工具涵蓋範圍，變更走 R2 |
| 正式整合候選 | `backend/src/insightdock/` 下的 `core/contracts/flow.py`、`core/ports.py`、`core/runs.py` 和 `platform/orchestration/langgraph_engine.py` | 先審介面與注入方式，再決定是否擴充 `execute_next`。維持原有 handler 與例外語意 |
| 組裝與資料庫 | `main.py`、`worker.py`、`backend/migrations/versions/` | 與 D01／CORE-7 對齊。先檢查既有 migration 順序與建表責任，避免重複初始化 |
| 規格與回歸 | ADR-002、ADR-006、CORE SRS、API 草案、BDD 與分層檢查 | 由各文件負責人確認變更。僅在有驗收證據時更新完成狀態 |

**回退方式**

- **測試階段**　移除測試註冊，保留原有 handler。PoC 資料與共用環境隔離，測試替身不承接正式任務。
- **新任務**　按 `TaskType` 停止新引擎受理。確認原 handler 仍相容後，僅將新工作切回舊路徑。同一 run 不得同時由兩套恢復機制接管。
- **進行中與待核可任務**　保留原引擎版本、決策引用與檢查點，讓相容且**仍可執行**的 Worker 接手直至結束。唯讀查詢只能供盤點。若無相容引擎，暫停接手，逐筆決定如何遷移或終止，禁止從頭自動重跑。
- **資料庫及舊佇列**　先盤點未結束的 run，確認無依賴、備份可復原且完成審查後，再評估降版或清除 schema。與 CORE-7／X01 對齊舊任務表及 `recover_stalled` 的停用時點。程式回退無法撤銷模型費用或既有資料寫入。

### 7.1 模組 Adapter 的變更與回退（v0.4 新增）

- 在 PoC-A/B 只使用測試組裝；正式新增或變更的 service adapter 應由 owner 與 SA 評審，先固定契約再實作，不在 platform 引入業務模組，避免 D01 註冊衝突。
- 獨立分支 DLVR／GUIDE／HONG 不由 Royee 擅自 rebase/merge/修改；若 owner 尚未交付，維持未就緒，正式流程返回合法錯誤，測試可注入替身。
- 已完成的同步 service 不必強遷至 Graph；X01 逐模組決定長流程與同步用例邊界。切換時以 TaskType／引擎版本控制，保持進行中 run 的 checkpoint 與決策引用，沿用本節原回退方案。

## 8. 會議結論與後續分工

| 待確認事項 | 建議確認者 | 決議／負責人／日期 |
|---|---|---|
| 是否已解除文件規劃期的開發限制（R-05） | 小組、決策者 | ＿＿ |
| Royee 主責、協作或只交付評估，最新 main SHA、工作分支與認領方式；CORE-3／7 分工 | 小組、CORE-6／3／7 | ＿＿ |
| 規格差異 R-01～04：PARTIAL、checkpoint／Run／心跳命名、BDD 缺口 | 架構師、PM、SA、CORE-3／6／7 | ＿＿ |
| 選 PREC 或 DLVR，是否先執行 PoC-A，是否等 D01 完成 | PREC、D01、CORE-6 | ＿＿ |
| 方案 A／B、型別歸屬、節點服務注入及 ADR | 架構師、Core | ＿＿ |
| Python 版本、LangGraph 依賴、分層規則與 R2 範圍 | 架構師、開發負責人 | ＿＿ |
| PoC-B 測試庫、檢查點保留期、權限與清除條件 | 資料庫、CORE-6 | ＿＿ |
| 核可目標出現新版時的處理方式與 BDD 補測 | PM、SA、測試負責人 | ＿＿ |
| Q-005 成本單位、重複計費與少算的容忍度、重試與對帳政策 | PM、模型閘道負責人 | ＿＿ |
| 個資偵測升級、遮蔽歸屬與中間回應保存政策 | ONPR、Core | ＿＿ |
| CORE-7／X01 交接、正式註冊時點、回退與舊機制移除 | 各工單負責人 | ＿＿ |

### 8.1 本輪額外決議（Integration Matrix）

| 待確認事項 | 建議窗口 | 決議／負責人／日期 |
|---|---|---|
| 六個 main Service 的 API／函式入口是否可作為適配契約？固定 Reference、真人身份、錯誤模式、owner 與測試責任 | 各模組 owner、SA | ＿＿ |
| X01 的正式順序及同步 service／長任務分界（勿把所有 CRUD 變成 Graph） | X01、D01、CORE-6／7 | ＿＿ |
| DLVR branch 的 task type／handler／交付契約、採用決策、撤回與模型計費驗收 | DLVR owner、CORE-3／4 | ＿＿ |
| GUIDE backend＋frontend 的 stage API、讀取投影及未就緒呈現 | GUIDE／前端 owner | ＿＿ |
| HONG design workflow 的 ResearchPackage/HandoffPackage 到 main Ref 映射、formal adapter、Gateway 及人工確認 | HONG、SA、CORE-6 | ＿＿ |
| Luke POC 實際可用 commit、函式入口與接入 owner；確認 merge/luke_poc 同 main 不代表已可接 POC | Luke、SA | ＿＿ |
| 其餘無實作的 SRS 模組之可交付契約、時程和測試替身限制；不指派 Royee 代寫其業務 | PM、各 owner | ＿＿ |

**建議決議優先序**：先確認開工許可與 CORE 邊界，再選 PoC-A 及負責人；PoC-B 另核准，正式 Adapter 與 X01 遷移另審。

**本次決議**　□ 保留評估（仍在文件規劃期）　□ 已確認可開工且僅核可 PoC-A　□ 核可 A 並在條件達成後執行 B　□ 修訂後再議　□ 暫緩

**PoC-B 啟動條件與核對人**　＿＿＿＿＿＿＿＿　　**正式整合**　另案審查

**下一次檢視**　日期＿＿＿＿　召集人＿＿＿＿　預期交付物＿＿＿＿

---

**查核資料與限制**　Claude 修訂版整合計畫 v2（2026-12-23）、Codex 前兩輪交叉驗證及本次追加 main 靜態審查。再次查得 HEAD d9a9c56；Alpha 及 Issue 沿用歷史快照。判斷以受查檔案及呼叫路徑為限，不排除其他分支或本地尚未合入的成果。七種計費情境均為待驗假設；未執行測試、未驗證實際扣款，亦未驗證 LangGraph、PostgreSQL 與 Celery 聯合運作。架構方案 B、分工、PoC 與施工順序均為建議，未核准、未實作；此次只更新討論文件，未修改 GitHub。

**v0.4 追加查核限制**：本次修訂整合已保存的 Integration Matrix v0.1（同 main SHA），沒有再次連線 GitHub、重新執行 pytest、呼叫模型或驗證實際跨行程 checkpoint。其分支比較、檔案樹及入口為該次唯讀審查快照，非成員最新本機開發狀況或正式認領證明。所有新增 Adapter、排序與責任窗仍為提案。保留原始計畫，未提交、未合併、未修改遠端。

[main]: https://github.com/Zenobia000/ai-product-design/tree/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab
[i40]: https://github.com/Zenobia000/ai-product-design/issues/40
[i116]: https://github.com/Zenobia000/ai-product-design/issues/116
[i139]: https://github.com/Zenobia000/ai-product-design/issues/139
[i153]: https://github.com/Zenobia000/ai-product-design/issues/153
[i187]: https://github.com/Zenobia000/ai-product-design/issues/187
[alpha]: https://github.com/Zenobia000/ai-product-design/tree/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/
[py]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/pyproject.toml
[lint]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/pyproject.toml#L75-L99
[srs]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/00-CORE-core-shared-capabilities.md
[ops]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/contracts/ops.py#L13-L24
[execute]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/runs.py#L226-L264
[resume]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/runs.py#L179-L206
[gw]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/model_gateway.py#L75-L119
[worker]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/worker.py#L26-L50
[prec]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/prec/jobs.py#L51-L128
[tests]: https://github.com/Zenobia000/ai-product-design/blob/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/tests/README.md
[flows]: https://github.com/Zenobia000/ai-product-design/blob/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/app/agents/agent_00_orchestrator/workflows/__init__.py#L32-L46
[approval]: https://github.com/Zenobia000/ai-product-design/blob/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/app/agents/agent_00_orchestrator/approval.py#L110-L119
[agent]: https://github.com/Zenobia000/ai-product-design/blob/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/app/agents/agent_00_orchestrator/agent.py
[reg]: https://github.com/Zenobia000/ai-product-design/blob/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/app/agents/agent_00_orchestrator/registry.py#L20-L38
[dispatch]: https://github.com/Zenobia000/ai-product-design/blob/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/app/agents/agent_00_orchestrator/dispatcher.py#L28-L71
[router]: https://github.com/Zenobia000/ai-product-design/blob/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/app/agents/agent_00_orchestrator/router.py#L33-L69
[mocks]: https://github.com/Zenobia000/ai-product-design/blob/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/app/agents/agent_00_orchestrator/mock_agents.py
[planner]: https://github.com/Zenobia000/ai-product-design/blob/8421ae3626af30e1067e58320aa41b3e950f199d/insightdock-backend/app/agents/agent_00_orchestrator/planner.py#L12-L23
[fr22]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/00-CORE-core-shared-capabilities.md#L232

[head]: https://github.com/Zenobia000/ai-product-design/commit/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab
[freeze]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/CLAUDE.md#L7
[slices]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/00-CORE-core-shared-capabilities.md#L79-L91
[srs-progress]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/00-CORE-core-shared-capabilities.md#L26
[frs]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/00-CORE-core-shared-capabilities.md#L220-L232
[fallback]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/runs.py#L139-L169
[run-contract]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/contracts/ops.py#L35-L68
[done]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/runs.py#L171-L177
[partial]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/runs.py#L244-L294
[api-actions]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/api.py#L125-L140
[api-fallback]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/api.py#L415-L427
[gate-test]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/unit/test_run_gate.py#L40-L103
[stalled]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/runs.py#L208-L223
[settings]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/settings.py#L57-L59
[main-service]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/main.py#L58-L79
[adr2]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/04_adr/ADR-002-langgraph-workflow-orchestration.md#L128-L155
[adr6]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/04_adr/ADR-006-async-task-queue.md#L105-L169
[retry-spec]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/06_api/CORE-3-orchestration-api-draft.md#L67-L76
[test3]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/unit/test_core3.py
[runs-test]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/unit/test_runs.py
[recover-test]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/unit/test_recover_stalled.py
[bdd02]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/bdd/steps/test_02_ai_precheck.py
[bdd07]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/bdd/steps/test_07_onprem_sensitive_analysis.py

[matrix]: https://chatgpt.com/library?file_id=libfile_71bc4d0094288191b3dd4a4d7d583274&account_id=7ed1e4f9-1306-466a-beb6-6b928028d0d6
[router-main]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/main.py#L88-L112
[routing-config]: https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/configs/model-routing.yaml#L1-L23
