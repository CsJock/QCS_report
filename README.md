# QCS 報表專案

本專案包含兩份主要 Notebook：

- `MakeReport/QcsReport.ipynb`：產出 QCS 公司報表（JSON / HTML / deploy HTML）。
- `health/Healthy_report.ipynb`：產出健康度總表 Excel。

## 1. 環境需求

- Python `3.11+`（建議 3.12）
- Windows / Linux / WSL 皆可

安裝依賴：

```bash
python3 -m venv .venv
source .venv/bin/activate  # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## 2. 資料準備（重要）

請將資料放在專案根目錄的固定路徑：

- `raw_data/`
- `health/2025 Q4 健康度總表 - MASTER_WHITELIST.csv`（可選；缺少時健康報表會自動改用空白清單）

資料結構範例：

```text
QCS/
  MakeReport/
  health/
  Parquet_data/
  raw_data/
```

## 3. 執行方式

### A) QCS 報表：`MakeReport/QcsReport.ipynb`

1. 開啟 Notebook，調整 `main()` 內設定區：

```python
config = {
    "companies": [{"company_id": "profetaitaiwan"}],
    "template_file": "report_0108_benefits_peer_optimized.html",
    "output_dir": None,  # None 表示輸出到 MakeReport
}
```

2. Run All。
3. 輸出會在 `MakeReport/<YYYYMMDD>/` 下：

- `json/`
- `html/`
- `html_deploy/`

說明：

- 已支援專案根目錄自動偵測，不再依賴啟動 Jupyter 時的 cwd。
- 模板路徑固定由 `MakeReport/templates/` 解析。

### B) 健康報表：`health/Healthy_report.ipynb`

1. 開啟 Notebook，調整最上方設定區：

```python
REPORT_DATE = pd.to_datetime("2026-02-28")
WHITELIST_PATH = None   # None 代表使用 health 目錄預設白名單
OUTPUT_DIR = None       # None 代表輸出到 health
OUTPUT_FILENAME = "2026_2月_COMMEET_Health_Master_Report_Final.xlsx"
```

2. Run All。
3. 產出 `OUTPUT_DIR / OUTPUT_FILENAME`。

說明：

- 若白名單檔不存在或讀取失敗，流程不會中斷，會改用空白清單繼續產報。

## 4. 常見問題排查

- `Template directory not found`：
  確認 `MakeReport/templates/` 存在，且專案資料夾完整。
- `找不到 Parquet_data`：
  確認 `Parquet_data/` 放在 repo root。
- 健康報表白名單找不到：
  屬預期 fallback 行為，可繼續執行；如需白名單邏輯請補上 CSV。
- `python: command not found`：
  改用 `python3`。

## 5. 推上 Git 前建議

- 先確認 `.gitignore` 有排除 `raw_data/`、`Parquet_data/`、`*.csv`、`*.parquet`、`*.xlsx`。
- 提交程式與文件，不提交大資料檔。
- 若未來需在 Git 追蹤大檔，請改用 Git LFS。
