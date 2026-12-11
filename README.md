# pg-rw-router

以 FastAPI 實作的 PostgreSQL 讀寫分離服務：寫入導向目前的 Primary、讀取導向 Standby，並在叢集發生 switchover 或 failover 時自動跟著切換，不需要在程式裡寫死哪一台是 Primary。

## 背景

一般的讀寫分離範例會假設 Primary 固定不變，但在 HA 叢集中 Primary 是會移動的。本專案的測試環境是 EDB Postgres Advanced Server 18 + EDB Failover Manager（EFM），由 Primary、Standby、Witness 三個節點組成；只要做一次 switchover，寫死「A 節點是 Primary」的設定就會失效。

因此本服務在背景定期對每個節點執行 `SELECT pg_is_in_recovery()`（與 EFM 判斷角色的依據相同），並依結果更新路由表。應用程式只需要說「我要寫入連線」或「我要讀取連線」，不用知道目前是哪一台實體節點。

## 架構

```
            ┌──────────────┐
 client --> │   FastAPI    │
            │  GET  /notes │──> read pool  --> 目前的 Standby
            │  POST /notes │──> write pool --> 目前的 Primary
            └──────┬───────┘
                   │
           ┌───────▼────────┐
           │  ClusterRouter │  <- 背景任務每 5 秒
           └───┬────────┬───┘     檢查 pg_is_in_recovery()
               │        │
           node 01   node 02
          (asyncpg  (asyncpg
            pool)     pool)
```

| 檔案 | 說明 |
| --- | --- |
| `config.py` | 節點清單、連線參數、健康檢查間隔 |
| `db_router.py` | `ClusterRouter`：維護各節點連線池、定期判斷角色、提供讀寫路由 |
| `main.py` | 示範用 API（`/health`、`/notes`） |
| `tests/` | 路由邏輯的單元測試 |

## 快速開始

```bash
pip install -r requirements.txt
export PG_ROUTER_PASSWORD=your_password
export API_KEY=your_api_key
uvicorn main:app --reload --port 8000
```

```bash
curl http://localhost:8000/health
curl -X POST http://localhost:8000/notes \
     -H "Content-Type: application/json" \
     -H "X-API-Key: your_api_key" \
     -d '{"body": "hello from the primary"}'
curl http://localhost:8000/notes
```

回應中的 `served_by` 會標示這次請求實際由哪一台節點處理。

### 環境變數

| 變數 | 說明 | 預設值 |
| --- | --- | --- |
| `PG_ROUTER_DB` | 資料庫名稱 | `edb` |
| `PG_ROUTER_USER` | 使用者 | `enterprisedb` |
| `PG_ROUTER_PASSWORD` | 密碼 | （空） |
| `PG_ROUTER_SSLMODE` | SSL 模式 | `require` |
| `API_KEY` | `POST /notes` 所需的 API key | `DEFAULT_API_KEY`，正式使用請務必更換 |

節點清單設定在 `config.py` 的 `NODES`。

## 切換測試

服務執行中，在叢集上手動觸發 switchover：

```bash
efm promote efm -switchover
```

持續查詢 `/health`，可以看到兩個節點的 `role` 在一個健康檢查週期內對調，服務不需要重啟或修改設定。

## 設計重點

- **角色在執行期動態判斷**：不依賴設定檔指定 Primary，以資料庫本身回報的狀態為準。
- **讀取降級**：沒有可用的 Standby 時，讀取改走 Primary，避免 Standby 故障時讀取全部失敗。
- **偵測 split-brain**：若同時有兩個節點回報自己是 Primary，寫入會直接拋出 `AmbiguousPrimaryError`，不猜測要寫哪一台。
- **斷線自動重連**：啟動時連不上的節點，會在之後的健康檢查中重新嘗試建立連線池。
- **SSL 連線**：預設要求 SSL，對應測試環境中 `pg_hba.conf` 拒絕非 SSL 連線的設定。

## 已知限制

- 本服務是應用程式層、以連線池為單位的路由，不是 pgbouncer、pgpool 那類透明的網路代理。
- 不保證 read-your-writes：剛寫入 Primary 的資料，立刻從 Standby 讀取可能還看不到，需等複寫追上。這是讀寫分離本身的取捨，不是程式錯誤。
- 角色切換後，最多會有一個健康檢查週期（5 秒）的延遲才會更新路由。

## 測試

```bash
pip install pytest
pytest tests/ -v
```

GitHub Actions 會在每次 push 和 pull request 時自動執行測試。
