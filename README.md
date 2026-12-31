# 考卷批改

拍下考卷，AI 讀出是非題與選擇題的手寫答案，自動計分並列出錯誤題號。

網址：https://kftseng2oo1.github.io/exam/

- 計分：答對題數 × 每題分數（預設 1.5），是非與選擇加總後無條件進入
- 標準答案在 App 的「標準答案」頁設定，只存在使用者的裝置。**這是公開 repo，請勿把答案或學生資料放進來**
- 辨識經由 arcar Worker 的 `/v1/messages`，模型 `claude-sonnet-5-5`
- 成績存 localStorage，照片存 IndexedDB；可匯出 CSV
