# NVIDIA DGX Spark playbook 清單

**中文** | [English](README.en.md)

NVIDIA 官方替 DGX Spark 準備了很多教學，叫做 **playbook**。有些放在官網，更多的只放在 GitHub。這裡用一個 notebook 把兩邊全部列出來、對照、分類，整理成一份 Excel。

- 影片：（發布後補上連結）
- 文章：（發布後補上連結）

## 只想看清單

下載 [`playbook_folders_2027-01-01.xlsx`](playbook_folders_2027-01-01.xlsx)，不用跑程式。每一個 playbook 都有分類和連結。

| 分頁 | 內容 |
|---|---|
| 總數 | 官網和 GitHub 各有多少 |
| 分類 | 六大類各有多少，是不是生成式 AI |
| 官網 | 官網上的 playbook、等級、預估時間 |
| 資料夾 | GitHub 上的所有資料夾 |
| 主題 | 每個主題一列，包含建議開哪一個資料夾 |

想找生成式 AI 以外的教學：打開「主題」分頁，把 `GenAI` 欄篩選成「不是」。

## 2027-01-01 的結果

| | 數量 | 生成式 AI | 不是生成式 AI |
|---|---|---|---|
| 官網和 GitHub 都有 | 29 | 23 | 6 |
| 只在 GitHub | 43 | 27 | 16 |
| **合計** | **72** | **50** | **22** |

這 72 個 playbook 分成六類：

| 分類 | 官網 | GitHub | 其中不是生成式 AI |
|---|---|---|---|
| 跑模型與聊天 | 9 | 15 | 0 |
| AI agent 與寫程式 | 6 | 14 | 0 |
| 訓練與微調 | 5 | 11 | 1 |
| 圖片、影片、視覺 | 2 | 9 | 0 |
| 資料分析與科學計算 | 2 | 10 | 9 |
| 設定與連線 | 5 | 13 | 12 |

GitHub 上一共有 142 個資料夾，比 72 多很多，因為一個 playbook 常常有兩三個資料夾，另外還有 3 個測試頁。

> **小提醒：** 有 23 個主題，從 GitHub 主頁點進去只看得到說明文件，檔案放在另一個資料夾。Excel 的「建議開的資料夾」欄會告訴你該開哪一個。

## 自己重跑一次

NVIDIA 常常更新，重跑就會得到當天的清單。

**需要準備的東西**
- 能上網的電腦，**不需要 DGX Spark，也不需要 GPU**
- Python 3.9 以上；不需要 GitHub 帳號或金鑰

**步驟**
1. 下載 [`playbook_folders_summary.ipynb`](playbook_folders_summary.ipynb)，用 Jupyter 或 VS Code 打開
2. 執行全部（Run All）
3. 下載產生的 `playbook_folders_日期.xlsx` 和 `.csv`

**需要的時間：** 第一次大約 22 秒，之後大約 14 秒，看網路速度。

**預期執行結果：** 印出官網和 GitHub 的數量，並存成兩個檔案。你的數字可能和上面不一樣，這是正常的。

遇到問題，請看 notebook 最後面的「疑難排解」。

## 請注意

- 六大類和「是不是生成式 AI」是**我們自己判斷的**，不是 NVIDIA 的官方分類。NVIDIA 官網自己的分類有 8 種。
- notebook 只讀公開資料，不會下載或執行 playbook 裡的程式。
- 官網一改版，讀官網的步驟就可能失敗。
- 程式使用 Claude Code（Anthropic）協助撰寫。
- 這不是 NVIDIA 的官方專案。

發現分類有錯，或有新的 playbook，歡迎開 Issue 告訴我。

## 授權

程式碼以 [MIT 授權](LICENSE)釋出，歡迎自由使用與修改。

playbook 的標題和簡介是 NVIDIA 的原文，不在 MIT 授權範圍內。來源：[NVIDIA/dgx-spark-playbooks](https://github.com/NVIDIA/dgx-spark-playbooks)、[build.nvidia.com/spark](https://build.nvidia.com/spark)。

---

作者：電腦玩咖（it4fun）
