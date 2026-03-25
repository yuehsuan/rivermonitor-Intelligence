# A1 Constraint Spec

## 1. Problem framing

`A1` 這一版要解的問題，是將河川監測資料查詢能力收斂成一個可查詢、可追溯、可整合回既有系統的最小可行版本。

此版本的核心目標不是打造通用聊天助理，也不是一次完成完整 AI 決策系統，而是先把下列能力定義清楚：

- 哪些資料必須進入 A1 的最小必要範圍
- 哪些 QC 規則是第一版必做
- 哪些 LINE 查詢任務第一版必須穩定支援
- 哪些複雜度本版不得引入
- 交付時如何判斷這版已達到可進入 design / build 的標準

## 2. Scope summary

`A1` 第一版只收斂以下三個模組：

1. `Ingest & Normalize`
2. `QC Engine`
3. `Query Interface`

### 2.1 Ingest & Normalize

本版範圍包含：

- 讀取 `Sensors`、`SensorData`、`SensorTypes`、`Areas`、`Stations`
- 將來源欄位映射為 A1 normalized schema
- 補齊查詢必要欄位，如 `station_id`、`station_name`、`sensor_type`、`unit`

### 2.2 QC Engine

本版範圍包含：

- 對逐筆資料套用第一版 rule-based QC
- 產出逐筆 `qc_flags`、`qc_reason`、`is_anomalous`
- 支援後續查詢需要的 QC 狀態與簡單摘要基礎

### 2.3 Query Interface

本版範圍包含：

- 以 `LINE` 作為第一版主要互動入口
- 以自然語言解析為標準 intent
- 優先沿用既有原系統 API
- 必要時由 orchestrator 或 facade 補齊查詢缺口

第一版只支援以下四種 intent：

- `query_latest_value`
- `query_value_at_time`
- `query_peak`
- `query_anomaly_status`

## 3. Requirements

下列內容屬於目前規格與 UX 已明確要求的事項：

- 第一版主要互動介面為 `LINE`
- 回覆需讓非技術人員可快速理解結果
- 查詢結果需包含時間、數值、單位與 QC 狀態
- 系統查詢層需優先貼合既有河川監測系統 API 與部署脈絡
- Query Orchestrator 不可讓 LLM 直接生成 SQL 或直接碰底層資料庫
- A1 第一版應以可整合回原系統為原則，避免形成長期平行系統
- 後續正式實作以 .NET 最新穩定版為原則

## 4. Constraints

下列內容是本版為了收斂設計空間而採取的正式限制：

- 第一版只做 A1，不延伸處理 A2、A3、B、C 模組能力
- 第一版只支援四種查詢 intent，不擴大成自由問答
- 第一版的異常定義以 A1 QC 規則為主，不可包裝成最終業務風險判斷
- 第一版應優先以既有 API + orchestrator 完成能力，不預設全面新建查詢 API
- `query_value_at_time` 與 `query_peak` 可接受透過區間資料由 orchestrator 計算
- QC 參數第一版可先採靜態設定，不要求先建立 UI 或 config table
- 回覆格式第一版可先採穩定純文字或簡單模板，不要求複雜互動卡片

## 5. Non-goals

本版明確不處理以下事項：

- 自由開放式問答
- 多輪複雜對話推理
- 由 LLM 直接生成 SQL
- 直接查詢未經 normalize 的來源表作為正式對外行為
- 主動告警派送與複雜 workflow orchestration
- 多感測器健康度評分模型
- 分布異常、change-point detection、multivariate anomaly detection
- 全面重寫原系統既有 API
- 大範圍 schema redesign 或 unrelated refactor

## 6. Acceptance criteria

交付時至少需滿足以下條件，才算通過本版驗收：

- 系統可讀取 `Sensors`、`SensorData`、`SensorTypes`、`Areas`、`Stations` 並完成最小必要欄位整合
- 標準化資料至少可穩定提供 `sensor_id`、`station_id`、`station_name`、`sensor_type`、`observed_at`、`value`、`unit`
- QC 流程可對逐筆資料套用 `missing`、`out_of_range`、`stuck_value`、`spike`、`frequency_issue`
- QC 輸出至少包含 `qc_flags`、`qc_reason`、`is_anomalous`
- Query Interface 只支援 `query_latest_value`、`query_value_at_time`、`query_peak`、`query_anomaly_status`
- 每次回覆都需顯示實際採用的時間點或時間區間
- 每次回覆都需包含查詢對象、數值、單位與 QC 狀態
- 系統可區分 `查詢對象不存在`、`該時間無資料`、`系統暫時失敗`
- 若資料時間不是完全命中使用者指定時點，回覆中需明示實際回傳時間
- 文件需清楚標示哪些查詢沿用既有 API，哪些需求需由 orchestrator 或 facade 補足

## 7. Risk grading rules

本版風險分級採以下規則：

- `High`：若不先處理，會直接造成 design 失真、scope 失控或驗收失敗
- `Medium`：不會立刻阻塞，但會造成 UX、回覆格式或實作行為需要靠猜測補足
- `Low`：可接受的暫時債務，不影響第一版核心交付，但需列入 follow-up

## 8. Current risk assessment

### High

- `Value1` / `Value2` 在不同感測器類型下的正式業務語意尚未定義完整
- `query_anomaly_status` 最終應優先依據既有告警、A1 `qc_flags` 或混合策略，尚未定案
- 既有 API 的實際 payload 尚未核對完成，目前仍有文件與實際行為落差風險

### Medium

- 名稱別名策略尚未正式定義，可能影響查詢命中率與 UX 穩定性
- 時間語句解析策略尚未正式定義，會影響「剛剛」「昨天晚上」「最近」等查詢
- `AlarmLevel` 與 `qc_flags` 的對應關係尚未釐清，容易造成異常文案混淆

### Low

- `Stations.X` / `Y` 的座標系統與異常值處理尚待確認
- QC 參數未來如何維護仍未定，但第一版可先以靜態設定處理

## 9. Acceptable trade-offs

為了控制本版範圍，以下取捨可接受：

- 第一版可先以有限別名、感測器 ID、正式名稱支撐名稱解析，不追求完整語意理解
- 第一版可先以固定規則推定模糊時間，只要回覆中明示實際採用時間
- `query_peak` 可由區間查詢結果在 orchestrator 層計算，不強求專用端點
- 第一版回覆優先追求穩定、易讀、可追溯，而非高度互動或高度生成式體驗
- 若 `query_anomaly_status` 資料來源仍有限，可先清楚揭露限制，不假裝提供完整風險判定

## 10. Forbidden complexity

本版不得新增以下複雜度：

- 不新增新的 scheduler 類型或長鏈路批次編排
- 不新增新的自動修復或 repair orchestration
- 不新增為了 LINE 查詢而設計的大規模新 API 面
- 不新增新的資料表 redesign 或跨模組 schema 重構
- 不把 `QC 異常`、`設備異常`、`業務告警` 混成單一概念
- 不把模糊查詢處理交給不可驗證的自由生成式代理
- 不擴大到與 A1 MVP 無直接關聯的重構或架構翻修

## 11. Blocking gaps / open questions

以下事項若長期未補，會持續影響 design 與 build 的準確度：

1. `Value1` / `Value2` 在各 `sensor_type` 下的正式業務語意表
2. `query_anomaly_status` 的最終資料來源優先序
3. 既有 API 的真實 request / response payload
4. 名稱別名與唯一匹配策略
5. 模糊時間語句的解析規則與預設行為

## 12. Suggested follow-up

建議後續依下列順序補齊：

1. 先補 `Value1` / `Value2` 語意與 anomaly 資料來源策略
2. 核對原系統 API payload，確認 A1 可直接沿用的查詢能力
3. 補名稱解析與時間解析規則
4. 再進入回覆模板與完整 design

## 13. Final gate verdict

`Ready for design with constraints`

原因：A1 的問題定義、主要範圍與第一版能力已足夠收斂，但仍有幾個會影響查詢正確性與異常解釋的一級缺口，需要以正式 constraint 方式持續約束後續 design 與 build，不可留給實作者臨場判斷。
