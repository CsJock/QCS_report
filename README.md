# QCS 報表專案

本專案主要有 3 個 Notebook 工作流：

- `load.ipynb`：把每月原始資料增量合併進 `Parquet_data/*.parquet`。
- `MakeReport/QcsReport.ipynb`：輸出 QCS 公司報表（JSON / HTML / deploy HTML）。
- `health/Healthy_report.ipynb`：輸出健康度 Excel 總表。

## 1. 環境需求

- Python `3.11+`（建議 `3.12`）
- Windows / Linux / WSL 皆可

```bash
python3 -m venv .venv
source .venv/bin/activate  # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## 2. 沒有資料夾時要先建立哪些

如果是新 clone 且資料尚未補齊，至少要有以下路徑：

```text
QCS/
  MakeReport/
    templates/
  health/
  raw_data/
  Parquet_data/
    _state/
```

PowerShell 建立範例：

```powershell
mkdir raw_data, Parquet_data, Parquet_data\_state, health -Force
```

## 3. 必要檔案名稱（重點）

### 3.1 每月放進 `raw_data/<批次日期>/` 的原始檔（建議用 CSV）

檔名請維持以下基底（後面帶日期，例如 `_20260331.csv`）：

1. `VCC 交易資料_YYYYMMDD.csv`
2. `優化主管簽核效率_YYYYMMDD.csv`
3. `公司ID_YYYYMMDD.csv`
4. `客戶站台內簽核流程設定清單_YYYYMMDD.csv`
5. `客戶站台內費用政策設定清單_YYYYMMDD.csv`
6. `憑證在各表單上傳的異常情況_YYYYMMDD.csv`
8. `表單付款資料_YYYYMMDD.csv`
9. `表單內的角色與動作更新_YYYYMMDD.csv`
10. `表單內自訂欄位填寫狀態_YYYYMMDD.csv`
11. `表單內費用項目附件數資訊_YYYYMMDD.csv`

### 3.2 `Parquet_data/` 需要存在的報表資料檔

`QcsReport.ipynb` 依賴：

1. `表單內的角色與動作更新.parquet`
2. `優化主管簽核效率.parquet`
3. `表單內費用項目附件數資訊.parquet`
4. `憑證在各表單上傳的異常情況.parquet`
5. `VCC 交易資料.parquet`
6. `客戶站台內簽核流程設定清單.parquet`
7. `表單內自訂欄位填寫狀態.parquet`
8. `客戶站台內費用政策設定清單.parquet`
9. `公司ID.parquet`

`Healthy_report.ipynb` 依賴（為上述子集）：

1. `表單內的角色與動作更新.parquet`
2. `優化主管簽核效率.parquet`
3. `表單內費用項目附件數資訊.parquet`
4. `客戶站台內費用政策設定清單.parquet`
5. `表單內自訂欄位填寫狀態.parquet`
6. `憑證在各表單上傳的異常情況.parquet`
7. `VCC 交易資料.parquet`
8. `公司ID.parquet`

`health` 可選白名單：

- `health/2025 Q4 健康度總表 - MASTER_WHITELIST.csv`

## 4. 三個設定檔

通常請修改外部設定檔後完全執行，不需要再進 Notebook 改程式碼。

### 4.1 `load_config.json`（專案根目錄）

用途：控制每月 ingest 的來源資料夾與輸出資料夾。

```json
{
  "raw_root": "raw_data/20260317",
  "out_dir": "Parquet_data"
}
```

每月主要改：

- `raw_root` 指到當月批次資料夾（例如 `raw_data/20260410`）。

### 4.2 `MakeReport/qcs_report_config.json`

用途：控制 QCS 報表產製公司清單、模板、輸出目錄、結束月份。

```json
{
  "companies": [{"company_id": "profetaitaiwan"}],
  "template_file": "report_0108_benefits_peer_optimized.html",
  "output_dir": null,
  "end_month_override": "2026-02",
  "run_date_tag": null,
  "use_cache": true,
  "force_rebuild": false
}
```

每月主要改：

- `companies`
- `end_month_override`（格式 `YYYY-MM`）
- 必要時改 `template_file`

### 4.3 `health/healthy_report_config.json`

用途：控制健康報表日期、白名單、輸出檔案名稱。

```json
{
  "report_date": "2026-02-28",
  "whitelist_path": null,
  "output_dir": null,
  "output_filename": "2026_2月_COMMEET_Health_Master_Report_Final.xlsx"
}
```

每月主要改：

- `report_date`（通常填當月月底）
- `output_filename`

## 5. 每月更新 SOP（最重要!!!）

### Step 1: 放新資料

把當月原始檔放到新資料夾，例如：

- `raw_data/20260410/*.csv`

### Step 2: 改 `load_config.json`，再跑 `load.ipynb`

至少確認：

- `raw_root = "raw_data/20260410"`

Run 後會更新：

- `Parquet_data/*.parquet`
- `Parquet_data/_state/ingestion_state.parquet`

### Step 3: 改 `MakeReport/qcs_report_config.json`，再跑 `MakeReport/QcsReport.ipynb`

至少確認：

- `companies`
- `end_month_override`

輸出位置：

- `MakeReport/<YYYYMMDD>/json`
- `MakeReport/<YYYYMMDD>/html`
- `MakeReport/<YYYYMMDD>/html_deploy`

### Step 4: 改 `health/healthy_report_config.json`，再跑 `health/Healthy_report.ipynb`

至少確認：

- `report_date`
- `output_filename`

輸出：

- `health/<output_filename>`

### Step 5: 月更後最小驗證

1. `Parquet_data/公司ID.parquet` 可讀取且有最新資料。
2. `QcsReport` 成功產生 `json/html/html_deploy`。
3. `Healthy_report` 輸出 Excel上面有紀錄客戶的合約類型。
4. 抽一家公司確認報表日期區間符合本月設定。

## 6. 推上 Git 注意事項

- `.gitignore` 已排除 `raw_data/`、`Parquet_data/`、`*.csv`、`*.parquet`、`*.xlsx`。
- 請只提交程式與文件，避免提交大資料檔。
- 若要追蹤大檔，改用 Git LFS。
