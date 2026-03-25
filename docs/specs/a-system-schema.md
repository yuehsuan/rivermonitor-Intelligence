# A 系統語意標準 v0.2

## 目的

定義 A 系統在資料接入、標準化、QC 判斷與 LINE 查詢服務中共用的欄位語意、命名規則與 raw-to-normalized mapping，作為 `A1` MVP 的資料基準。

## 來源資料

目前已取得的來源樣本如下：

- `data/sample/schema/sensors.sql`：來源系統 `Sensors` 主檔 DDL
- `data/sample/schema/sensor_data.sql`：來源系統 `SensorData` 觀測資料 DDL
- `data/sample/meta/sensor_metadata.csv`：`Sensors` 匯出樣本
- `data/sample/meta/sensor_types.csv`：`SensorTypes` 查詢結果
- `data/sample/meta/areas.csv`：`Areas` 查詢結果
- `data/sample/meta/stations.csv`：`Stations` 查詢結果
- `data/sample/raw/sensor_data_20260325.csv`：`SensorData` 匯出樣本

## 適用範圍

- 批次或串流讀取的 sensor raw data
- 經過 normalize 後的標準化資料
- QC Engine 產出的逐筆旗標與摘要結果
- API / FaaS / LINE Bot 查詢回傳格式

## 核心命名原則

- `station_id`：測站唯一識別碼，優先使用來源中的 `StationId`
- `sensor_id`：感測器唯一識別碼，優先使用來源中的 `SensorID`
- `sensor_type`：由來源 `SensorType` 正規化成固定枚舉值
- `observed_at`：量測時間，採 `ISO 8601`，預設時區為 `UTC+8`
- `longitude`：測站經度，對應 `Stations.X`
- `latitude`：測站緯度，對應 `Stations.Y`

## 來源資料摘要

### `Sensors` 主檔

用途：
- 提供感測器類型、名稱、單位、上下界與測站關聯

目前 A1 優先使用欄位：
- `SensorID`
- `SensorType`
- `SensorNameA`
- `AreaID`
- `StationId`
- `DataUnit`
- `HiLimit01`
- `HiLimit02`
- `HiLimit03`
- `LoLimit01`
- `LoLimit02`
- `LoLimit03`
- `LastDataTime`
- `DataTable`
- `DataField`
- `ImportFlag`
- `DisableState`

### `SensorTypes`

用途：
- 提供正式的感測器類型、中文名稱、簡碼與預設單位

目前 A1 優先使用欄位：
- `SensorType`
- `SensorTypeName`
- `SensorTypeSimple`
- `Unit`

### `Areas`

用途：
- 提供區域代碼與區域名稱，作為測站與查詢條件的共用主檔

目前 A1 優先使用欄位：
- `AreaID`
- `AreaName`

### `Stations`

用途：
- 提供測站名稱、區域、座標與位置描述

目前 A1 優先使用欄位：
- `StationID`
- `StationNameA`
- `AreaId`
- `X`
- `Y`
- `LocationNote`

### `SensorData` 觀測資料

用途：
- 提供逐筆量測值、時間戳、來源資訊與部分裝置狀態

目前 A1 優先使用欄位：
- `SensorID`
- `RecordTime`
- `Value1`
- `Value2`
- `AlarmLevel`
- `UpdateTime`
- `DataFrom`
- `RawValue11`
- `RawValue12`
- `BatteryVolt`
- `Leak`

## `sensor_type` 正規化

| 來源 `SensorType` | `SensorTypeSimple` | 正規化 `sensor_type` | 備註 |
| --- | --- | --- | --- |
| `Camera` | `CAM` | `camera` | 影像 |
| `Crack` | `CRK` | `crack` | 裂縫計 |
| `Earthquake` | `EQ` | `earthquake` | 地震儀 |
| `Gate` | `GT` | `gate` | 閘門 |
| `Humidity` | `RH` | `humidity` | 濕度 |
| `Rain` | `RN` | `rain` | 雨量 |
| `Sink` | `SNK` | `sink` | 沉陷 |
| `Slope` | `SLP` | `slope` | 傾斜 |
| `Temperature` | `Tmp` | `temperature` | 溫度 |
| `WaterLevel` | `WL` | `water_level` | 水位 |
| `WindDirection` | `WD` | `wind_direction` | 風向 |
| `WindSpeed` | `WS` | `wind_speed` | 風速 |
| 其他未識別值 | - | `unknown` | 保留原值於 `source_sensor_type`，待人工確認 |

## normalized schema

### 分層建議

A1 建議將主檔與時序資料分層處理：

- `station_metadata`：測站層級主檔，存放測站名稱、區域、座標、位置描述
- `sensor_metadata`：感測器層級主檔，存放感測器類型、名稱、單位、上下界、所屬測站
- `normalized_readings`：逐筆觀測值

若 A1 實作階段希望降低 join 成本，可在 `normalized_readings` 保留部分冗餘欄位，例如 `station_id`、`sensor_type`、`unit`，但欄位語意仍以主檔為準。

### `station_metadata`

| 欄位 | 型別 | 必填 | 說明 |
| --- | --- | --- | --- |
| `station_id` | string | yes | 測站唯一 ID，對應 `StationID` |
| `station_name` | string | no | 對應 `StationNameA` |
| `area_id` | string | no | 區域代碼，對應 `AreaId` |
| `area_name` | string | no | 由 `Areas.AreaName` 補入 |
| `longitude` | float | no | 對應 `Stations.X` |
| `latitude` | float | no | 對應 `Stations.Y` |
| `location_note` | string | no | 對應 `LocationNote` |
| `source_station_category` | string | no | 對應 `StationCategory` |
| `source_station_status` | string | no | 對應 `Status` |

### `sensor_metadata`

| 欄位 | 型別 | 必填 | 說明 |
| --- | --- | --- | --- |
| `sensor_id` | string | yes | 感測器唯一 ID，對應 `SensorID` |
| `station_id` | string | no | 測站唯一 ID，對應 `StationId` |
| `area_id` | string | no | 區域代碼，優先對應 `AreaID`，可再與 `station_metadata.area_id` 對照 |
| `sensor_type` | enum | yes | 正規化後感測器類型 |
| `source_sensor_type` | string | yes | 來源 `SensorType` 原值 |
| `sensor_type_name` | string | no | 由 `SensorTypes.SensorTypeName` 補入 |
| `sensor_type_simple` | string | no | 由 `SensorTypes.SensorTypeSimple` 補入 |
| `sensor_name` | string | no | 對應 `SensorNameA` |
| `unit` | string | no | 標準單位，優先對應 `DataUnit` |
| `hi_limit_1` | float | no | 一級上限 |
| `hi_limit_2` | float | no | 二級上限 |
| `hi_limit_3` | float | no | 三級上限 |
| `lo_limit_1` | float | no | 一級下限 |
| `lo_limit_2` | float | no | 二級下限 |
| `lo_limit_3` | float | no | 三級下限 |
| `data_table` | string | no | 來源資料表 |
| `data_field` | string | no | 來源欄位描述，例如 `value1;value2` |
| `last_data_time` | datetime | no | metadata 記錄的最後量測時間 |
| `import_flag` | boolean | no | 對應 `ImportFlag` |
| `is_enabled` | boolean | yes | 由 `DisableState` 轉換，預設 `true` |

### `normalized_readings`

| 欄位 | 型別 | 必填 | 說明 |
| --- | --- | --- | --- |
| `sensor_id` | string | yes | 感測器 ID |
| `station_id` | string | no | 由 metadata 補入 |
| `area_id` | string | no | 由 metadata 補入 |
| `sensor_type` | enum | yes | 正規化後感測器類型 |
| `observed_at` | datetime | yes | 對應 `RecordTime` |
| `value` | float | yes | A1 主查詢值，預設對應 `Value1` |
| `value_secondary` | float | no | 對應 `Value2` |
| `unit` | string | no | 由 metadata 補入 |
| `raw_value_1` | float | no | 對應 `RawValue11` |
| `raw_value_2` | float | no | 對應 `RawValue12` |
| `alarm_level` | string | no | 對應 `AlarmLevel` |
| `source_system` | string | no | 對應 `DataFrom` |
| `updated_at` | datetime | no | 對應 `UpdateTime` |
| `battery_volt` | float | no | 對應 `BatteryVolt` |
| `leak_flag` | boolean | no | 對應 `Leak` |
| `ingested_at` | datetime | yes | 進入 A 系統時間 |

## raw-to-normalized mapping

### `Stations` + `Areas` -> `station_metadata`

| 來源欄位 | 目標欄位 | 轉換規則 |
| --- | --- | --- |
| `Stations.StationID` | `station_id` | 直接對映 |
| `StationNameA` | `station_name` | 直接對映 |
| `Stations.AreaId` | `area_id` | 直接對映 |
| `Areas.AreaName` | `area_name` | join by `area_id` |
| `X` | `longitude` | 直接對映 |
| `Y` | `latitude` | 直接對映 |
| `LocationNote` | `location_note` | 直接對映 |
| `StationCategory` | `source_station_category` | 保留原值 |
| `Status` | `source_station_status` | 保留原值 |

### `Sensors` -> `sensor_metadata`

| 來源欄位 | 目標欄位 | 轉換規則 |
| --- | --- | --- |
| `SensorID` | `sensor_id` | 直接對映 |
| `StationId` | `station_id` | 直接對映，若為空則保留 null |
| `AreaID` | `area_id` | 直接對映 |
| `SensorType` | `source_sensor_type` | 保留原值 |
| `SensorTypes.SensorTypeName` | `sensor_type_name` | join by `SensorType` |
| `SensorTypes.SensorTypeSimple` | `sensor_type_simple` | join by `SensorType` |
| `SensorType` | `sensor_type` | 依正規化表映射 |
| `SensorNameA` | `sensor_name` | 直接對映 |
| `DataUnit` | `unit` | 優先使用 `Sensors.DataUnit`，缺值時可回退 `SensorTypes.Unit` |
| `HiLimit01~03` | `hi_limit_1~3` | 直接對映 |
| `LoLimit01~03` | `lo_limit_1~3` | 直接對映 |
| `DataTable` | `data_table` | 直接對映 |
| `DataField` | `data_field` | 直接對映 |
| `LastDataTime` | `last_data_time` | 直接對映 |
| `ImportFlag` | `import_flag` | 直接對映 |
| `DisableState` | `is_enabled` | `0 -> true`, `1 -> false` |

### `SensorData` + `sensor_metadata` + `station_metadata` -> `normalized_readings`

| 來源欄位 | 目標欄位 | 轉換規則 |
| --- | --- | --- |
| `SensorData.SensorID` | `sensor_id` | 直接對映 |
| `sensor_metadata.station_id` | `station_id` | join by `sensor_id` |
| `sensor_metadata.area_id` | `area_id` | join by `sensor_id` |
| `sensor_metadata.sensor_type` | `sensor_type` | join by `sensor_id` |
| `RecordTime` | `observed_at` | 轉成 `ISO 8601` |
| `Value1` | `value` | A1 預設主值 |
| `Value2` | `value_secondary` | 直接對映 |
| `sensor_metadata.unit` | `unit` | join by `sensor_id` |
| `RawValue11` | `raw_value_1` | 直接對映 |
| `RawValue12` | `raw_value_2` | 直接對映 |
| `AlarmLevel` | `alarm_level` | 直接對映 |
| `DataFrom` | `source_system` | 直接對映 |
| `UpdateTime` | `updated_at` | 直接對映 |
| `BatteryVolt` | `battery_volt` | 直接對映 |
| `Leak` | `leak_flag` | 直接對映 |

## A1 查詢最小必要欄位

下列欄位需優先可用，才能支援 LINE 查詢 MVP：

- `sensor_id`
- `station_id`
- `station_name`
- `area_id`
- `sensor_type`
- `observed_at`
- `value`
- `unit`
- `alarm_level`
- `longitude`
- `latitude`

## QC 輸出欄位

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `qc_flags` | array<string> | 逐筆 QC 旗標，例如 `missing`, `spike` |
| `qc_reason` | string | 人可讀的判定原因 |
| `is_anomalous` | boolean | 是否存在任一 QC flag |
| `rule_version` | string | 規則版本，例如 `a1-qc-v0.1` |

## 後續待確認

- `Value1` / `Value2` 在不同感測器類型下的實際語意
- `AlarmLevel` 的枚舉定義與業務意義
- `StationId`、`AreaID`、`SubId` 在查詢上的正式角色
- `Stations.X` / `Y` 是否全部皆為 WGS84 經緯度，或需額外座標檢核
