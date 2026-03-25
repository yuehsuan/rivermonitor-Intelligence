# rivermonitoring

河川監測資料分析與 AI 原型專案。

## 專案目標

這個專案預計作為單一主專案，逐步發展三個模組群組：

- `A`：感測資料清洗與品質控管
- `B`：影像／文字辨識
- `C`：整合評分、預測與決策支援

目前第一階段先聚焦在 `A1`，也就是感測資料 QC 與 LINE 查詢 MVP。

## 技術與整合原則

- 後續系統實作以 .NET 最新穩定版為原則，避免採用過舊版本或僅限實驗性質的技術選型。
- 系統設計需保留與既有河川監測系統整合的能力，包含資料模型、API 邊界與部署方式。
- 若 A1 MVP 完成並驗證可行，後續應以可併回原系統為優先方向，而非長期維持平行獨立系統。

## 專案結構

```text
rivermonitoring/
  CONTRIBUTING.md
  docs/
    a_system/
      README.md
    discussions/
      srec-2025-ai-summary.md
    roadmap/
    specs/
      a-system-schema.md
      a1-line-query.md
      a1-mvp.md
      a1-qc-rules.md
  data/
    raw/
    sample/
      raw/
      meta/
      schema/
    processed/
  sql/
  src/
    common/
    a_qc/
    b_vision/
    c_decision/
  notebooks/
  tests/
```

## 子系統文件

- [A 系統 README](docs/a_system/README.md)：A1 QC MVP（三層流程、語意標準、查詢 API）。
- B 系統、C 系統 README 規劃中，待 A 系統穩定後補齊並在此連結。

## 目前範圍

現階段聚焦在 `A` 系統，優先完成具備查詢能力的 `A1` MVP：

- 建立可持續擴充的主專案骨架
- 定義感測資料語意標準（欄位、單位、命名規則）
- 實作 `A1` rule-based QC 與摘要輸出
- 預留查詢介面（API/LINE Bot）可檢視 QC 結果與原始數值
- 保留未來擴充 `B` 與 `C` 的空間

## A 系統 MVP（A1）

### 核心流程（三層架構）

1. **Ingest & Normalize**：批次或串流讀取 `Sensors`、`SensorData`、`SensorTypes`、`Areas`、`Stations`，轉成統一的 A1 schema（`sensor_id`, `station_id`, `station_name`, `observed_at`, `value`, ...），同時套用語意標準、型別正規化、座標補齊與欄位補值。
2. **QC Engine**：執行 `missing/out_of_range/stuck_value/spike/frequency_issue` 規則，輸出逐筆 `qc_flags`, `qc_reason`，並彙整每日/每站摘要、可疑感測器排行。
3. **Query Interface**：優先沿用原系統既有 API，必要時補查詢協調層或 facade，提供 LINE Bot 或管理端查詢「最近 N 小時是否異常」「指定日期峰值」「某時間點的值與旗標」，並對接通知/報表流程。

> 詳細說明與設計細節請參考 [A 系統 README](docs/a_system/README.md)。

### 第一版 QC 規則

- `missing`
- `out_of_range`
- `stuck_value`
- `spike`
- `frequency_issue`

### 第二階段延伸

- 分布/rolling 異常分數
- 時序/變點偵測
- 多變量異常分數
- 堤防健康度評估（AHP）所需指標

## 即將交付

- `docs/specs/a1-mvp.md`：A1 MVP 產品/範圍規格
- `docs/specs/a-system-schema.md`：A 系統語意標準 v0.2
- `docs/specs/a1-qc-rules.md`：A1 QC 規則規格
- `docs/specs/a1-line-query.md`：LINE 查詢系統規格
- `docs/discussions/srec-2025-ai-summary.md`：SREC 2025 會議摘要與決議
- `data/sample/`：A 系統 PoC 使用的 raw/meta/schema 範例資料
