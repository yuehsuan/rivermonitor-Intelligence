# A1 MVP 規格

## 1. Problem statement

目前河川監測原系統已具備部分感測器查詢 API 與監測能力，但資料語意、查詢意圖、QC 規則與對外回覆格式尚未整理成可直接支援 A1 LINE 查詢 MVP 的一致規格。

A1 MVP 需要先把資料來源、查詢能力與 QC 邏輯整理成可落地的最小範圍，讓使用者可以透過 LINE 或其他查詢介面，查詢感測器原始數值、QC 狀態與簡單摘要結果，且後續能整合回既有河川監測系統，而不是發展成長期平行系統。

## 2. Scope summary

A1 第一版聚焦在三個核心模組：

1. `Ingest & Normalize`
2. `QC Engine`
3. `Query Interface`

### `Ingest & Normalize`

- 讀取來源系統 `Sensors`、`SensorData`、`SensorTypes`、`Areas`、`Stations`
- 將 raw data 轉成 A 系統 normalized schema
- 補齊 `station_id`、`station_name`、`area_id`、`sensor_type`、`unit`、`longitude`、`latitude` 等查詢必要欄位

### `QC Engine`

- 以 rule-based 方式產生逐筆 `qc_flags`
- 產出每日或每感測器摘要
- 作為後續查詢與決策的可信基礎

### `Query Interface`

- 優先沿用原系統既有 API，必要時補一層查詢協調或 facade
- 串接 LINE Bot 查詢
- 支援最新值、指定時間值、區間峰值、異常狀態查詢

第一版優先支援下列查詢情境：

- 查某感測器目前或最新的值
- 查某感測器某個時間點的值
- 查最近幾天的峰值
- 查最近 N 小時或 N 天是否有異常

支援的查詢意圖如下：

| intent | 說明 |
| --- | --- |
| `query_latest_value` | 查詢最新值 |
| `query_value_at_time` | 查詢指定時間點數值 |
| `query_peak` | 查詢區間峰值或谷值 |
| `query_anomaly_status` | 查詢最近異常狀態 |

## 3. Expected deliverable

A1 第一版預期交付如下：

- normalized data schema
- `station_metadata`、`sensor_metadata` 與 `normalized_readings` mapping
- rule-based QC 規則
- QC 單筆輸出與摘要輸出
- LINE 查詢系統的標準意圖格式、現有 API 對應矩陣與缺口說明
- 可供 LINE 或其他查詢入口使用的查詢協調層設計

## 4. User stories

- 作為防災或維運人員，我希望能快速查到某支感測器最新數值與狀態，判斷現況是否正常。
- 作為防災或維運人員，我希望能查某個指定時間點的量測值，方便比對事件發生前後狀況。
- 作為防災或維運人員，我希望能查某段時間內的峰值或谷值，快速掌握異常波動。
- 作為防災或維運人員，我希望能查最近 N 小時或 N 天是否有異常，作為巡檢與應變依據。
- 作為系統整合人員，我希望 A1 的資料模型與查詢設計能接回原系統，降低後續整併成本。

## 5. Acceptance criteria

- 系統可讀取 `Sensors`、`SensorData`、`SensorTypes`、`Areas`、`Stations` 並完成最小必要欄位整合。
- 系統可產出標準化資料，至少包含 `sensor_id`、`station_id`、`station_name`、`sensor_type`、`observed_at`、`value`、`unit`。
- 系統可對逐筆資料套用 A1 第一版 QC 規則，並輸出 `qc_flags`、`qc_reason`、`is_anomalous`。
- 系統可支援 `query_latest_value`、`query_value_at_time`、`query_peak`、`query_anomaly_status` 四種查詢意圖。
- LINE 查詢規格需明確標示哪些需求直接沿用既有 API，哪些需求需透過 orchestrator 或 facade 補足。
- 文件需能清楚說明 A1 與原系統整合原則，避免實作方向偏成平行獨立系統。

## 6. Constraints

- 後續系統實作以 .NET 最新穩定版為原則。
- A1 第一版需優先貼合既有河川監測系統 API 與部署脈絡。
- 第一版以可落地、可解釋、可驗證為優先，不追求一次完成所有 AI 或進階分析能力。
- Query Orchestrator 不應讓 LLM 直接生成 SQL 或直接碰底層資料庫。
- 規格與資料模型需保留後續併回原系統的空間。

## 7. Out-of-scope

- 自由開放式問答
- 直接讓 LLM 自由生成 SQL
- 多感測器健康度評分模型
- 分布異常、change-point detection、multivariate anomaly detection
- 主動告警派送與複雜工作流
- 全面重寫原系統既有 API

## 8. Open questions / assumptions

- 假設 `Stations.X` / `Stations.Y` 可作為經緯度使用，但仍需後續確認座標系統與異常值處理方式。
- 假設原系統既有 API 可涵蓋部分 A1 查詢需求，但部分回傳格式仍需進一步核對實際 payload。
- `Value1` / `Value2` 在不同感測器類型下的正式業務語意仍待補齊。
- `AlarmLevel` 與 A1 `qc_flags` 的對應規則仍待確認。
- 是否最終採兩表或三表實作，會影響資料落地方式，但不影響目前 A1 語意規格先行定義。

## 輸出結果

### 單筆查詢結果

- `sensor_id`
- `station_id`
- `station_name`
- `sensor_type`
- `observed_at`
- `value`
- `unit`
- `qc_flags`
- `qc_reason`

### 摘要查詢結果

- 區間峰值與發生時間
- 各感測器異常筆數
- 各測站異常筆數
- 每日資料完整度
- 可疑感測器排行

## 文件分工

- `docs/specs/a1-mvp.md`：A1 的產品/範圍規格
- `docs/specs/a-system-schema.md`：raw-to-normalized 的語意標準與欄位對映
- `docs/specs/a1-qc-rules.md`：QC 規則規格
- `docs/specs/a1-line-query.md`：LINE 查詢系統架構與介面規格

## 建議實作順序

1. 確認 `SensorTypes`、`Areas`、`Stations`、`Sensors`、`SensorData` 的欄位與關聯
2. 實作 raw-to-normalized mapping 與 metadata 主檔
3. 實作 rule-based QC
4. 盤點既有原系統 API 與 A1 查詢意圖的對應關係
5. 補足缺口端點或 facade
6. 串接 LINE Bot
