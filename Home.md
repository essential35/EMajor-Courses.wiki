# Kindle 借閱系統
## Google form design

## operating program of Google sheet 
### sheet 1
1. 借閱：
   借閱日期，姓名，到期日（by 借閱日期+14）（寄email通知到期日）
2. 續借：
   借閱日期，姓名，到期日（by 前一個到期日+14）
   p.s. 禁止久借未還的人續借，need 設定續借次數
### sheet 2
3. 排隊：
   姓名，預約日期（排順序）（email通知來領取）
   p.s. 設計：
             * 領取後，自動將其更新至借閱行列
             * 取消預約，自動從列表中刪除or直接跳過
