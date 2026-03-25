# A 系統 README（A1 QC MVP）

## 目標

- A1 第一版以前端互動介面為 LINE 為主，支援使用者以自然語言發出查詢。
- LINE 查詢流程需串接 AI 模型，將自然語言解析為可執行的查詢意圖與參數。
- 建立即時/批次 ingestion 與語意標準，讓多來源感測資料可統一處理。
- 實作 rule-based QC 流程，輸出逐筆 flag 與摘要統計，提供後續維運、預測、決策模組使用。
- 透過 Query Interface 串接 LINE Bot，支援管理端查詢最新值、峰值與異常事件。
- A1 第一版以可整合回既有河川監測系統為原則，避免長期發展成平行獨立系統。
- 後續系統實作以 .NET 最新穩定版為原則。

## 介面互動

A1 第一版的主要互動介面為 LINE。使用者不需要理解資料表、API 或查詢語法，只需直接用自然語言提問，例如：

- 某支感測器現在的值是多少
- 某一天的峰值是多少
- 最近幾小時有沒有異常
- 某個時間點的量測值是多少

系統會先透過 AI 模型理解使用者的自然語言，解析出查詢意圖、感測器或測站對象、以及時間範圍，再交由後端查詢流程執行。最後回覆會以易讀的文字或模板訊息呈現，讓非技術人員也能快速取得需要的監測資訊。

## 三層技術流程

| 層級 | 說明 | 主要輸出 |
| --- | --- | --- |
| **1. Ingest & Normalize** | 批次/串流讀取 `Sensors`、`SensorData`、`SensorTypes`、`Areas`、`Stations`，依語意標準轉換成 A1 schema。處理任務包含：欄位映射、型別正規化、座標與測站資訊補齊。 | `station_metadata`、`sensor_metadata`、`normalized_readings` |
| **2. QC Engine** | 套用 `missing/out_of_range/stuck_value/spike/frequency_issue` 規則，產生逐筆 `qc_flags`、`qc_reason`，並彙整每日/每站摘要。| `qc_readings`（逐筆）、`qc_daily_summary`、`suspicious_sensors` |
| **3. Query Interface** | 優先沿用原系統既有 API，必要時補查詢協調或 facade，提供「最近 N 小時是否異常」、「某日期峰值」、「指定時間點的值與旗標」等查詢，並可串接 LINE Bot 或其他通報流程。 | Query Orchestrator、Webhook/LINE Bot 回覆 payload |

## 語意標準 v0.2（摘要）

| 欄位 | 說明 | 型別 | 備註 |
| --- | --- | --- | --- |
| `sensor_id` | 感測器唯一識別 | string | 優先對應來源 `SensorID` |
| `station_id` | 測站 ID | string | 對應來源 `StationId` / `StationID` |
| `station_name` | 測站名稱 | string | 由 `Stations.StationNameA` 補入 |
| `area_id` | 區域 ID | string | 對應 `AreaID` / `AreaId` |
| `sensor_type` | 量測類型（`water_level`、`crack`、`sink`、`slope`、`gate`...） | enum | 依 `SensorTypes` 正規化 |
| `observed_at` | 量測時間（UTC+8 ISO8601） | datetime | 需落在分鐘解析度或更細 |
| `value` | 原始數值（轉為標準單位後） | float | A1 預設對應 `Value1` |
| `unit` | 標準單位 | string | 優先對應 `DataUnit` |
| `longitude` | 測站經度 | float | 對應 `Stations.X` |
| `latitude` | 測站緯度 | float | 對應 `Stations.Y` |
| `alarm_level` | 原系統告警等級 | string | 對應 `AlarmLevel` |
| `ingested_at` | 進入系統時間 | datetime | for lineage |

完整欄位與 mapping 請參考 `docs/specs/a-system-schema.md`。

## 主檔與資料分層

A1 目前採三層資料觀念：

- `station_metadata`：測站主檔，存放測站名稱、區域、座標、位置描述
- `sensor_metadata`：感測器主檔，存放感測器類型、名稱、單位、上下界、所屬測站
- `normalized_readings`：逐筆觀測值

這樣分層的目的，是將低頻更新的主檔資訊與高頻更新的時序資料分開，並保留後續整合回原系統的彈性。

## QC 規則與參數

| 規則 | 條件 | 預設參數 | 產出欄位 |
| --- | --- | --- | --- |
| `missing` | `value` 為 null 或非法 | n/a | `qc_flags += missing` |
| `out_of_range` | `value` 超出 metadata 上下界 | 由 `sensor_metadata` 上下界決定 | `qc_flags += out_of_range`，`qc_reason` 包含上下界 |
| `stuck_value` | 同值連續 N 筆 | 預設 12 筆，可 per sensor override | `qc_flags += stuck_value`，紀錄 run length |
| `spike` | 與前一筆差值 > 門檻 | 依 `sensor_type` 或 config 設定 | `qc_flags += spike`，紀錄差值 |
| `frequency_issue` | 時間差 deviates 預期頻率 | 先以固定頻率規則判定 | `qc_flags += frequency_issue`，紀錄 gap |

## 查詢介面需求

- A1 第一版不預設全面新建 `/api/sensors/...` 系列端點。
- 以既有原系統 API 為主，外層補查詢協調、參數正規化與回覆格式轉換。
- 已盤點的既有 API 包含：
  - `POST /fx/api/Sensor/GetWaterSensorBasicDataBySensorId`
  - `POST /fx/api/Sensor/GetSensorChartData`
  - `POST /fx/api/Sensor/GetSensorGeneralQueryData`
  - `POST /fx/api/Station/GetStationAlertData`
  - `GET /fx/api/Sensor/GetWaterSensorType`
  - `GET /fx/api/Sensor/GetWaterSensorArea`
  - `GET /fx/api/Sensor/GetSensorByStationId`
- 若既有 API 無法直接支援 A1 查詢意圖，再補 facade 或新增最小必要端點。

LINE Bot 第一版支援的意圖包括：

- 查某感測器最新值
- 查某感測器指定時間點數值
- 查某段時間峰值或谷值
- 查最近 N 小時或 N 天是否有異常

## 範例資料位置

`data/sample/` 目前依用途分成三類，供 A 系統規格、mapping 與 PoC 使用：

- `data/sample/raw/sensor_data_20260325.csv`：感測資料樣本，對應 `SensorData` 的實際觀測列。
- `data/sample/meta/sensor_metadata.csv`：感測器 metadata 樣本，對應 `Sensors` 主檔內容。
- `data/sample/meta/sensor_types.csv`：感測器型別對照，對應 `SensorTypes`。
- `data/sample/meta/areas.csv`：區域對照，對應 `Areas`。
- `data/sample/meta/stations.csv`：測站主檔，對應 `Stations`。
- `data/sample/schema/sensor_data.sql`：`SensorData` 建表 DDL。
- `data/sample/schema/sensors.sql`：`Sensors` 建表 DDL。

這樣拆分的目的：

- `raw/` 放觀測資料樣本，方便設計 normalize 與 QC 測試。
- `meta/` 放感測器型別、區域、測站與感測器主檔，方便做欄位映射與查詢別名解析。
- `schema/` 放來源系統 DDL，方便撰寫語意標準與 raw-to-normalized mapping。

## 目前文件

- `README.md`：專案頂層說明與 A 系統入口。
- `docs/specs/a1-mvp.md`：A1 MVP 產品/範圍規格。
- `docs/specs/a-system-schema.md`：A 系統語意標準與 raw-to-normalized mapping。
- `docs/specs/a1-qc-rules.md`：A1 QC 規則規格。
- `docs/specs/a1-line-query.md`：LINE 查詢系統規格。
- `docs/discussions/srec-2025-ai-summary.md`：SREC 會議摘要。

## 待辦清單

1. 核對 `GetSensorChartData`、`GetSensorGeneralQueryData` 等既有 API 的實際 payload。
2. 釐清 `Value1/Value2` 在不同感測器類型下的正式業務語意。
3. 定義門檻參數維護方式（config table, yaml, UI）。
4. 設計 LINE Bot 文字 + 模板回覆格式與部署流程。
5. 確認 `Stations.X` / `Y` 的座標系統與異常值清理方式。
