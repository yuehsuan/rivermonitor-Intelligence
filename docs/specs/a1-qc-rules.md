# A1 QC 規則規格

## 目的

定義 A1 MVP 使用的第一版 rule-based QC 規則、輸入欄位、輸出格式與適用範圍。

## 共用輸入欄位

- `sensor_id`
- `sensor_type`
- `observed_at`
- `value`
- `value_secondary`
- `unit`
- `alarm_level`

## 共用輸出欄位

- `qc_flags`
- `qc_reason`
- `is_anomalous`
- `rule_version`

## 規則 1：`missing`

目的：
- 標記缺值、非法值或不可解析值

判斷：
- `value` 為 null
- `value` 非數值

輸出：
- `qc_flags += missing`
- `qc_reason = value is null or invalid`

## 規則 2：`out_of_range`

目的：
- 標記超出設備或物理合理範圍的數值

判斷：
- 參考 `sensor_metadata` 中的 `hi_limit_1~3` / `lo_limit_1~3`
- 若 metadata 無上下界，則暫不判定

輸出：
- `qc_flags += out_of_range`
- `qc_reason` 需包含超出的上下界資訊

## 規則 3：`stuck_value`

目的：
- 標記連續重複值，可能代表感測器卡值

判斷：
- 同一 `sensor_id` 的 `value` 連續相同達 N 筆
- A1 預設 `N = 12`

輸出：
- `qc_flags += stuck_value`
- `qc_reason` 需包含 run length

## 規則 4：`spike`

目的：
- 標記與前一筆相比變化過大的點

判斷：
- 同一 `sensor_id` 下，`abs(value - previous_value)` 大於門檻
- 門檻預設由 `sensor_type` 決定，後續可改為 config table

輸出：
- `qc_flags += spike`
- `qc_reason` 需包含差值

## 規則 5：`frequency_issue`

目的：
- 標記資料回傳頻率異常或缺筆

判斷：
- 同一 `sensor_id` 的 `observed_at` 間距偏離預期頻率
- A1 先以固定頻率規則判定，之後可 per sensor 調整

輸出：
- `qc_flags += frequency_issue`
- `qc_reason` 需包含 gap

## 規則適用說明

- `missing`：所有 `sensor_type`
- `out_of_range`：需有 metadata 上下界者
- `stuck_value`：適用連續量測型感測器
- `spike`：適用連續量測型感測器
- `frequency_issue`：適用有預期頻率的感測器

## 參數管理建議

A1 先以靜態設定為主，後續可升級為：

- config table
- YAML / JSON 設定檔
- per sensor override

## 後續擴充

- 依 `sensor_type` 細分不同門檻
- `Value2` 納入特定 sensor 的 QC 判斷
- 增加 `battery_low`、`leak_detected` 等裝置狀態規則
