# InsightDock — CORE-3 實作與驗收計畫

**文件版本：v0.3 · 2026-12-28（Asia/Taipei）· MVP Architecture Reconciliation**

- 上位基準：[plan.md v0.5 r1][p5]（2026-12-28，§0.1–0.8、M01–M12）；原 CORE-3 v0.1 完整保留於附錄 A。續跑配套：[CORE-6_Implementation_Plan.md v0.1][p6]。
- Repository：`Zenobia000/ai-product-design`。
- 審查快照：main [d9a9c564][m-main]、feat/mvp-merge [c6713eed][m-head]；兩者差異 ahead 764 / behind 0（2026-12-28 審查時，含匯入歷史）。MVP 分支已移除舊 demo 後端 [b82fcea4][m-remove]，尚未確認其成為核可的正式開發基準。
- 本版依據上次唯讀架構審查、固定 SHA 的局部補審與修正後上位計畫重新規劃，沒有再次全倉掃描、沒有執行 pytest、Docker、真實模型或修改 GitHub。所有新增測試均為提案／NOT RUN。

> **決策優先：先決定基準與分工，再動程式。** 若採 MVP，沿用現有 LLM 共用入口、預算、journal、LangGraph 與 tester；僅補足 CORE-3 正式需求。不新增第二套 ModelGateway runtime、預算帳本或 Orchestrator。附錄 A 屬舊 main 的歷史快照，不可直接把其中路徑、migration、狀態及測試預期套到 MVP。

## 0.1 小組決策與開工閘門

| 上位決策 | CORE-3 需確認 | 建議／輸出 |
|---|---|---|
| D5-01 | 正式基準是 MVP 還是舊 main | 建議 MVP 路線 A；若選舊 main 路線 B，附錄 A 仍可參考，重新查核 HEAD 與介面。只選一套權威 |
| D5-02 | 文件規劃期解除與開工許可 | 未許可只寫文件、唯讀；PoC、正式遷移與 PR 分開核准 |
| D5-03 | CORE-3、6、7 及既有 LLM/DB/tester owner | 建議 Royee 主持差距、成本與失敗契約測試；是否實作、誰擁有檔案由小組認領 |
| D5-04 | 預算硬／軟上限，Q-005、project/run/judge scope | 建議 Hard Cap 與統一總額（額度數值待核准）；若採 Soft Cap，須定義最後一筆上界與判定額度、測試及使用者告知 |
| D5-05 | Run 狀態、人工重試、通知、路由、版本、PARTIAL 重試、受理閘 | 依 SRS/ADR/API 凍結正式契約；未決不改公開 API、OpenAPI、前端狀態 |
| D5-06 | PostgreSQL checkpoint/ledger、Celery＋Redis、雙佇列 | 若沿用 SQLite 作階段性 demo，明訂豁免；不以單行程測試宣稱跨 Worker 完成 |
| D5-07 | 資料隔離、測試、真實模型額度 | Mock only、專用測試 DB、禁外網與金鑰；機敏／未知不可外送。真實 API 另核准 |
| D5-08 | 分支、整合與回退 | 固定核可 SHA、單任務分支、各 owner 審查，回退先排空／核帳，禁止直接合併 |

**開工前必填：** 基準 SHA＿＿、CORE-3 owner＿＿、LLM owner＿＿、DB owner＿＿、CORE-6 owner＿＿、CORE-7 owner＿＿、核可人／日期＿＿、政策決議紀錄＿＿。未決 D5-01／02／03 不開工；未決 D5-04／05／06 不修改共享契約或做正式 migration。

## 0.2 不重複開發：現況與缺口

MVP 相對舊 main 的實際後端根為 `_import/idea2poc/backend/`；以下 app、agents、tests 路徑皆相對此目錄，除 deploy 與 docs。MVP 的[正式 CORE SRS][m-srs] 檔案 blob 仍與 main 相同（`7c63c0143a81afb20f064cf35e17c7de6ee66c99`），CORE-3、6、7 標未開始。程式已存在不等於 SRS 已驗收。

| 能力／現成入口 | 已有證據 | 不做／需要補強 |
|---|---|---|
| 專案、內測輪次預算 | [app/budget.py][m-budget] limit_for/status/check/check_run/provider；judge_extra | **沿用。** 不重寫 budget service。確認 D5-04 各 scope 值、zero/NaN/缺價格處置；總額是否納入內測及額外 judge |
| 模型文字呼叫 | [agents/common/llm.py][m-llm] complete/complete_json、Hold、fallback/deadline、MAX_LOST_RETRIES | **沿用。** 盤點實際 retry 層級，將交易式保留接進 Hold 邊界；不另開 LLM client |
| 工具模型呼叫 | [agents/common/llm_tools.py][m-tools] converse、Hold、SDK max_retries=0、有限步驟 | **沿用。** 與文字路徑共用同一 ledger、路由、計數；不可用工具呼叫繞過 |
| 用量、在途 journal | [app/usage.py][m-usage] sink/in_flight/try_register_sink；[app/db.py][m-db] llm_usage/llm_in_flight、add_usage/landed/book_cut_off | **沿用。** 補穩定 attempt ID、跨程序原子保留、結算與 journal 同交易或可冪等 reconcile；不要另建不同權威帳 |
| 行程內併發 | [Hold.before/after/done][m-hold] Condition、paid/may_cost、shared scope | **沿用或改成相容 facade。** _holds 只在單一 process；當沒有其他在途請求可允許最後一筆超額。補多行程驗收，不能把原測試期望當成硬限 |
| 失敗與重試 | [app/orchestrator.py][m-orch] retry/resume、錯誤事件；[app/runner.py][m-runner] deadline、Future.cancel | **沿用。** 逾時不等於 thread 終止，補執行權 fencing、lineage 次數、未知扣款的 retry 政策 |
| 0→1 LangGraph | [app/graph.py][m-graph] interrupt／build_graph、SQLite checkpoint | **不重做。** CORE-6 owner 對照 run_id/固定版本/PG/重投；CORE-3 僅輸入 call identity、回傳 policy outcome |
| 1→100 內測 | [app/testing/runs.py][m-runs] start/stop/resume/analyze/after_restart；[agent_steps.py][m-steps] | **不重做 tester。** 內測 paused_budget、attempt、judge 等是不同流程；與 0→1 共用費用入口但各自有生命週期 |
| 部署防護 | [compose.yaml][m-compose] fake/scripted、隔離；[compose.real.yaml][m-real] 要求 API Key 及兩項預算，LLM_MAX_RETRIES=1 | **沿用。** 付費配置存在不等於已安全；確認無其他付費入口、未核准前禁用 real 模式 |
| 通知、狀態與路由 | SSE budget_exceeded/error、內測 paused_budget、模型 fallback | **部分功能。** 不等於正式 CORE 通知、六狀態、機敏路由／人工 retry-onprem；需契約及測試 |

### 0.2.1 細部風險接單（對應 plan.md v0.5 r1 §0.2.1）

| 上位問題 | CORE-3 修正責任與驗收 |
|---|---|
| M01/M02 | 啟動不得把其他活 Worker 的在途帳批次結清。穩定 attempt_id、單一結算、dead lease recovery、未知費用重查；B05/B06，W3b/W5 |
| M03 | 現有 Hold 最後一筆放行、limit≤0 與 scope 差異是待定政策，不是已核可 hard cap；B01–B04，W3a/W5 |
| M04/M06 | timeout 舊 epoch 禁止新呼叫、結果與 checkpoint 覆寫；graph 啟動 task/artifact/事件等副作用不能用模型帳本代替 receipt；B07/B08/G04，W3c/W5 |
| M05/M07/M08 | 由 CORE-6 固定 run_id/visit/graph revision、gate accepted/applied/advanced、reopen 新 generation；CORE-3 不重做 graph；G01–G04/G06 |
| M09/M10 | usage 原始回覆、錯誤、快照須依 NFR 遮罩／分級；sink 初始化未成功或未確認 journal 可寫時，付費不得出網。dotenv 及 SDK transport 隔離；B09–B11 |
| M11/M12 | 既有 tester 的版本校驗、CAS resume、after_restart 保留；驗跨 process、每 run 成本歸屬及兩條路徑；W7 同步文件、owner、契約，G06 |

補審依據：[啟動入口][m-r-main]、[agent_node][m-r-node]、[gate][m-r-gate]、[tester resume][m-r-test-run]；屬靜態風險，不宣稱已出現重扣或資料外洩。

### FR 對照及完成條件

| FR | 本版交付範圍 | 依賴／驗收 ID（對應上位計畫） |
|---|---|---|
| FR-CORE-10 | retry 由失敗節點接續、人工替代可繼續、重複請求只執行一次 | CORE-6/7；B07/B08/B12、G02/G03/G04 |
| FR-CORE-11（CORE-1）／12 | 敏感或未知以最嚴分級固定地端，地端不可用不轉雲；人工結果標記 | 模型 owner＋資料負責人；B10、B12 |
| FR-CORE-13 | 每個實際 attempt 可追溯 route、用量、耗時、模型、成本；成本閘與穩定核帳 | B01–B09；跨行程最終驗收依 CORE-7/DB |
| FR-CORE-16 | PARTIAL 列各未達原因與已完成 refs；不得觸發 DONE-only，非法結果不得令服務掛掉 | B12、G06 |
| FR-CORE-19 | ERROR/BLOCKED_BUDGET/PARTIAL 對所有授權專案成員各一次持久通知，可讀狀態及連結 | B11；CORE/前端 owner |
| FR-CORE-21 | 雲端不可用，由人按改地端才產生新 run；原 ERROR 保留、retry_of、操作者、固定 input_refs | B10、G02/G04/G06；CORE-6/7 |
| FR-CORE-14/17/18/20/22 | 核可、Checkpoint、Worker 心跳與換軌契約 | CORE-6/7 主責，CORE-3 提供整合驗收 G01–G06 |

**待決規格衝突沿用 v0.1：** PARTIAL 是否可重試、受理時已用盡則不入列的語意、人工重試的限次、通知持久與 de-dup、預算 Q-005。既有 SRS 只要求達上限後停止新增計費；Hard Cap 是額外強化提案，不能將符合已核准 Soft Cap 的最後一筆超額直接判 FAIL。

## 0.3 優先風險與解法（以 MVP 為條件式基準）

| 優先級 | 風險／重現條件 | 修改方向（候選，不是現況） |
|---|---|---|
| P0 | 兩 process 同時讀已花成本、各自通過行程內 Hold | 在權威 store 做同交易原子 reserve/CAS；不同連線及不同 process 競爭均受共同限制 |
| P0 | journal 已寫、送出未回；或 add_usage 已成功、landed 尚未刪除就 crash | 用同一 attempt_id 冪等結算／journal 移除，同交易或可恢復程序；unknown 不當零，也不可重複扣 |
| P0 | timeout 後使用者立即重試，舊 thread 未真正停止 | 共享執行 epoch/lease、舊 epoch 不得新發 request 或提交晚到結果；已送出費用仍計 |
| P0 | 最後一筆超支與 judge +20%；project/run 預算各自獨立 | 明定 D5-04 scope 與上限。Hard cap 擋不足的 reserve，Soft cap 明訂單次最壞上界、超額上限及判定額度 |
| P0 | fallback、SDK、JSON repair、工具回合、人工 retry、Worker 重投各有上限，但總次數相乘 | 持久化 lineage-wide provider attempt count、deadline、token/cost 上限，統一 retry owner；不要再加無界外層重試 |
| P0 | 機敏資料走不同 LLM 或工具入口、模型 fallback 跨路由 | 由受驗證來源取最嚴 sensitivity，路由在 run 受理時固定；文字與工具均 fail-closed |
| P0 | DB 讀寫失敗／價格未知，仍允許付費 | 禁止未核准 reservation 的模型呼叫；只有明示不計費的 fake/local 可依政策續行 |
| P1 | SSE、project failed、內測 completed 對外被誤當正式 CORE 狀態 | 契約 adapter 與通知 outbox；不可直接把 project delivered 或 tester completed 映射 DONE |
| P1 | usage.sink 會保留原始模型回覆 | 敏感字串、prompt、回覆與金鑰不得進正式日誌/用量/通知；診斷路徑做獨立資料保護審查 |

現有程式說明行程內最多一筆超額，但跨行程尚未驗證。已知付費帳單異常不是 MVP 或 main 已造成的證據；保留 v0.1 §1.1 歸因界線：需由授權者依 provider request ID、Key 別名、時間窗、模型及用量核對；開發工具消耗與產品 runtime 分開。

## 0.4 最小技術方案：沿用 llm／llm_tools、擴充一套權威 ledger

```mermaid
flowchart TD
  A[既有 Orchestrator / tester] --> B[既有 llm / llm_tools 共用入口]
  B --> C[固定 route 和 attempt identity]
  C --> D[持久原子預留與共用次數閘]
  D -->|拒絕| E[既有錯誤處理與狀態投影]
  D -->|允許| F[現有 provider adapter 單次嘗試]
  F --> G[冪等結算或 unknown]
  G --> H[流程 checkpoint / 可追溯結果]
  G --> E
  E --> I[持久通知與人工決策]
```

1. 由 Core 及既有 Orchestrator/tester 提供受授權的 project_id、run_id 或明確的 run 映射、node_id、輪次、logical_call_key、attempt_id、execution_epoch、route 與定版 input refs；不用 project_id 當全部 run 的唯一計費冪等鍵。人工 retry 與新 onprem run 共享核准的 lineage-wide 次數及費用規則。
2. 共用預算入口先驗價格表、有限且非負額度、token 上界與貨幣精度。固定精度 NUMERIC 或微貨幣整數，保守估算包含 tool/schema/reasoning 等提供者計價項。無法可靠估上界時，Hard Cap 下不放行真付費；不默認未計費。
3. 同交易按固定順序鎖適用 scope（例如 project→run，若另有 shared cap，固定 shared→project→run），查 settled＋pending＋unknown exposure，再 reserve（reserved／unknown 每 attempt 只計一次）。logical_call_key 代表邏輯呼叫，actual provider attempt_id 每一次可能計費的嘗試獨立且穩定；每 attempt 的 dispatch claim 唯一。reserve 交易不跨網路 I/O；送出前 CAS 確認 permit 與 execution epoch，持久標記 dispatch/sent 或不確定；不能把 CAS 與外部網路呼叫當原子交易，claim 後 crash 一律保守判定並核帳。
4. `llm_in_flight.key` 已是現成 journal key；擴充其跨 process 的權威身分與 `llm_usage` 的可追溯唯一 attempt，不必另建一套獨立 budget service。可將新交易介面放入既有 store 或經 owner 核准的 port；保留既有 usage 報表／SSE 輸出語意。若需要新表，只是同一 ledger 的 schema 改版，不雙重扣款。
5. provider 已知實際用量，settle 以 attempt_id 冪等、同交易變更餘額、記 usage 與釋放預留；明確未送出／不計費才 void。失敗、遺失回覆或中斷可能已計費時，採 unknown（保留最壞費用或保守入帳，不能兩頭加總同一 exposure）；核帳調整不可增加第二份事件。重啟的 recovery 只處理已確認失效 lease 的未決請求，禁止沿用啟動時全域 book_cut_off，也不把其他活 Worker 的 journal 當成已中斷。舊 epoch 的已送出用量可由帳本 reconciliation 安全入帳，但絕不可因此恢復舊 epoch 的結果／checkpoint 寫權。
6. 既有 MAX_LOST_RETRIES=1 與 SDK retry=0 保留為基線；對未知費用是否允許額外一次重試明確依核准政策，若允許必須以不同 attempt_id 取得新 reserve、保留前一筆 unknown，且總次數有界。不靠重新送出當成核帳。不宣稱 provider 未支援時能保證 exactly-once billing。
7. 付費啟動與每路徑都需驗證 sink/journal 實際健康；try_register_sink 吞例外、Hold journal 缺失均不得默認允許付費。真 transport 及工具端外網隔離優先於 mock flag。
8. 若實際費用超過預留（價格變更/供應商超估算），完整入帳、凍結後續付費、明確告警，不以限制帳本數字掩蓋真費用。Hard Cap 保證受可靠估價、唯一入口及 provider 行為約束，不等同整個 Key 或帳戶一定不超支。

### 預算政策及可重現測試數字（皆非實際金額）

| 政策 | 示例 L=1.00，已用 0.60，下一筆 worst-case=0.60 | PASS 定義 |
|---|---|---|
| Hard Cap（建議） | 剩 0.40，不送出 | provider 次數 0；settled＋pending ≤1.00；停在核准阻擋狀態，不影響真人流程 |
| Soft Cap（待決備選） | 只在政策允許且無其他未決超額的情況放行最後一筆；上界由 policy 定義 | 超額不超核准 bound，不能被多 process 同時穿透；之後正成本呼叫 0 次 |
| Judge extra | 內測上限 0.80，現有預設額外 +20%（0.16） | 若批准額外 0.16，判定部分上限 0.96；是否仍需 project cap 同時生效由 D5-04 決定 |
| 無付費 | fake／明確零金額地端／人工 | 金額閘不得阻擋有效真人操作；資源路由/本機配額仍生效 |

`reserved / sent / unknown / settled / void` 為建議內部 attempt 狀態，不是新的 RunStatus。金額 scope、上限、幣別、週期、重試／token 數值未核定前不得假定。硬上限測試與軟上限測試不能混為同一組無條件預期；政策須固定在測試設定並驗 public error 語意。

## 0.5 實作工序（對應上位 plan.md v0.5 §0.5）

| WP／上位順序 | 實作範圍及優先級 | 候選檔案與交付 | 開始／退出條件 |
|---|---|---|---|
| W0／0 | 鎖定基準、owner、開工 | D5 決議、Issue／PR／固定 SHA、測試現況 | 未核准只文件 |
| W1／1 | 既有契約對照 | app/budget.py、usage.py、db.py、llm.py、llm_tools.py、app/testing/runs.py、app/orchestrator.py、OpenAPI；確認 actor/route/attempt/scope | 每入口、每付費路徑、狀態和實際缺口列清楚；已有效的機制註記「沿用」 |
| W2／2 | 先現有測試，再補紅燈（P0） | tests/test_flow.py、test_mvp_contract.py、test_c3_runs.py、agents/common/tests/test_cost_accounting.py；新增未覆蓋 case | Mock/spy 驗實際 provider 次數，既有 baseline 記錄；可重現缺口才動相應程式 |
| W3a／3 | 計價／預算政策、單行程閘及 fail-closed（P0） | app/budget.py、agents/common/llm.py、llm_tools.py、配置；共用入口與政策測試 | D5-04/05/06 核准相關變更；B01/B02/B04/B09、錯誤類型、零成本用例先綠 |
| W3b／3 | 共用 attempt ID、journal crash 和核帳（P0） | app/usage.py、app/db.py、Hold/相容 adapter；現有 tables 增量或 store port；新測試隔離 store | B05/B06/B09；單行程及 mock 跨行程、重新啟動回歸。正式 DB migration 仍需核准，不另寫第二帳 |
| W3c／3 | 有限重試與逾時防護（P0） | llm.py、llm_tools.py、runner.py、現有錯誤映射；Orchestrator/tester owner 協作 | B07/B08 的單行程部分；跨 Worker fencing 接 W5；不能單靠 Future.cancel |
| W4／4 | CORE-6 PoC-A | 既有 graph/orchestrator，三節點、interrupt、resume、重複提交/版本隔離 | G01/G02；CORE-3 identity、mock 成本 trace 可追溯，不開第二引擎 |
| W5／5 | CORE-6/7 PoC-B、正式交易與 lease | 經核准的 store migration、PG checkpoint、Celery/Redis 與 lease/heartbeat；實際兩 Worker 共用 ledger | B03/B06/B08、G03/G04/G05 真跨 process；PoC-A 通過及 D5-06 核准才開始 |
| W6／6 | CORE-3 完整失敗政策 | 既有 router、app/testing/runs.py、通知持久 store/adapter、固定路由、PARTIAL/manual/retry-onprem；前端 owner | B10/B11/B12、G06；跨 Worker 依賴通過才宣稱完整 |
| W7／7 | 正式契約回歸及移交 | 兩條流程、FR-CORE-22、CORE-1/2/4、NFR-CORE-02/03/07/08；安全、部署、文件 | 所有必測 PASS、0 必測 SKIP，PM/SA 簽核；實際雲端支出另審 |

W3 低耦合測試／設計可與 W4 平行；跨 process 實證與正式 CORE-3 完成一定依 W5/W6。RACI 待 owner 認領；Royee 建議主責需求差距、QA 紅燈、跨行程 ledger／契約證明；既有 LLM/DB/Orchestration/tester owner 保持各自模組決策權。新檔路徑是**候選**，先檢查有無同類測試與現有 owner 正在施工；已有正確案例直接重跑，不再另寫一份。

## 0.6 pytest 詳細驗收：先沿用，再補缺口

### 已有測試盤點（上次唯讀已確認，尚未執行）

| 檔案 | 已有入口／證明範圍 | 不可當成已證明 |
|---|---|---|
| [agents/common/tests/test_cost_accounting.py][m-testcost] | test_a_batch_passes_the_limit_by_one_request_at_most、test_the_tool_path_and_the_text_path_see_each_other、test_a_lost_answer_is_booked_and_asked_for_once_more_only、test_nothing_more_is_sent_until_the_record_is_written、test_a_test_round_and_the_project_have_separate_limits | 真跨 process 原子 reserve、硬上限、crash window 的冪等核帳 |
| [tests/test_flow.py][m-testflow] | test_duplicate_decision_once_and_timeout_and_budget、test_restart_marks_running_projects_failed_and_retry_resumes、test_budget_provider_is_single_source | process kill、正式 run_id 續跑／CORE 契約 |
| [tests/test_mvp_contract.py][m-testcontract] | test_budget_pause_then_raise_and_continue、test_committed_openapi_is_up_to_date、內測狀態與結果契約 | 正式 CORE-3/6/7 SRS 全部完成 |
| [tests/test_c3_runs.py][m-testruns] | test_budget_pauses_and_resuming_redoes_only_the_interrupted_persona、test_one_run_at_a_time_and_stopping、test_starting_needs_the_versions_the_user_saw | 這是匯入專案 C3 內測階段，**不是** CORE-3 驗收 |
| [tests/test_budget_real_llm.py][m-testbudget] | test_real_llm_calls_stop_at_project_budget、test_starting_again_in_one_process_records_each_call_once；讀過案例名稱與相關斷言 | 檔名不是安全保證，執行前須確認 fixture 完整 mock provider，沒有真的出網 |
| agents/common/tests/test_llm_guards.py、test_fallback.py、test_llm_tools.py、tests/test_no_real_models.py | 上次只確認檔案存在；執行前由 owner 查測試覆蓋 | 不宣稱它們已包含任何特定驗收斷言 |

### 新增／擴充 case（與 v0.5 的 B01–B12、G01–G06 同 ID，名稱皆為提案）

U=單元測試；C=契約／真 store；I=整合（含跨行程）；A=跨 owner 正式驗收。優先在既有對應測試檔擴充；若沒有適合檔案，經 owner 同意才新增 `tests/test_core3_budget_contract.py`、`tests/test_core3_runtime_contract.py`、`tests/test_core3_failure_contract.py`。不先建立空殼或執行未存在的測試。

| 上位 ID／層 | pytest 候選測項 | 量化／可斷言的 PASS |
|---|---|---|
| B01 U | test_cap_blocks_paid_provider_and_manual_continues | L=1.00、spent=1.00，spy 真正 provider calls=0；回核准阻擋狀態、人工提交仍成功 |
| B01 U | test_reject_invalid_paid_budget_or_unknown_price | parametrize 缺值、負值、NaN、Infinity、無計價、不可估上界；付費入口 fail-closed，0 calls；零付費路徑按政策 |
| B02 U/C | test_same_process_reservations_follow_cap_policy | 8 threads 用 barrier、L=1.00、每筆 0.60；Hard Cap 僅一筆能送，其餘 0 calls，exposure≤1.00；Soft Cap 對應核准界線且不可多人同時超額。現有 batch 測試保留為軟限回歸 |
| B02 U | test_exact_limit_and_unused_reserve | 分三個獨立 fixture：0.60＋0.40 剛好通過；實際 0.20/預留 0.60，結算後餘額釋放 0.40；已達 1.00 時再請求 0 calls |
| B03 C/I | test_two_processes_cannot_double_spend_same_wallet | 真獨立 process／連線、共享核准 DB、同步 gate；每筆 0.60，L=1.00，Hard Cap 僅一筆，Soft Cap 不超 bound；不用同 process lock 模擬當正式證據 |
| B03 C | test_attempt_claim_is_unique_across_connections | 相同 attempt_id 10 次競爭，最多一個 dispatch claim；測試 transport 最多一次送出，外部 exactly-once 不承諾；不同合法 key 受同一 scope |
| B04 U/C | test_project_run_judge_scopes_follow_approved_policy | project/run/judge 各 scope 與總額依決議；拒絕的 scope 無部分 reserve；額外 20% 依核准啟閉，judge 不可繞過 |
| B04 C | test_shared_budget_across_projects_if_approved | 若核准 shared cap，兩專案同時搶只夠一筆的 shared budget，恰一成功，兩層帳無幽靈保留；未核准列 N/A 決議，不能假裝已實作 |
| B05 U/C | test_lost_response_and_missing_usage_book_unknown | 已送出逾時、成功但無 usage、失敗且有已知 usage 分組；未知 exposure ≥保守核算，已知 cost 照實；每次實際 attempt 有紀錄，非 0 元代替未知 |
| B05 U | test_unknown_retry_requires_new_permit | 依政策零或一次額外 retry；若重送，使用新 attempt ID 和有效 reserve，前一 unknown 仍保留；不將重送視為對帳 |
| B06 C/I | test_crash_windows_reconcile_once | 注入 reserve 後／送出後／usage commit 後未刪 journal／settle 後再重啟兩次；每 attempt 一筆權威 exposure，無重扣、無漏計，未知不釋放 |
| B06 C/I | test_recovery_leaves_live_worker_holds_intact | worker A 正在途、B 啟動 recovery；B 不將活 lease 誤算 cutoff，不刪 A reservation；死 lease 才核對 |
| B06 C | test_settle_replayed_and_cost_above_estimate | 重送 settle 恰一次；actual 超估仍照實入帳、凍結付費與告警，不截成 reserve |
| B07 U/I | test_provider_retry_budget_across_text_tools_fallback_requeue | transport spy 測 401/403/invalid/429/503/timeout、repair/tool/fallback/retry/requeue；各狀況不超核准 lineage attempt cap；持久計數不因 restart 歸零 |
| B07 U | test_retry_respects_deadline_and_backoff | fake clock 模擬 Retry-After、耗時、工具回合；deadline 後 provider calls 增量=0；無無限迴圈 |
| B08 U/I | test_timed_out_execution_cannot_send_or_publish_after_retry | event 控制舊 thread/worker 遲回；新 epoch 獲權後，舊 epoch 不能再送/寫結果/覆寫 canonical checkpoint；舊的實際成本仍核帳 |
| B09 U/C | test_storage_failure_prevents_paid_request | DB 讀不到／INSERT fail／commit fail，provider calls=0；多 scope rollback；服務不崩潰且可恢復 |
| B09 U/I | test_unregistered_sink_or_missing_journal_blocks_paid_transport | 模擬 sink 註冊例外、journal 缺失、dotenv 意外有假 Key；文字及工具路徑均 0 真 transport calls，明確錯誤 |
| B10 U/A | test_sensitive_unknown_and_mixed_sources_stay_local | fake external spy 有可用對照組；機敏/未知、混合來源、地端失敗與 fallback 時外送 calls=0；真人替代有來源 |
| B10 I/A | test_onprem_retry_creates_new_run_only_on_human_action | cloud unavailable 前後未按則無 local 呼叫；核准操作者重送同 key 10 次，唯一新 run，固定 refs、route_override、retry_of、原 ERROR 不動 |
| B11 I/A | test_failure_notification_idempotent_per_member | parametrize ERROR/BLOCKED_BUDGET/PARTIAL，N 位授權成員各一筆、重投不加筆、新失敗事件另記；重啟仍在，未讀/已讀與他案權限有效 |
| B11 I/A | test_notifications_and_logs_contain_no_restricted_payload | 注入識別用敏感標記/假金鑰，掃描 usage/raw-output 診斷、通知、日誌、API 公開錯誤均無不允許內容 |
| B12 U/I | test_partial_and_manual_never_trigger_done_only | PARTIAL 列 causes 與完成 refs，無 refs 依契約 ERROR；DONE-only 不放行；manual 人工來源保留、服務可接受下一工作 |
| G01 I/A | test_gate_pauses_and_frees_execution_until_versioned_approval | 三節點 gate 前/後 spy；未核可後節點=0 次、Worker/lease 釋放，核可者/時間/Ref 固定 |
| G02 I/A | test_double_submit_stale_approval_and_run_isolation | 同 request key 多次按只一結果/成本，過期核可拒絕；同 project 不同 run checkpoint 不串 |
| G03 I/A | test_process_kill_node_two_resumes_without_replaying_node_one | 真 kill worker（獨立測試環境），節點 1 次數／費用仍 1；節點 2 未送出情境 resume，結果數同正常流程；已送未知情境依 B05/B06 先保留 exposure、禁止盲重送 |
| G04 I/A | test_fixed_refs_and_checkpoint_crash_do_not_duplicate_effects | 中途新增 input version、模擬結果已寫 checkpoint 未寫，使用原 input/graph 版本、唯一結果及 gate effect receipt；unknown 呼叫依 B06，無盲重送 |
| G05 I/A | test_heartbeat_requeue_is_bounded_and_queue_isolated | 可控 clock、SRS 15s/45s/3 次重排暫定設定；有心跳不重排，耗盡 ERROR(stalled)，local_gpu 滿不阻塞 cloud；成本計數不重置 |
| G06 A | test_core_contracts_regress_and_ui_retry_is_idempotent | CORE-1/2/4 正式契約、六狀態、四層冪等、兩條路徑；F5/API 重送、按鈕連按不多費用／結果、不 crash |

**B01–B12/G01–G06 是上位計畫 ID，本表下多個 pytest case 共享 ID，與附錄 A 舊版自有 B/R/F/N/P/G 編號不同。** 不移除原驗收目標；舊 exact test path 只適用路線 B。必要的 PG、migration、權限隔離、NFR 比較及舊契約測試若仍未達，不得將 CORE-3/6/7 判定 PASS。

### 0.6.1 執行順序與命令（核准後供小組執行，未執行）

先在隔離工作區確認核可 SHA、Python ≥3.11、uv、測試 conftest 與套件 lock；移除正式 Key／dotenv，禁外部網路，使用臨時 IDEA2POC_DB、LLM_MOCK/scripted tester 與 mock transport。部分測試可能刻意改成非 mock 模式以驗錯誤情境，**不可只依賴 LLM_MOCK**，需確保 transport 層不出網（包括 LiteLLM、Anthropic SDK 與工具路徑）。先查 collect-only 及 fixture，再以無付費方式執行。既有受查路徑示例：

```bash
# 在核可 MVP checkout 的 repo 根目錄；POSIX/WSL/Git Bash 範例
git rev-parse HEAD
uv run --project _import/idea2poc/backend python -m pytest --collect-only -q \
  _import/idea2poc/backend/agents/common/tests/test_cost_accounting.py \
  _import/idea2poc/backend/tests/test_flow.py \
  _import/idea2poc/backend/tests/test_mvp_contract.py \
  _import/idea2poc/backend/tests/test_c3_runs.py

# 確認所有 fixture 與 transport 已隔離後才執行
uv run --project _import/idea2poc/backend python -m pytest -q -rs \
  _import/idea2poc/backend/agents/common/tests/test_cost_accounting.py \
  _import/idea2poc/backend/tests/test_flow.py \
  _import/idea2poc/backend/tests/test_mvp_contract.py \
  _import/idea2poc/backend/tests/test_c3_runs.py
# test_budget_real_llm.py 先由 owner 驗明全路徑 mock 才加入。
# 部署靜態測試（已安裝對應 pytest 依賴才執行）
python -m pytest deploy/test_compose.py
```

之後才將新增 case 放入 owner 確認的檔案，依 W3/W4/W5/W6 逐步跑。對 PG 多 process 測試，專用測試容器／schema 必須具獨立連線池，使用 barrier、event 及 fault injection；不要用 sleep 猜競態。實際 kill 過程只作用於無 real key 的測試 Worker；不得向正式 DB 下 migration。MVP 的 PG fixture、Celery 任務入口尚待核准，因此不給未確認可執行的新 PG 命令；若選 main，才依附錄 A §6.1 的既有測試架構重新查核。

### 0.6.2 證據、驗收閘與停止條件

每次 QA 留表：base SHA、test SHA、政策模式/測試預算、mock transport 次數、pytest case/exit code、PASS/FAIL/SKIP 原因、DB 種類、process IDs、settled/pending/unknown 數、通知及結果數、報告位置；禁止保存真金鑰或 prompt。未核准的 Soft/Hard 模式標明未採用；若核准豁免，只屬階段性 demo，不充當正式 PG/CORE-7 PASS。

- **立即 FAIL：** 可估價範圍超核准預算、未預留就呼叫、同一 attempt 重複扣款、unknown 被當 0、超總次數、過期 execution 仍能新送/覆寫、機敏外送、錯誤標 DONE、重複通知、後端崩潰、真人流程被不當擋下。
- **不得放行正式付費：** D5 決議未完成、pricing/usage 不足、關鍵 PG／Worker／契約測試 SKIP、CORE-6/7 依賴未完成、真實模型支出尚未核准。
- **PASS：** 既有回歸 + 所有本次核定必測 exit=0、必測 SKIP=0，逐項附上述可重現證據。這份文件只是驗收設計，所有新增 case 目前 NOT RUN。

## 0.7 交接、遷移及 rollback

1. 以已核可 SHA 開單任務分支，先和 LLM、DB、Orchestrator、tester owner 核對正在做的功能、測試名稱及開放 PR；重複工作併入同一 owner，不直接修改他人 branch。
2. 若正式遷移 SQLite→PG，先核對既有 llm_usage／llm_in_flight、實際 attempt 與未知費用，停發新費用、排空/撤銷 lease、備份與驗證 migration。未能核實舊帳標 legacy_unknown，不丟棄或重置。舊 PG 0001–0003 migration 只適用附錄 A 的 main。
3. 同一時間僅一套有效 runtime、帳本和狀態來源；切換或 rollback 先核帳、保存已送在途、checkpoint、事件及通知，不能因還原版本而恢復已消耗額度。
4. 正式契約變更須由 PM/SA 同步 SRS、ADR、API/BDD、WBS、OpenAPI、部署及前端。v0.5 上位計畫仍是分工與架構決策來源。本輪同步 plan.md v0.5 r1、CORE-3 v0.3、CORE-6 v0.1；GitHub 零改動。

## 0.8 證據索引（固定審查快照）

[p5]: https://chatgpt.com/library?file_id=libfile_a65708a6b4348191b9642b91e5c01349&account_id=7ed1e4f9-1306-466a-beb6-6b928028d0d6
[m-main]: https://github.com/Zenobia000/ai-product-design/tree/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab
[m-head]: https://github.com/Zenobia000/ai-product-design/tree/c6713eed74fd43430b8ed73c32383340a62be93e
[m-remove]: https://github.com/Zenobia000/ai-product-design/commit/b82fcea49802dcc32884346be425c2df52391dfa
[m-srs]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/docs/18_srs/00-CORE-core-shared-capabilities.md
[m-budget]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/budget.py
[m-llm]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/agents/common/llm.py
[m-hold]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/agents/common/llm.py#L927-L1009
[m-tools]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/agents/common/llm_tools.py
[m-db]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/db.py#L431-L470
[m-usage]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/usage.py
[m-orch]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/orchestrator.py
[m-graph]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/graph.py#L1067-L1127
[m-runner]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/runner.py#L56-L85
[m-runs]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/testing/runs.py
[m-steps]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/testing/agent_steps.py
[m-compose]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/compose.yaml
[m-real]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/compose.real.yaml
[m-testcost]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/agents/common/tests/test_cost_accounting.py
[m-testflow]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/tests/test_flow.py
[m-testcontract]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/tests/test_mvp_contract.py
[m-testruns]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/tests/test_c3_runs.py
[m-r-main]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/main.py#L50-L63
[m-r-cutoff]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/db.py#L456-L462
[m-r-node]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/graph.py#L40-L135
[m-r-gate]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/graph.py#L330-L360
[m-r-regen]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/graph.py#L276-L312
[m-r-test-run]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/testing/runs.py#L125-L197
[m-r-test-restart]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/app/testing/runs.py#L478-L494
[m-testbudget]: https://github.com/Zenobia000/ai-product-design/blob/c6713eed74fd43430b8ed73c32383340a62be93e/_import/idea2poc/backend/tests/test_budget_real_llm.py

[p6]: https://chatgpt.com/library?file_id=libfile_758c9c6d3c6481919baedd6c17130f4d&account_id=7ed1e4f9-1306-466a-beb6-6b928028d0d6

---

# 附錄 A｜原 CORE-3 v0.1（main 歷史快照，原文完整保留）

**以下為 v0.1 原稿，僅適用當時的 main 舊架構。** 當中尚無 reservation、外部 client 未落地、檔案路徑、PostgreSQL migration、測試命令和 Hard Cap 主張均不可直接視為新版 MVP 現況或決策。以本版 §0.1–0.8 為優先指引；小組若選舊 main 路線，須重新查核後才以附錄為開發依據。

# InsightDock — CORE-3 實作與驗收計畫

- 文件版本：v0.1（提案，供第四組討論）
- 審查日期：2026-12-28（Asia/Taipei）
- Repository：`Zenobia000/ai-product-design`；範圍：main
- 固定審查基準：[d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab](https://github.com/Zenobia000/ai-product-design/commit/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab)（Merge PR #188；GitHub 回傳最新預設分支 commit，另以 main 直接讀取 ModelGateway 確認 blob 一致）
- 審查方式：GitHub 連線器唯讀、限定 CORE 相關文件、程式、設定、migration、測試及 PREC 消費者；未 clone 全倉、未修改 GitHub、未提交、未合併。
- 驗證限制：本文件是靜態程式碼審查及可重現的測試設計，**未執行 repository 的 pytest、未啟動資料庫或實際模型、未使用付費 API**。既有測試的 PASS 僅能引用歷史紀錄，不等於本次驗收。未檢視其他分支、部署環境覆寫、供應商帳單或實際 API Key 使用紀錄。

## 1. 決策摘要

**不要重寫 CORE-3；先把現有預算閘從「事後超額停止」提升成「呼叫前原子預留＋呼叫後結算」，再接 CORE-6／CORE-7。**

| 優先級 | 發現 | 建議 |
|---|---|---|
| P0 | 預設預算為 null（無上限） | 真正開啟付費路由時 fail closed，要求有效預算與價格表；fake／地端不受雲端金額閘阻擋 |
| P0 | 單次超支與並行超支 | 交易式 reserve → invoke → settle；禁止並行使用同一筆餘額 |
| P0 | 呼叫失敗或程序中斷後可能漏計費 | 每次實際嘗試先持久化；不確定用量保留最大可能成本，等對帳 |
| P0 | 人工重試無次數限制；舊 Worker 恢復不具租約 | 分離人工重試、重排、實際模型嘗試及總呼叫上限；CAS／租約／fencing |
| P0 | 真實雲端客戶端尚未落地 | 外部測試先用 fake；未完成成本防護前禁止正式付費路由 |
| P1 | 新版 SRS 要求的節點續跑、通知、人工改地端未完成 | 與 CORE-6／7 依既有 API 契約整合 |
| P1 | PARTIAL 特殊重試、預算達標時受理語意不一致 | 請架構師確認後才改契約 |

### 1.1 異常帳單事件的歸因界線

小組分享的 API 消耗異常是優先改善成本控制的理由，不是 main 已造成帳單的證據。固定 commit 的 `configs/model-routing.yaml` 全部路由為 onprem，`model.client=fake`；`LiteLLMClient.complete()` 直接拒絕 external。真實雲端計費可能發生在其他分支、個人實驗、設定不同的部署或其他程式；本次無法證實。

建議 PM／管理者在**供應商管理頁或授權的用量匯出**依 Key 別名、時間窗、模型、請求 ID、input/output/cache/reasoning token、重複嘗試與實際金額比對；勿要求組員貼出金鑰、原 prompt 或受限制資料。區分程式開發工具消耗與 InsightDock runtime 消耗；CORE-3 只管走其 Gateway 的 runtime，無法控制其他直接使用同一 Key 的程式。

## 2. SRS 與實際程式落差

依 [S1] SRS v0.2 §1.3／§3.4、[S2] CORE-3/6/7 API Draft 及 [S3] CORE 介面。SRS 檔頭與切片表仍標示 CORE-3、6、7 未開始；[S4] component-coverage（基準為較早整合版）則記錄 CORE-3 有舊程式但未完成切片驗收。兩者不矛盾：舊版基礎有實作，新版 D1/D2 驗收並未達成。

| 需求 | 審查狀態 | 現有實作及證據 | 未完成／驗收缺口 |
|---|---|---|---|
| FR-CORE-10 | 部分完成 | RunService.choose_fallback 可 ERROR→RUNNING、manual 終局，require_done 擋未完成 [C1 L139–177] | 由整個 handler 重跑，不是失敗節點續跑；無持久化 retry_count；併發重試競態 |
| FR-CORE-11（CORE-1） | 基礎已實作 | RoutingTable 拒 sensitive/unknown 外送；Gateway 再檢查；import-linter 禁模組直接接 SDK [C2 L18–36,87–89；C15 L62–116] | Gateway 接收呼叫端 sensitivity，PREC 只傳 prototype.sensitivity [C12 L54–66]；尚須驗整份 prompt 的最嚴分級與所有新模組均經 Gateway |
| FR-CORE-12 | 部分完成 | LocalModelUnavailable 紀錄、無 external fallback；manual 支援 [C2 L105–111；C1 L139–169] | 新需求通知、結構化錯誤碼及所有異常紀錄；全路由失敗測試 |
| FR-CORE-13 | 部分完成（舊門檻後攔截） | BudgetPolicy，成功成本加總，blocked_budget 零成本紀錄，RunStatus.BLOCKED_BUDGET [C2 L39–47,92–115；C1 L251–254] | 預算預留、真實計價、並行控制、失敗／未知用量、總額閘；受理時不入隊語意未落地 |
| FR-CORE-16 | 部分完成 | PartialResult、partial_reasons、require_done [C1 L58–64,171–177,265–294；C3 L58–68] | 多節點 failures[] 與失敗子節點重試；空 result_refs 可能拋 ValidationError，未被 handler try 捕捉 |
| FR-CORE-19 | 未見實作 | run 只有狀態及原因；API available_actions [C3 L35–56；C7 L125–139] | 全專案成員通知、持久化、未讀、去重、授權及 BLOCKED_BUDGET/PARTIAL 通知 |
| FR-CORE-21 | 未見實作 | Fallback 僅 retry/manual/none；無雲端實際客戶端 [C3 L27–32；C7 L414–427；C4 L45–46] | 新 run、retry_of、route_override、操作者、原 run 保留、retry-onprem 端點與去重 |
| FR-CORE-14／17／22（CORE-6） | 舊式人工把關部分完成 | AwaitHuman、resume_run 驗核可版本 [C1 L42–48,179–206] | LangGraph 持久 checkpoint，節點續跑與既有契約回歸 |
| FR-CORE-18／20／22（CORE-7） | 舊式佇列部分完成 | DB jobs、啟動 recover_stalled、單 Worker [C1 L208–235；C5 L26–51；C9] | Celery＋Redis，local_gpu/cloud，獨立心跳、限次重排、執行權 fencing |

### 2.1 規格需要明確決策（不要私自改 SRS）

1. **硬上限屬強化提案**：FR-CORE-13／CORE 介面 §3.9 原文只要求「達到上限後停止」，甚至定義只計 outcome=ok；目前程式基本照做。改為「下一次最壞成本也不可超過」需 PM/架構師接受，修訂測試及正式規格，不能把舊 PASS 說成原規格 FAIL。
2. 金額數值 Q-005 尚未決定。測試可用 1.00、0.60 等虛構成本；不得自訂真實共用預算。建議分案及小組全域／Key 帳戶兩層，單次 run 呼叫／token 上限為額外保險（後兩者屬強化提案）。
3. [S3] §3.1 已達預算「受理但不入佇列」，實際 create_run 一律入隊 [C1 L91–124]；需定義已知用盡時如何回 BLOCKED_BUDGET，以及仍在排隊中之任務在 gateway 再次檢查的雙層控制。
4. [S2] §3.2 只有 ERROR 可 retry，§3.3 卻說 PARTIAL 可重跑失敗子節點；現行 PARTIAL 終局。先保留現契約，由架構師決定新增子節點重試操作或其他方式，不擅自允許 PARTIAL→RUNNING。
5. [S2] §7.2 文字僅點 ERROR／重排用盡，但 SRS FR-CORE-19 與 §10 D4 已含 BLOCKED_BUDGET、PARTIAL；以 SRS 驗收，不擅自增設外部通知管道。
6. 心跳 15 秒、連續 3 次（45 秒）、自動重排 3、local_gpu=1／cloud=4 為文件中接受但仍暫定的假設；人工 retry 限制、每次 token 上限、最大 run 呼叫數、精確計價、影音成本如何入帳、未知成本核帳期限、人工取消需討論。沒有進展但仍有心跳只提示，非自動終止需求；模型呼叫上限和超時可防成本失控，但不能宣稱已防所有死鎖。
7. [S2] 用 attempt 表示系統重排，retry_count 表人工；不要把 SDK 內部嘗試混入兩者。另設持久化 provider_attempt 計數，整個 retry lineage 共享預算。不應由重建 run 重置全域限制。

## 3. 風險清單與重現方法

風險以「程式證據＋可重現條件」評估，非已發生事件。

| ID / 級別 | 問題、觸發情境 | 直接證據 | 預期改進 |
|---|---|---|---|
| R01 P0 | 未設定預算即不限量；無有效價格／預算仍開外部路由會無閘 | [C6 L34–38；C14 L8–11；C2 L92–103] | paid route 啟動／呼叫前 fail closed；fake、地端免費路徑可保留 null |
| R02 P0 | 單次超支：L=1.0，已用 0.6；下一次 0.6 仍允許，總 1.2 | [C2 L94–115；T1 L148–162；T5 L251–265] | reserve 檢查 spent+reserved+max_cost <= limit；第二筆必被擋 |
| R03 P0 | TOCTOU：兩 Worker 同時讀 spent=0，各呼叫 0.6，寫回 1.2；單 Worker demo 風險較小但新版 cloud 並行必須處理 | [C2 L94–115；C8 L274–296；S2 §6] | 共享 PostgreSQL 原子保留，跨程序也成立 |
| R04 P0 | 只計成功；DomainError、429、401、未知錯誤沒有通用紀錄，timeout 可能已被供應商計費；目前 local 失敗記零 | [C2 L94–115；C4 L50–68,90–95] | 每個實際 provider attempt 留紀錄，不確定成本不能當零；有 usage 的失敗也結算 |
| R05 P0 | Provider 回了結果後、資料庫 INSERT 或節點寫入前崩潰；恢復後可能再次計費，唯一 call_id 不能防止不同 ID 的重複呼叫 | [C2 L90–115；C12 L55–67,77–102；C10 L69–79] | durable reservation、logical call key、結果 checkpoint、未知狀態核對，無法保證 exactly-once 時寧停不盲重試 |
| R06 P0 | 重複人工 retry：永遠失敗的任務每次 ERROR 都能再入隊；沒有 retry_count／錯誤類型限制。但本次沒有發現現行 RunService 自動無限重試迴圈 | [C1 L139–169；C3 L40–56；C7 L125–133] | 持久化計數、retryable 錯誤分類及 CAS；按鈕重送同一請求不增加次數 |
| R07 P0 | SDK 呼叫未明設 retries、max_tokens；timeout 有 120 秒但不限制整段工作流/呼叫迴圈；LiteLLM 版本範圍寬，實際內部重試行為未驗 | [C4 L23–35,70–88；C15 L19–21] | 明確一層重試所有者，檢查 SDK 版本與參數；provider mock 計數實際送出次數 |
| R08 P0 | 併發 fallback/resume：讀 ERROR/RUNNING 後 save_run 只按 run_id UPDATE，兩個使用者可能各入隊；jobs 可有相同 run_id，不是同一 job row | [C1 L147–159,185–205,226–235；C8 L178–183；C9 L17–35；C10 L91–96] | 原子狀態變更、唯一 outbox job key、run attempt lease/fencing |
| R09 P0 | 舊 worker 啟動掃描只判 updated_at 與 pending，若長任務仍活著但 job 已被另一 Worker 取走，可能被重排；重啟數也沒有上限 | [C1 L208–235；C5 L33–50；C6 L57–59] | CORE-7 心跳＋lease；只由 reaper 原子更新，有限重排；不與舊 recover 同時運作 |
| R10 P1 | ModelCallRecord 只有總 token/float cost、無 provider/model、input/output、request ID 等；成本未知換成 0；費用估算與供應商對帳不夠 | [C3 L76–96；C11 L22–39；C4 L63–68,90–95] | 分類 usage、currency、price_version、model、attempt_id、provider_request_id、consistency status |
| R11 P1 | Budget 依案 total 且每次讀全清單；未區分日／小組 Key 總額；不同案同 Key 的總用量可能過高 | [C2 L92–103；C8 L283–296] | 專案＋全域額度交易式更新；報表帳本；期間政策需核准 |
| R12 P1 | 未完成結果卻回 PartialResult([], reasons)；Run validator 拒絕，但 transition 位於 try 的 else，可能使 Worker execute_next 拋出例外 | [C1 L244–294；C3 L58–68；C5 L45–50] | 建立安全的結果驗證／失敗狀態；worker 捕捉單 job 錯誤、不得假 DONE |
| R13 P1 | 只憑呼叫端 sensitivity 路由；新模組若把機敏來源誤標 exportable 有外送風險（本 commit 真外部未啟用） | [C2 L75–89；C12 L61–66；S1 FR-CORE-11] | Gateway 由已驗授權 input refs 及組好 prompt 的來源決定最嚴分級；敏感／未知保守地端 |
| R14 P1 | 達上限會一律擋，包括零付費 local；未設定 DATABASE_URL 時記憶體用量重啟歸零 | [C2 L92–103；C13 L58–78] | 成本金額與地端資源配額分開，真人操作不被擋；paid gateway 強制持久 DB |

## 4. 實作方案（提案，不是目前 main 的程式）

### 4.1 職責邊界與流程

```mermaid
flowchart TD
  A[Agent #0 / CORE-6 節點] --> B[ModelGateway.complete]
  B --> C[授權、資料分級及固定路由]
  C --> D[計價預估、呼叫次數與 token 上限]
  D --> E[PostgreSQL 原子 reserve]
  E -->|額度不足| F[BLOCKED_BUDGET / 通知]
  E -->|允許| G[ModelClient 單次實際嘗試]
  G -->|成功且 usage 已知| H[settle 實際成本]
  G -->|失敗或結果未知| I[settle 已知成本或保留待對帳]
  H --> J[節點結果 checkpoint]
  I --> K[ERROR / 依規格由人選擇]
  K -->|授權且可重試| B
```

- CORE-3：預算規則、用量記錄、錯誤分類、fallback、PARTIAL、失敗通知與 retry-onprem；ModelGateway 是唯一模型出口。
- CORE-6：LangGraph checkpoint、interrupt、resume、節點 ID、保存結果。Agent #0 不持有另一套模型預算帳本，向 Gateway 帶入 project/run/node/輪次與可追溯的 logical_call_key。
- CORE-7：Celery/Redis、佇列隔離、心跳、lease、重排次數；不直接調用模型、不重置成本。
- platform/db：實作 port 的 PostgreSQL 交易；memory：以單一 RLock 覆蓋完整 reserve/settle；僅供 fake 測試、不得作付費多程序帳本。
- platform/llm：單次 Provider adapter，負責 usage／錯誤映射、價格表佐證。core 不 import litellm 或 psycopg，遵守 [C15]。沿用 API 路徑、狀態列舉、四層冪等，不另開平行後端。

### 4.2 資料契約與 migration

以下欄位為建議，需先對 ADR-004 策略與現有 JSONB migration 審查。

| 新增／變更 | 最小欄位及約束 |
|---|---|
| budget_accounts（新增） | scope_kind=project/shared、scope_id、period_key（若週期政策核准）、currency、limit、settled、reserved；複合 PK，非負 CHECK，固定精度 NUMERIC 或微貨幣整數 |
| model_call_attempts（新增） | attempt_id PK、logical_call_key、provider_attempt_no、project_id、run_id、node_id、route、provider/model、price_version、max_cost、actual_cost（可 null）、status（reserved/sent/settled/unknown/void）、provider_request_id、時間與 error_code；UNIQUE(logical_call_key, provider_attempt_no) |
| model_calls（保留相容帳本） | 擴充 ModelCallRecord，記 input/output/cached/reasoning token（以供應商計價結構為準，避免重算）、currency、usage_known、attempt_id、outcome；禁止 prompt、回應、API Key |
| runs（依 ADR） | attempt、retry_count、error_code、created_by、retry_of、route_override、resumed_from、queue、started_at、last_heartbeat_at、progress_at、state_version/fencing，必要時獨立租約表 |
| notifications（新增） | notification_id、project_id、recipient_id、run_id、kind/error_code、attempt/event_version、created_at、read_at；每位收件人同事件唯一 |
| dispatch outbox（建議） | event_id、run_id、execution_epoch、queue、dispatch_state，unique(run_id, execution_epoch)；與狀態更新同交易，relay 重送安全 |

保留現有 model_calls 與索引，不直接編輯已執行的 0001–0003 migration；先用 `alembic heads` 確認再產生新 revision。舊帳本的成功成本可回填，無法證明失敗為零的舊紀錄標為 legacy_unknown；無法核帳的付費範圍暫停，不把歷史資料靜默歸零。Run Pydantic extra=forbid，新增欄位需有相容預設、JSONB/外層 status 同步、舊資料讀取測試；rollback 不應刪除已產生的計費與稽核證據。

### 4.3 原子預留與成本核帳

1. 先確定請求路由和模型、計價版本、context token 上限與可控 max_output_tokens；由伺服器組 prompt 並按供應商 token 計法估計上界，含 system/schema/工具內容、推理 token、影音等額外計費項。若不能可靠建立保守上界，付費呼叫 fail closed。
2. 同一短 PostgreSQL transaction 按固定順序鎖 shared→project 的帳戶列（先 INSERT ... ON CONFLICT 建立預算列）；同時檢查已結算、未決保留、呼叫上限與同 logical key 狀態。
3. 每個適用 scope 皆須滿足 `settled + reserved + max_possible_cost <= limit`；只要有一個不滿足就整筆拒絕、回滾全部預留、留下零實際成本 blocked 紀錄。不能僅鎖單一 Python process。
4. 成功時持久化 reservation 與 attempt，再 commit；**不可持資料庫鎖等待 LLM 網路 I/O**。透過 CAS 將 reserved→sent，只有勝出的執行者可發送。
5. Adapter 回實際 usage 後，在新短交易做冪等 settle：釋放 max reserve、增加真實 cost、寫 ModelCallRecord；有部分計費的錯誤照實結算。明確證明未送出或不計費才 void。
6. 逾時、provider 已收到但回覆未知、settle DB 失敗：維持 unknown 與 conservative reserve，需以 provider request ID／帳單對帳。**不能因 TTL 過期就釋放已送出的預留**。供應商不提供 idempotency 時無法保證端到端 exactly-once；不得自動重打結果未知的請求。對已 valid 且已存的節點結果重用其 checkpoint；若回覆已知但未能持久化，明確標為待處理而非假 DONE。
7. 若實際金額仍超過保守估計（價格變更／provider 不遵守限制等），完整記入費用、停止後續付費呼叫、告警、更新價格策略並請人核對。應用層硬限是「在設定可靠成本上界範圍內」的保證，不等同供應商帳戶絕對不超支。供應商側若有可驗證的限制亦應啟用；其他 Key 使用路徑不受本帳本保護。

介面草案（名稱可調，非現成程式）：

```python
# core/ports.py：與實際 Repository 解耦
reserve(request: BudgetRequest) -> Reservation
mark_sent(attempt_id: str, execution_epoch: int) -> bool
settle(attempt_id: str, usage: Usage, outcome: str) -> None
mark_unknown(attempt_id: str, code: str) -> None
void_if_unsent(attempt_id: str) -> None
```

金額示例：測試上限 1.00，第一筆預留/實付 0.60，剩 0.40。第二筆預估上界 0.60 → 不送 Provider，run BLOCKED_BUDGET，manual 可用；若另一筆上界 0.40 則剛好允許。並行兩筆 0.60 同時檢查，必只一筆成功。正式貨幣單位與政策由 Q-005 決定；數字僅為測試資料。

### 4.4 重試、心跳、狀態與通知

- 目前文件語意：節點錯誤由人發起 retry；系統只在 Worker 卡住時有限自動重排。不要擅自讓所有 429/5xx 自動重試。若 PM 批准 adapter 層短暫重試，僅在確知可安全重試（已核帳或未送出）的類型做 bounded backoff + jitter，遵守 Retry-After 且受 deadline/預算限制。401/403、請求不合法、預算不足不自動重試；timeout 結果未知先對帳。
- 建議測試用 manual_retry_limit=2、provider_attempt_limit=3、run_call_limit=5，**僅測試值**；真實值待核准。系統重排暫按 SRS 3 次；不同計數互不混淆，但總 provider 次數上限跨重試與重排生效（logical run lineage）。每次付費重試必重新取得有效 reservation。
- 以狀態＋version CAS 決定誰能 retry/resume；一個 outbox event 只能有一個 active execution lease，fencing token 防舊 Worker 寫回；在途請求仍須以 attempt ledger 管控，不因 lease 過期自動重送。
- 保留 public RunStatus；BudgetExhausted→BLOCKED_BUDGET，ERROR 帶 sanitised code/reason，manual 終局，不假成功；僅 DONE 放行既有 require_done。PARTIAL 保留已完成 refs 與未達原因；無 refs 時回 ERROR（依現契約）。
- retry-onprem：只有 exportable/cloud 且 cloud_model_unavailable、非 manual 的 ERROR；由人按端點建立新 run，含 route_override=onprem、retry_of、created_by，同一原 run 的重送回同一新 run（[S2] §4）；不能因此自動切換、不能把機敏送外部。保留核准版本與 lineage 預算。該功能依賴真正 cloud adapter 和 CORE-6／7，先 fake 驗證。
- 通知：狀態轉 ERROR／BLOCKED_BUDGET／PARTIAL，同交易或可靠 outbox 對當時專案全部成員各寫一筆；以 run_id+事件種類+事件版本/attempt+recipient 去重，注意人工重試的新失敗也需新事件（不能只靠自動 attempt）。只存代碼、ID、時間，前端鈴鐺／未讀與 run 連結；他案不可查或標讀。

## 5. 實作順序與交付物

採最小改動；P0 成本閘可先在既有 Gateway/Repository 下落地，不等待全組換軌；最終 CORE-3 驗收仍須 CORE-6／7。

| 順序 | 工作 | 限定路徑（相對 repo） | 交付條件 |
|---|---|---|---|
| 0 | PM/架構師確認 Q-005、硬閘與錯誤/重試語意；專案先維持 fake/onprem | docs/18_srs/00-CORE…、docs/06_api/CORE-interface-draft.md、CORE-3-orchestration-api-draft.md | 決策紀錄，真付費預設關閉；PARTIAL 與預算受理差異已決議或列阻擋 |
| 1 | 先新增紅燈測試、契約、計價/設定驗證 | backend/src/insightdock/core/contracts/ops.py、core/ports.py、settings.py、configs/model-routing.yaml；tests/unit | 能穩定重現舊 1.2 超支；負值/NaN/未知價格不可啟用外部 |
| 2 | migration、兩種 Repository 的 reserve/settle、唯一鍵及帳本 | backend/migrations/versions/新 migration、platform/db/repository.py、platform/memory/repository.py、tests/contract | 真 PG 多連線同步碰撞測試；可重啟／rollback／冪等結算，舊資料相容 |
| 3 | Gateway 接入、adapter usage／錯誤／呼叫限制 | core/model_gateway.py、platform/llm/litellm_client.py、platform/memory/model.py、core/container.py、main.py | 不改既有 complete 消費者的基本參數語意；注入上下文 adapter；mock 實際呼叫數正確，零付費 |
| 4 | Run 與 API：CAS、manual/ retry 限制、健全結果轉移、通知 | core/runs.py、core/api.py、core/contracts/ops.py、core/ports.py、對應 DB／通知模組、tests/unit、tests/contract | 重複提交與 crash 不會盲目重新計費；錯誤可追查、manual 正常；通知去重 |
| 5 | 與 CORE-6/7 同框架接續、替換舊恢復、人工改地端 | CORE-6 Orchestrator/checkpoint adapter、CORE-7 worker/queue adapter；worker.py、core/runs.py、core/api.py、PREC jobs | 3 節點中斷續跑、完成節點不重呼叫；持久化心跳／重排；新 run 只由人工觸發且冪等 |
| 6 | 全部回歸與文件驗收，再評估雲端啟用 | backend/tests、evals/checks/CORE-check_model_calls.py、NFR、BDD 需求對照與部署設定 | P0/P1 的正式驗收案例無 FAIL、PG 測試無 SKIP；舊 CORE-1/2/4 契約不退化；供應商實測須另外核准 |

路徑縮寫：表內 core/、platform/、modules/ 均以 backend/src/insightdock/ 為根；tests/ 為 backend/tests/。新檔案與名稱是提案，不是宣稱已存在。既有 Alpha 可重用 interrupt/resume 概念，但不直接移植另一套 Repository、gateway 或直接呼叫模型的路徑。

## 6. pytest 驗收矩陣（紅燈先行）

現有測試：
- [T1] test_core3.py L57–132：人工重試、manual、地端不可用；L148–185：舊預算閘及 null 無上限；L188–215：PARTIAL；L234–308：注入外部路由與反向檢查。
- [T2] test_recover_stalled.py L57–66：先完成再重送，只有一次模型呼叫；未覆蓋「provider 送出後未完成節點」之 crash window。
- [T3] test_litellm_client.py：response 映射、local failure、外部拒絕、schema；real local test 需額外開啟，不用於本輪。
- [T4] test_repository_contract.py L175–213、305–339：建立冪等、紀錄順序／隔離與不同 job 的 dequeue 併發；不是並行 budget reserve 或同 run 執行權測試。
- [T5] test_nfr_measurements.py L251–265：同樣預期 DONE,DONE,BLOCKED_BUDGET。歷史 NFR [S5] 為舊 gate 的 PASS，強化後必同步更新。
- [T6] conftest.py L35–46 使用 FakeModelClient；L69–114 PostgreSQL fixture，無 TEST_DATABASE_URL 或連線失敗會 skip；最終成本競態驗收不能以 skip 充當 PASS。

所有下列名稱是**擬新增或修訂**的 pytest case；測試一律注入 fake completion/cost/clock、使用專用 DB，嚴禁真付費。建議 `tests/unit/test_core3_budget.py`（U）、`tests/contract/test_budget_repository.py`（C，memory & postgres）、`tests/integration/test_core3_runtime.py`（I，實際 DB+worker 模擬）、既有 T1/T5 回歸；測試路徑需與小組現行慣例確認。

| ID / 層級 | pytest 測試名稱（提案） | PASS 條件 |
|---|---|---|
| B01 U | test_budget_rejects_next_call_before_overspend | L=1.00、兩筆 estimate=0.60：僅第一筆打 provider；第二筆 BLOCKED_BUDGET，spent=0.60；同步修 T1 L148–185、T5 L251–265 舊期待 |
| B02 U | test_exact_budget_boundary | 0.60+0.40 可用；任何正成本再呼叫 0 次；阻擋紀錄 cost=0 |
| B03 U | test_paid_route_requires_valid_budget_and_pricing | null、負值、NaN、無價格、超限 token：provider 呼叫 0 次；fake/local 不誤擋 |
| B04 C | test_concurrent_reservations_across_connections | 8 個 worker thread 用 barrier 同時搶同一案，各 0.60、L=1.00；各自 DB 連線／不同服務，恰一筆成功，其餘均無 provider 呼叫，settled+reserved≤1 |
| B05 C | test_shared_quota_atomic_across_projects | 兩案各有餘額，共用費額只夠一筆；恰一成功；案／shared ledger 同步；拒絕的案不得留下幽靈預留 |
| B06 C | test_settle_is_idempotent_and_releases_unused_reserve | reserve 0.60、actual 0.20，重複 settle 兩次僅計 0.20；reserved=0 |
| B07 C/I | test_unknown_timeout_keeps_reserved_after_restart | 模擬 provider 收到請求、timeout、重建服務/關閉連線池；仍保留 0.60，不能自動再打相同請求，人工核帳才結算 |
| B08 U | test_billable_error_is_recorded | 模擬錯誤但實際 usage 0.10；扣 0.10，所有 attempt 有 outcome；不把未知成本當 0 |
| B09 C | test_failed_reserve_transaction_makes_no_provider_call | 注入 transaction/DB 故障，provider 次數 0，兩層額度無部分寫入 |
| B10 I | test_crash_after_provider_before_settle_no_blind_retry | 模擬送出後 worker kill 或 settle DB 錯誤；新 Worker 看到 unknown，不再呼叫；已寫 checkpoint 者可重用 |
| B11 U | test_actual_over_estimate_records_and_freezes | mock actual>reserve；照實入帳、觸發異常停止／通知，不讓 ledger 撒謊 |
| B12 U | test_free_local_and_manual_continue_at_paid_cap | 雲端用盡仍可真人操作；零費用地端允許，另受資源/次數限制 |
| R01 U | test_retry_classification_and_attempt_limit | 401/403/invalid_request 不自動 retry；429/5xx 在批准策略下有限次；timeout 未知不重送；以 provider spy 計數 |
| R02 C/I | test_concurrent_manual_retry_uses_single_execution_epoch | 同一 ERROR 同時點 retry 10 次，相同命令 key 只一個 state/dispatch transition、同一 epoch 一次模型 attempt |
| R03 U/I | test_run_call_limit_survives_manual_retry_and_requeue | handler 模擬不停調模型，測試 cap=5；第六次不送 client，重啟／重排也不能歸零；不 crash |
| R04 I | test_expired_lease_fences_old_worker | 舊 Worker 恢復執行時不得覆寫新 epoch 結果；未決 provider request 不重發 |
| R05 I | test_heartbeat_requeue_bounded_and_long_running_safe | 可控 clock 15s/45s；有心跳長任務不被誤重排；無心跳重排最多 3 次，耗盡 ERROR(stalled) |
| R06 I | test_resume_from_checkpoint_preserves_completed_node_and_refs | 3 節點在第 2 節點中斷；節點 1 執行/模型呼叫數仍 1、原 input_refs 固定、結果唯一；未知在途呼叫走 B10 |
| R07 U/I | test_partial_without_refs_becomes_error_worker_survives | 無 refs 的 PartialResult 不令 Worker crash；run ERROR；下一個正常任務仍 DONE |
| F01 U/I | test_failure_actions_and_manual_terminal | ERROR/預算狀態可用操作符合規格；manual 不可 retry、require_done 不放失敗／PARTIAL |
| F02 I | test_retry_onprem_new_run_is_human_triggered_and_idempotent | 雲端 mock ERROR，未按無本地 fallback；兩次按下同一原 run 僅一個新 run、原 ERROR 不變、新 route onprem、created_by 正確 |
| F03 U/I | test_block_at_acceptance_and_recheck_queued_call | 已達預算則不排新增計費 job（依 PM 確認契約）；排隊期間被用完則 gateway 擋；不打 provider |
| N01 I | test_notification_once_per_member_per_failure_event | ERROR/BLOCKED_BUDGET/PARTIAL 每事件每成員一筆；重投不重複；下一次人工 retry 的新失敗另記；離線重登入仍在 |
| N02 I | test_notification_access_and_privacy | 他案 404、他人通知不可被標讀；無 prompt、回應與受限制字串 |
| P01 U/I | test_sensitive_or_unknown_never_external_even_on_error | 真正注入可用 fake external 對照組；機敏／未知呼叫 0 次外送；混合來源取最嚴 |
| P02 U | test_provider_client_explicit_limits_and_no_hidden_retry | 注入 SDK transport/spy，確認 request 上限、timeout、重試設定；每次網路送出皆計 attempt；不可只看 Gateway 次數 |
| G01 C/I | test_budget_and_run_records_survive_restart | PG 關 pool、重開 service：成本/預留、retry_count、attempt、通知、checkpoint 仍一致 |
| G02 C/I | test_migration_upgrade_preserves_legacy_records | 舊 0003 資料升級，既有 Run/ModelCallRecord 可讀；未知舊帳單不靜默歸零 |
| G03 I | test_queue_isolation_and_contract_regression | CORE-7 local_gpu 滿載 cloud 不受影響；CORE-1/2/4 契約、舊核可及專案隔離全部回歸 |
| G04 U/I | test_orchestrator_all_model_calls_via_gateway | import-linter、注入 provider spy；所有 #0 與消費者呼叫 gateway，直接 SDK 使用路徑不得存在 |

### 6.1 執行指令（小組本機操作；本次未執行）

從 repository 的 backend/ 開始，使用 Python ≥3.12、隔離 venv（依 [C15]）。延用現況，不重裝個人 GPU 環境。以下 POSIX 範例（PowerShell 環境變數用 `$env:NAME = 'value'`）。

```bash
cd backend
python -m pip install -e '.[dev]'
# 舊規格基準（強化後更新相應舊斷言）
python -m pytest tests/unit/test_core3.py tests/unit/test_recover_stalled.py tests/unit/test_litellm_client.py -m 'not local_model' -q
# 新增案例後才執行：
python -m pytest tests/unit/test_core3_budget.py -q
# TEST_DATABASE_URL 指向獨立測試 PostgreSQL，不可指向正式 DB。
# fixture 會 DROP/CREATE insightdock_test；請另開測試容器。
export TEST_DATABASE_URL='postgresql://<test_user>:<test_password>@localhost:5432/insightdock_test'
python -m pytest tests/contract/test_repository_contract.py tests/contract/test_budget_repository.py -q -rs
python -m pytest tests/integration/test_core3_runtime.py tests/nfr -m 'not local_model' -q -rs
python -m pytest -m 'not local_model' -q -rs
lint-imports
```

測試架構：conftest 通常清除 DATABASE_URL；PG 另取 TEST_DATABASE_URL。使用真正 PostgreSQL 的交易測試，不以 SQLite 或只跑 memory 取代；併發使用 barrier 與獨立 pool/connection，race 不靠 sleep；測試 worker crash 使用 fake provider、持久資料庫、明確 fault injection。測試全程不載入付費 Key、將外部網路 mock 或阻斷；驗證報表不得輸出秘密。pytest exit 0 且所要求 PG case 沒有 SKIP 才可簽核。

### 6.2 驗收閘門（Royee QA）

- **立即 FAIL／退回修正**：可估計成本下超支、未預留就送付費模型、並發重複預留、未知用量被當 0、同一 attempt 重複計費、超過重試/呼叫上限、敏感外送、後端 crash、人工流程被金額閘封鎖、PG 驗收被 skip。
- **暫不放行正式付費**：Q-005 未定、雲端 pricing/usage 無法核對、CORE-6/7 換軌契約未通過、供應商帳戶層限制及共用 Key 其他消耗來源未確認。
- **PASS 證據**：固定 commit、測試指令與環境、案例結果、mock provider 真正呼叫次數、settled/reserved 數字、持久化重啟結果、通知事件數、隔離/隱私檢查；不只看狀態或 HTTP 200。
- 目前所有新驗收案例均 **NOT RUN / Planned**，不得先蓋 PASS 章。

## 7. 程式碼證據索引（固定 commit）

以下連結均指向審查快照；本文件中的行號為該版本的行號。文件較舊的註解（例如 gateway 檔頭「預算閘尚未做」）不視為實際狀態，以函式本體及測試為準。

| 證據 | 快照連結 | 要點 |
|---|---|---|
| S1 | [docs/18_srs/00-CORE-core-shared-capabilities.md](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/18_srs/00-CORE-core-shared-capabilities.md#L80-L90) | SRS 切片、FR-CORE-10～22（L220–232） |
| S2 | [docs/06_api/CORE-3-orchestration-api-draft.md](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/06_api/CORE-3-orchestration-api-draft.md#L32-L94) | 新版重試/續跑/地端 API；L99–152 心跳/通知 |
| S3 | [docs/06_api/CORE-interface-draft.md](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/06_api/CORE-interface-draft.md#L223-L245) | 舊 fallback、預算閘語意；L121 受理 |
| S4 | [docs/integration/component-coverage.md](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/integration/component-coverage.md) | 舊實作覆蓋與驗收狀態 |
| S5 | [docs/06_api/CORE-nfr-measurements.md](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/docs/06_api/CORE-nfr-measurements.md#L19-L34) | 舊量測及限制 |
| C1 | [backend/src/insightdock/core/runs.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/runs.py#L139-L294) | 狀態、重試、復原、執行 |
| C2 | [backend/src/insightdock/core/model_gateway.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/model_gateway.py#L39-L117) | BudgetPolicy / complete |
| C3 | [backend/src/insightdock/core/contracts/ops.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/contracts/ops.py#L18-L96) | Run / ModelCallRecord |
| C4 | [backend/src/insightdock/platform/llm/litellm_client.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/platform/llm/litellm_client.py#L22-L95) | LiteLLM request/usage/error |
| C5 | [backend/src/insightdock/worker.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/worker.py#L26-L51) | 處理器、啟動恢復、輪詢 |
| C6 | [backend/src/insightdock/settings.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/settings.py#L22-L64) | 設定與 DB |
| C7 | [backend/src/insightdock/core/api.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/api.py#L125-L139) | available_actions；L414–427 fallback/resume |
| C8 | [backend/src/insightdock/platform/db/repository.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/platform/db/repository.py#L154-L201) | Run CAS 缺口、L274–296 model_calls |
| C9 | [backend/src/insightdock/platform/db/jobs.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/platform/db/jobs.py#L13-L35) | job enqueue/dequeue |
| C10 | [backend/migrations/versions/0001_initial.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/migrations/versions/0001_initial.py#L55-L96) | runs、model_calls、jobs；另查 0002/0003 |
| C11 | [backend/src/insightdock/core/ports.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/core/ports.py#L22-L39) | ModelClient/Response；L83–124 Repository |
| C12 | [backend/src/insightdock/modules/prec/jobs.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/modules/prec/jobs.py#L51-L102) | 實際消費者 node_result、complete、結果寫入 |
| C13 | [backend/src/insightdock/main.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/main.py#L44-L78) | client 與 repository 組裝 |
| C14 | [configs/model-routing.yaml](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/configs/model-routing.yaml#L3-L23) | 路由、null、fake、timeout |
| C15 | [backend/pyproject.toml](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/pyproject.toml#L5-L33) | 依賴/測試；L44–116 import-linter |
| C16 | [backend/src/insightdock/platform/memory/repository.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/platform/memory/repository.py#L182-L196) | memory model_calls |
| C17 | [backend/src/insightdock/platform/memory/model.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/src/insightdock/platform/memory/model.py) | FakeModelClient |
| C18 | [backend/migrations/versions/0002_retractions.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/migrations/versions/0002_retractions.py) | migration 0002 |
| C19 | [backend/migrations/versions/0003_audit_log.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/migrations/versions/0003_audit_log.py) | migration 0003 |
| T1 | [backend/tests/unit/test_core3.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/unit/test_core3.py#L148-L185) | 舊預算測試 |
| T2 | [backend/tests/unit/test_recover_stalled.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/unit/test_recover_stalled.py#L57-L75) | 舊恢復測試 |
| T3 | [backend/tests/unit/test_litellm_client.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/unit/test_litellm_client.py) | LLM adapter 測試 |
| T4 | [backend/tests/contract/test_repository_contract.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/contract/test_repository_contract.py#L305-L339) | 帳本/佇列契約 |
| T5 | [backend/tests/nfr/test_nfr_measurements.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/nfr/test_nfr_measurements.py#L251-L265) | 成本 NFR 舊測試 |
| T6 | [backend/tests/conftest.py](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/tests/conftest.py#L69-L114) | 隔離測試 DB fixture |
| T7 | [backend/README.md](https://github.com/Zenobia000/ai-product-design/blob/d9a9c564b0ceb60eb6cd5c0351ba811d8be8c5ab/backend/README.md) | pytest 與 PostgreSQL 啟動方式 |

---

**結論：先封付費出口，補原子預算保留與嘗試帳本，再整合續跑；成本閘必須以實際 provider 呼叫數及真 PostgreSQL 競態驗收，而不是只驗 DONE 或 BLOCKED_BUDGET。**
