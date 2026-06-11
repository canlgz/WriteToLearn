# WriteToLearn — LINE × GAS × Drive 學習歷程記錄器

手機透過 LINE 把每天的學習隨手寫下（文字 / 圖 / 語音 / 影片 / 檔 / 貼圖），系統自動轉文字、embedding、長出主題與學習歷程。

> **不再是 MVP**。三段中軸已成形：① 隨手寫訊息 → ② 隨身查脈絡 → ③ 脈絡生歷程。轉折偵測與評鑒已可運作。
>
> 🚀 **想自己架一個？** 跟著 [`docs/SETUP.md`](docs/SETUP.md) 一步步做（LINE Messaging API + Google Apps Script + Gemini + Drive，約 20–30 分鐘；全程免付費額度內可跑）。金鑰只放在 Apps Script 的 Script Properties，不進程式碼。

## 三段中軸（直接對應 `/help` 三張卡）

1. **隨手寫訊息**：所有 LINE 訊息靜默落地；圖/音/影/檔丟出 Quick Reply 讓你選「詳細 / 摘要 / 幫我決定」。可選用 `/explore` 開一段「探索敘事段」（課/工作坊/讀書會）框住時間區段。
2. **隨身查脈絡**：`/now` `/episodes` 看時間軸；`/recall` `/ask` `/themes` 走語義軸；`/journey` `/portfolio` 看歷程與總冊。
3. **脈絡生歷程**：背景管線每 ~5 分一輪——記錄 → 主題群組（脈絡）→ 候選歷程 → 轉折評鑒達標 → 學習歷程。轉折評鑒採 multi-signal composite + 校準集（MAE 0.07, r > 0.93）。

完整資料模型與升格判準見 [`docs/design/context-to-journey.md`](docs/design/context-to-journey.md)。

## 指令

| 指令 | 用途 |
| --- | --- |
| 直接傳訊息 | 文字 / 圖 / 語音 / 影片 / 檔 / 貼圖 → 自動記錄 |
| 引用某則訊息 | 補充到那則；或 `/edit` 更正、`/del` 刪除 |
| `/now`（`/today` 別名） | 目前記事：今日重點摘要＋心情・聚焦 |
| `/portfolio`（`/story` 別名） | 學習歷程總冊：把（已定案優先的）歷程合成 PDF＋網頁完整版 |
| `/episodes`（`/ep`） | 敘事片段（今日＋按月） |
| `/recall <字>`（`/search` 別名） | 語意回想，hybrid cosine + keyword |
| `/ask <問>` | 有來源的答案，score-gated 三檔信心 |
| `/themes` | 主題群組：大類 → 主題 → 記錄 |
| `/journey`（`/歷程`） | 學習歷程一覽；當條件達標可「補一個轉折」升格 |
| `/explore <名> [分]` | 開一段探索敘事段；`/explore end` 結束、`/explore list [字]` 清單 |
| `/rebuild`（`/重算`） | 手動跑一次升格 + 轉折偵測 |
| `/me`（`/stats` `/usage` `/setup`） | 儀表板：用量、Drive、待處理 |
| `/help` | 三張卡的完整指令說明 |

## 架構

```
LINE ──▶ LINE Platform ──▶ GAS Web App (doPost)
                                │
                                ├─ Gemini 2.0 Flash       多模態 → 文字
                                ├─ gemini-embedding-001    向量 (768d)
                                └─ Google Drive
                                     └─ <per-scope folder> (一人一資料夾 / 群組 / 房間)
                                          ├─ raw/               原始檔
                                          ├─ transcripts/        逐字稿 / 描述
                                          ├─ summaries/          時間段總結 (PDF/md)
                                          ├─ _reports/           評鑒校準報告
                                          ├─ embeddings.jsonl    層3 記錄 + 向量
                                          ├─ contexts.jsonl      層4 脈絡（升格自主題群）
                                          ├─ journeys.jsonl      層5 學習歷程 + 轉折標記
                                          ├─ explorations.jsonl  探索敘事段
                                          └─ meta.json           scope 設定與進度
```

雙軸正交（時間 ⊥ 語義），多對多；五個資料層的詳細關係見 [`docs/design/context-to-journey.md`](docs/design/context-to-journey.md) §零、§一。

## 主要原始碼

| 檔案 | 職責 |
| --- | --- |
| `src/Main.gs` / `Router.gs` / `Handlers.gs` | webhook 入口、事件路由、指令分派 |
| `src/Config.gs` | 模型常數、時區、檔名 |
| `src/ChatScope.gs` | 對話 scope → Drive per-scope 資料夾、`meta.json` |
| `src/DriveStore.gs` | Drive IO（raw / transcripts / summaries） |
| `src/Gemini.gs` | Gemini Generation / Embedding 呼叫 |
| `src/LineClient.gs` / `LineProfile.gs` | LINE Messaging API + profile |
| `src/VectorStore.gs` | hybrid cosine + keyword 搜尋 |
| `src/Summary.gs` / `Timeline.gs` | 結構式 / 敘事體總結、時間軸 |
| `src/Topic.gs` / `Category.gs` / `Focus.gs` | 主題群組 / 大類 / K-means |
| `src/ContextStore.gs` / `ContextStory.gs` / `ContextUpgrade.gs` | 層4 脈絡：儲存、敘事、升格 |
| `src/Journey.gs` / `JourneyDetect.gs` | 層5 學習歷程偵測、升格、補一個轉折 |
| `src/TransitionEval.gs` / `Calibration.gs` | 轉折評鑒 multi-signal + 校準集（研究級驗證） |
| `src/Exploration.gs` | 探索敘事段（儀式軸） |
| `src/Dashboard.gs` / `Usage.gs` | `/me` 儀表板、token 累計、費用估算 |
| `src/RichMenu.gs` | Rich Menu 一鍵設定 |
| `src/Simulate.gs` / `TestbedSeed.gs` | 假資料、轉折升格端到端測試種子 |

接手開發者請先讀 [`docs/STATUS.md`](docs/STATUS.md)。

## 部署

完整步驟見 [`docs/SETUP.md`](docs/SETUP.md)。`./deploy.sh` 一鍵 push + deploy（需先設好 `.clasp.json`）。Rich Menu 首次部署在編輯器跑 `setupRichMenu()`。

## 文件

- [`docs/STATUS.md`](docs/STATUS.md) — 開發狀態、檔案地圖、已知限制
- [`docs/SETUP.md`](docs/SETUP.md) — LINE / Apps Script / Gemini 部署
- [`docs/design/context-to-journey.md`](docs/design/context-to-journey.md) — 資料模型與升格判準（規格權威）
- [`docs/test/transition-manual-testbed.md`](docs/test/transition-manual-testbed.md) — 轉折升格手動驗收對照表
- [`docs/LINE_GOTCHAS.md`](docs/LINE_GOTCHAS.md) — LINE / Flex 踩雷集
- [`docs/SCALING.md`](docs/SCALING.md) — 規模上來的瓶頸與對策

## 限制

- GAS Web App 無法讀 request header → 不做 LINE 簽章驗證；改用 URL 保密 + `OWNER_LINE_USER_ID` 白名單。
- 單檔 / 訊息 < 10 MB（GAS + Gemini inline upload）。
- 向量庫是每 scope 一份 JSONL，量級到數千筆都還可接受；再多需換 Firestore / Vertex Vector Search（見 SCALING.md）。
- LINE webhook 期望快回；影像 / 長語音的實際處理走背景排程（每 ~5 分一輪），先靜默落地後補處理。
