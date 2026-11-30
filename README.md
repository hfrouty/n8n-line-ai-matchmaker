# n8n-line-ai-matchmaker
A LINE AI matchmaking prototype built with n8n and JavaScript, matching users based on shared interests, location, and age.

## LINE AI 愛情與學習夥伴配對小精靈

這是用 n8n 和 JavaScript 做的 LINE 配對作品。使用者同意報名後，流程會記錄配對資料，依共同興趣、同城和年齡差距評分。找到合適對象時，由 OpenAI 生成介紹，透過 LINE 回覆。

- **手動展示**可以輸入兩組測試資料，查看分數和推薦結果。這條分支可以直接在 n8n 執行。
- **LINE 互動**支援 `同意報名|暱稱|年齡|城市|興趣1,興趣2`、`開始配對` 與 `破冰|聊天情境`。流程會區分尚無合適對象、找到配對及報名完成等結果。

## 匯入與展示

1. 下載 [n8n 工作流程 JSON](./n8n-line-love-match-github-safe.json)，在 n8n 編輯器的工作流程選單選擇 **Import from File**。
2. 在「輸入兩人的資料」放入兩組測試資料，再從手動觸發節點執行流程，查看評分和結果分支。

## LINE 串接設定

1. 在同一個 n8n 專案建立 Data Table，新增字串欄位 `lineUserId`、`nickname`、`city`、`interests`，數值欄位 `age`，以及布林欄位 `optIn`。兩個資料表節點選取同一張表。
2. 在 `Message a model` 選擇 OpenAI 憑證。在 `LINE Reply 回傳手機` 選擇 HTTP Header Auth 憑證，將 `Authorization` 的值設為 `Bearer <LINE Channel Access Token>`。把金鑰放在 n8n 的 Credentials。
3. 對外開放前，依 [LINE Webhook 簽章文件](https://developers.line.biz/en/docs/messaging-api/verify-webhook-signature/) 加上簽章驗證。啟用後，將流程的 Production URL 填入 LINE Developers，使用測試帳號走過報名、配對與回覆。

GitHub 版預設停用，匯入後需重新選擇資料表和憑證。這份作品以手動分支展示流程，LINE 串接需在你的 n8n 環境驗證。
