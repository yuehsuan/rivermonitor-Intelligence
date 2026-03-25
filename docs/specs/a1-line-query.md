# A1 LINE 查詢系統規格

## 目的

定義 A1 MVP 中，LINE 查詢系統的分層架構、意圖格式、介面責任與第一版查詢能力，並說明如何優先對接既有河川監測系統 API。

## 設計原則

- 將自然語言理解與地端查詢執行拆分
- 前端對話能力可持續更新，地端資料查詢保持穩定可控
- 第一版以查得準、答得穩、可追溯為優先

## 系統分層

### Layer 1: Conversation / NLU Gateway

功能：
- 接收 LINE 使用者訊息
- 使用雲端 AI 模型解析自然語言
- 轉成標準化 intent JSON

### Layer 2: Query Orchestrator

功能：
- 驗證 intent JSON
- 補齊時間範圍與查詢參數
- 進行感測器、測站、別名正規化
- 決定查詢哪個既有 API、哪個 normalized view，或是否需要 facade

### Layer 3: Local Data & QC Engine

功能：
- 優先呼叫原系統既有 API
- 查詢 `normalized_readings`
- 查詢 `qc_readings`、`qc_daily_summary`
- 必要時補查 `station_metadata`、`sensor_metadata`

### Layer 4: Response Generator

功能：
- 將結構化查詢結果轉成 LINE 回覆訊息
- 第一版以模板回覆為主

## 支援的第一版意圖

| intent | 說明 |
| --- | --- |
| `query_latest_value` | 查詢最新值 |
| `query_value_at_time` | 查詢指定時間點 |
| `query_peak` | 查詢峰值/谷值 |
| `query_anomaly_status` | 查詢最近異常 |

## 標準化 intent JSON 範例

```json
{
  "intent": "query_peak",
  "sensor_id": "WL0139",
  "station_id": "ST0107",
  "sensor_type": "water_level",
  "time_range": {
    "start": "2026-03-20T00:00:00+08:00",
    "end": "2026-03-25T23:59:59+08:00"
  },
  "aggregation": "max"
}
```

## 第一版查詢介面策略

- 第一版不預設全面新建 `/api/sensors/...` 系列端點
- 以既有原系統 API 為主，外層只補查詢協調、參數正規化與回覆格式轉換
- 若既有 API 缺少 A1 必要能力，再補 facade 或新增最小必要端點

## 現有 API 對應

下列為目前已盤點到、與 A1 查詢最相關的原系統 API：

| A1 意圖 | 優先對應 API | 目前判斷 |
| --- | --- | --- |
| `query_latest_value` | `POST /fx/api/Sensor/GetWaterSensorBasicDataBySensorId` | 可作為最新狀態與基本資料來源 |
| `query_value_at_time` | `POST /fx/api/Sensor/GetSensorChartData` | 可作為指定區間查詢來源，需在 orchestrator 端取目標時間點 |
| `query_peak` | `POST /fx/api/Sensor/GetSensorChartData` | 可作為區間峰值/谷值來源，需在 orchestrator 端計算 max/min |
| `query_anomaly_status` | `POST /fx/api/Station/GetStationAlertData`、`POST /fx/api/Sensor/GetSensorGeneralQueryData` | 可作為站點告警與綜合查詢來源，但需再確認是否足夠支援 A1 的 QC 定義 |
| metadata lookup | `GET /fx/api/Sensor/GetWaterSensorType`、`GET /fx/api/Sensor/GetWaterSensorArea`、`GET /fx/api/Sensor/GetSensorByStationId` | 可支援感測器類型、區域、測站與感測器關聯查詢 |

## 目前缺口

- 既有 swagger 雖有 `GetSensorChartData`，但回傳格式在文件中仍為泛型字串，實際 payload 需再核對
- `query_value_at_time` 與 `query_peak` 目前較像透過 chart data 在外層計算，不一定已有專用端點
- `query_anomaly_status` 目前可利用站點告警或 general query 類 API，但是否對應 A1 `qc_flags` / `qc_reason` 還未確認
- 若未來要查「原始值 + QC 判定 + 原因」同時回傳，可能仍需新增 facade 或新的查詢端點

## 第一版回覆內容

每次回覆至少包含：

- 感測器或測站名稱
- 查詢時間或時間區間
- 數值與單位
- `QC` 狀態
- 若有異常，附簡短說明

## 第一版非範圍

- 多輪複雜對話推理
- 由 LLM 直接生成 SQL
- 沒有限制的自由問答
- 直接查詢未經 normalize 的來源表
- 為了 LINE 查詢而全面重寫原系統既有 API

## 後續擴充

- 對話上下文記憶
- 多感測器比較
- 異常摘要生成
- 主動推播與告警通知

## 整合原則

- A1 的對話層可以新增，但資料查詢層應優先貼合原系統既有服務能力
- Query Orchestrator 的責任是把使用者意圖轉成穩定查詢，不是讓 LLM 直接碰底層資料庫
- 若既有 API 已足夠，優先做參數整理與格式轉換；若不足，再新增最小必要端點
