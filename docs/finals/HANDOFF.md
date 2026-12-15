# 決賽工作交接（接手的人先讀這份）

> 完整計畫：[`docs/finals/plan.md`](plan.md)（W1～W9、取捨順序、當天清單）。
> 這份檔案只記「現在做到哪、下一步做什麼、要注意什麼」。**每次停下來前都要更新這份並 push。**
> 最後更新：2026/12/15

## 怎麼接手（給下一個 Claude Code / 組員）
1. `git clone https://github.com/MickXie/wifi-csi-guardian.git`（fork；原始 repo 是 `OscarAFK-code/wifi-csi-guardian`，MickXie 沒有推送權限）
2. `git remote add upstream https://github.com/OscarAFK-code/wifi-csi-guardian.git`
3. 讀 `CLAUDE.md` → `docs/finals/plan.md` → 本檔「待辦」那節，從第一個 ⏳ 接著做
4. 對 Claude Code 說：「讀 docs/finals/HANDOFF.md，接著做」

## 兩台電腦的分工
| 電腦 | 有什麼 | 做什麼 |
|---|---|---|
| **開發機**（`~/wifi-csi-guardian`，有 `.env/` 環境） | 板子 A/B、`data/raw/`、`models/rf_S01+S02_to_S03+S03b.joblib` | 實機、重播、W3 錄製與分析、preflight 驗證、燒三種頻道韌體、展場預演 |
| **MickXie 的 Mac**（只有程式碼） | 沒有板子、沒有資料與模型、沒有 numpy 環境 | 寫程式（用合成資料測）、文件、海報、儀表板（模擬資料） |

開發機要拿到這邊的成果：`git remote add mick https://github.com/MickXie/wifi-csi-guardian.git && git fetch mick && git merge mick/main`

## 規則（摘要，細節見 plan.md 第 0 節）
- **不可改 `results/` 既有檔案**（初賽數據凍結）；新實驗放 `results/finals/`，標「決賽補充實驗，非期末測試」
- repo 公開：token、API key、組員／受試者真名、學號、電話不進 git；金鑰放環境變數或 `.env.local`（已在 `.gitignore`）
- 組員姓名在 plan.md 已換成「組員A～E」，對照表只在組內
- 不用中國模型（Qwen、DeepSeek、GLM、Yi、Baichuan）
- 每個工作項目一個分支 `finals/<項目>`，驗收後合併回 main

## 第 3 節現況檢查（2026/12/15）
| 項目 | 狀態 |
|---|---|
| `realtime.py --simulate` 重播 S03／S03b | ⏳ 要在開發機確認（這台沒有資料與模型） |
| 兩片板子、韌體 `csi_recv_custom` | ⏳ 要在開發機確認 |
| Telegram 推播到手機 | ⏳ 未確認 |
| 作品說明書最終版 | ✅ 使用者有最終 PDF（15 頁，不進 git，含個資）；repo 內 `docs/report/作品說明書.docx` 是 12/01 版，之後組員在 Pages 改過 |
| 展示影片 | ✅ 初賽已拍（2:37，YouTube）；決賽短片要依 plan W6-2 更新 |

## 待辦與進度
狀態：✅ 完成　🔄 進行中　⏳ 未開始　🧪 程式完成、待實機驗收

| 項目 | 優先 | 狀態 | 分支 | 備註 |
|---|---|---|---|---|
| 交接機制（本檔、plan.md） | — | ✅ | `finals/handoff` | |
| W2 觀察品質閘門 | P0 | ⏳ | `finals/quality-gate` | |
| W1 展場模式、preflight、launcher、換頻道 SOP | P0 | ⏳ | `finals/booth-mode` | |
| W6 海報、短片、解說稿 | P1 | ⏳ | `finals/poster` | 海報 12/17 晚定稿、12/18 送印 |
| W3 日常使用誤報 | P1 | ⏳ | — | 開發機＋浴室錄製 |
| W4 事件紀錄、每日統計、LLM 報告、儀表板 | P1 | ⏳ | `finals/dashboard` | |
| W5 架構文件 | P1 | ⏳ | `finals/architecture` | |
| W8 詢答手冊 | P1 | ⏳ | `finals/qa` | |
| W7 測試、CI、REPRODUCE.md | P1 | ⏳ | `finals/tests` | |

## 需要使用者決定或提供
- 零件實際購買價格（W8 Q11）
- LLM API key（W4；沒有也行，會退回規則版）
- 決賽短片的 YouTube 連結（W6 QR code）
- 隊名、學校、指導老師要不要上海報（海報會公開展示，但不進 git 也可以：用本機設定檔填）

## 工作紀錄（新的寫在最上面）
- 12/15：fork 到 MickXie、建立交接機制（本檔與 plan.md）
