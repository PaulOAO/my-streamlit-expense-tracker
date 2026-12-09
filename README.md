# 個人記帳 Web App（Google Sheets 同步）

用 Streamlit 做的個人記帳本。側邊欄可新增收入或支出；主畫面顯示總收入、總支出、結餘、分類比例圖與歷史明細，也可以刪除單筆紀錄。帳目透過 `st-gsheets-connection` 讀寫 Google Sheets，欄位為 `date`、`type`、`category`、`amount`、`note`。

## 安裝

需要 Python 3（本倉庫在 Python 3.12 上驗證過安裝與啟動）。

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Google Sheets

在專案根目錄建立 `.streamlit/secrets.toml`。此檔已列入 `.gitignore`，請不要提交。程式使用 `st.connection("gsheets", type=GSheetsConnection)`，所以連線名稱必須是 `gsheets`。

新增與刪除會呼叫 `conn.update`。公開試算表連線不能寫入，請使用服務帳戶（`type = "service_account"`），並把試算表分享給該服務帳戶。`spreadsheet` 可以是試算表網址；服務帳戶也可以改填試算表名稱。憑證只放在本機 secrets，不要寫進 git。

```toml
[connections.gsheets]
spreadsheet = "https://docs.google.com/spreadsheets/d/<試算表ID>/edit"
type = "service_account"
# 其餘欄位為服務帳戶 JSON 的內容（client_email、private_key 等）
```

## 執行

```bash
streamlit run src/expense_tracker/gsheets_expense_tracker.py
```

## 目錄

```text
.
├── .gitignore
├── README.md
├── requirements.txt
└── src/
    └── expense_tracker/
        ├── __init__.py                      # 套件標記，匯入時不啟動介面
        └── gsheets_expense_tracker.py       # Streamlit 介面與 Google Sheets 讀寫
```

沒有本地資料檔、靜態素材或測試。帳目放在 Google Sheets，不在這個倉庫裡。

檢查套件能否匯入（請先完成安裝）。直接匯入應用模組會執行 Streamlit 腳本，終端機可能出現 `missing ScriptRunContext` 警告；平常請用上面的 `streamlit run`。

```bash
PYTHONPATH=src python -m compileall src
PYTHONPATH=src python -c "import expense_tracker"
PYTHONPATH=src python -c "import expense_tracker.gsheets_expense_tracker"
```
