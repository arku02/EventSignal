# 就事論市 Justmarket

每天幾百篇台股新聞，大多在講同一件事。Justmarket 把它們收斂成**可驗證的事件**：
合併重複報導、生成摘要與分類、算出「這件事多重要（★1–5）」與「市場信不信（0–100）」，
然後只回傳證據與分數 —— **不給買賣建議**。

> ### 團隊脈絡與我的貢獻
>
> **7 人團隊專案。** 履歷與作品集中以 **EventSignal** 為名，與本 repo 為同一專案。
>
> 我（[陳昱寰 / arku02](https://github.com/arku02)）在此專案中**獨立負責資料來源工程**——
> 來源策略研究、Scrapy Runtime、9 支正式 Spider、Spider Forge（LLM 爬蟲生成系統）、
> 文章資料契約、可信 ingestion 與排程機制。
> 事件聚類、摘要生成、評分模型與前端由其他團隊成員負責。
>
> 本 repo 是公開展示用的快照，commit 歷史已壓縮為單一提交；原始開發歷史保留在團隊私有 repo。

## 我負責的部分：資料來源工程

對應目錄：[`crawler/`](crawler/)、[`spider_forge/`](spider_forge/)、[`backend/ingestion.py`](backend/ingestion.py)、[`data/`](data/)

**Spider Forge — 爬蟲自動化產線**

輸入一個網址，自動判定 API／HTML／Hybrid 抓取策略，交由 LLM 產出 Scrapy 爬蟲，
在隔離容器中驗證；失敗最多兩輪定向修復，通過全部品質檢查才升版為正式 spider。

```
網站證據 → 策略判斷 → 候選產生 → 分層驗證 → 有界修復 → 人工核准
DOM/Network  API/HTML/Hybrid  Spider+契約  語法/Fixture/Sandbox  最多兩輪  Candidate → Runtime
```

已產出 11 支來源 spider，其中 9 支進入正式 Runtime（8 支可排程 ＋ 1 支保留授權閘門）。
遇到登入牆、CAPTCHA、付費內容或證據不足一律停止並交由人工判斷 —— 不繞過、不破解。

**靜默資料遺失除錯（MOPS）**

MOPS 公告以雜湊式 `article_id` 去重，同公司、同日、同主旨會發生碰撞，
導致真實文章被當成重複丟棄（API 回傳 101 筆，實際只寫入 95 筆）。
改為將正規化內容納入雜湊後修正：重載完成 101／101，再次執行新增 0 筆（冪等）。

**共用文章資料契約**

設計標準文章 schema，作為四個下游模組（embedding／clustering／llm／scoring）的共同輸入；
完成涵蓋 10 個來源的可信度、時效、取得難度與法務四維分級。

**工程原則**　Evidence-first · Article Contract · Idempotency · Fail-closed · Candidate／Production 分離

**技術**　Python · Scrapy · Playwright · PostgreSQL (Neon) · Docker · Prefect · pytest · LLM


## 怎麼跑

### 只想看前端：用 Docker，一行

只需要 [Docker](https://www.docker.com/products/docker-desktop/)，不用裝 Node、Python，也不用任何金鑰：

```bash
docker compose up --build -d
```

打開 http://127.0.0.1:8080 。資料來自團隊部署在 Cloud Run 的只讀 API。
之後再開只要 `docker compose up -d`（程式碼有更新才需要 `--build`）。
8080 被占用時，用 `FRONTEND_PORT` 換一個埠。停止：`docker compose down`。

有 `.env` 的話，`docker compose --profile backend up -d` 會再起 `api`、每日管線與 Prefect，
見 [`docs/operations.md`](docs/operations.md#容器)。前端要改接本機 `api` 時，先設 `BACKEND_ORIGIN=http://api:8000`。

### 開發環境

需要 [uv](https://docs.astral.sh/uv/)（Python 3.12）與 Node 20+。

```bash
cp .env.example .env    # 填 DATABASE_URL、LLM_API_KEY、FINMIND_TOKEN
```

### 後端：一個入口

```bash
uv sync --all-extras && uv run python -m backend --help
```

`--help` 就是完整的操作清單，不需要去別的檔案找指令：

| 子命令 | 做什麼 |
|---|---|
| `api` | 啟動只讀 API（http://localhost:8000/docs） |
| `daily` | 跑完整一輪每日管線 |
| `pipeline --stages …` | 只跑指定管線段 |
| `ingest` / `embed` / `finmind` / `market-index` | 單段執行 |
| `health` | 管線健康記分板 |
| `serve-flows` | 掛上 Prefect 三條每日排程並常駐 |

只要開 API 給前端用的話，裝輕量那組就好：

```bash
uv sync --extra api && uv run python -m backend api
```

### 前端

```bash
cd frontend && npm ci && npm run dev
```

`vite dev` 會把 `/api/*` 代理到 `http://127.0.0.1:8000`，所以前後端同源、免 CORS。
線上版走 GitHub Pages，建置時用 `VITE_API_BASE` 指到公開 API。

### 測試與 lint

```bash
uv run pytest
```

```bash
uv run ruff check .
```

```bash
cd frontend && npm run check
```

另外兩套測試環境獨立，各自跑：`uv run pytest spider_forge/tests`、`uv run pytest crawler/tests`。

## 系統長什麼樣

```
爬蟲 ──→ ingestion ──→ embedding ──→ clustering ──→ llm ──→ scoring
crawler/   驗證＋標    BGE-M3        去重成事件      摘要    ★重要性
（Scrapy） ticker      1024 維                       分類    市場驗證分數
                                                              │
                              frontend/  ←──  api（只讀 FastAPI）  ←┘
                          （GitHub Pages）      Cloud Run
```

段與段之間不直接傳資料，一律用 `articles.status` 當交接棒：
`pending → vectorized → clustered → summarized → scored`。
每段只吃上一格狀態、做完推進下一格 —— 所以當機可重跑、單段可重跑，不需要任何暫存檔。

排程由 Prefect 跑三條 flow（皆 Asia/Taipei）：新聞每小時（06–23 時整點）、
大盤指數 15:05、FinMind 籌碼 18:10。細節見 [`docs/operations.md`](docs/operations.md)。

## 目錄

| 路徑 | 是什麼 |
|---|---|
| `backend/` | 後端主套件。子模組職責見 [`__init__.py`](backend/__init__.py) |
| `spider_forge/` | AI 爬蟲生成系統。獨立執行，**不在任何管線 flow 內** |
| `crawler/` | 正式 Scrapy 專案。被 `ingestion` 以子程序呼叫，不被 import |
| `frontend/` | 前端（TypeScript + Vite + three.js），唯一版本 |
| `db/` | PostgreSQL DDL 與 migrations |
| `data/` | 共用語料與 ticker stoplist |
| `scripts/` | 一次性維運腳本（資料修復、DB 觀測） |
| `tests/` | 後端整合測試 |
| `GCP/` | Cloud Run 部署腳本與說明 |
| `docs/` | [架構](docs/architecture.md)、[API 契約](docs/api.md)、[維運](docs/operations.md)、[關鍵決策](docs/decisions.md) |

依賴只有一份來源：根目錄 `pyproject.toml`，鎖檔 `uv.lock`（另附 PEP 751 的 `pylock.toml`，是匯出產物，可刪除重建）。

## 邊界

- **只讀 API**：所有分數在處理層算好存庫，API 不運算、不寫入。
- **不給投資建議**：輸出是證據與分數，不是買賣訊號。
- **取不到資料就說取不到**：前端不以模擬值替代真實資料。
