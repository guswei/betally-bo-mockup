# PRD：Payment Account 第二期：未認領入帳 UNCLAIM 與收回借款 LOAN IN

**版本**：v1.1（2026-11-23）　**類型**：功能變更　**負責**：PM／RD
**Mockup**：[Agent BO 3.11](https://guswei.github.io/betally-bo-mockup/payment-account-unclaim/payment_account_unclaim_mockup.html)、[操作示範影片](https://guswei.github.io/betally-bo-mockup/payment-account-unclaim/payment_account_unclaim_demo.mp4)。mockup 可切換「顯示 RD 註記」與 `3.11` 的權限節點
**相關**：第一期 Redmine #25258（Spec v0.35、PRD v1.13）；本案 Spec `payment_account_unclaim_spec.md`

## 1. 需求背景

客戶依銀行對帳單記帳。玩家把錢轉進 BANK-OFFLINE 帳號、卻沒有提交存款單時，銀行已經入帳，系統裡找不到對應的存款單。客戶的 Excel 把這種錢記在 `UNCLAIM` 欄。

第一期沒有對應的交易類型。財務只能用 `Adjust Balance` 的 `Increase` 登記，再把原因寫在 `Remark`。這樣在 `3.11` 無法單獨篩出未認領入帳，`Summary by Account` 也看不出哪些調整是未認領入帳。

本案在 `3.11` 新增 `Unclaimed Deposit` 手動單與交易類型 `UNCLAIM`。系統不把 `UNCLAIM` 與存款單關聯。系統不記錄認領狀態。認領時由財務手動沖銷。

第一期用 `External Transfer` 借出去的錢，產生 `LOAN OUT`。錢收回時沒有對應的交易類型，財務只能用 `Adjust Balance` 的 `Increase` 登記。本案在 `3.11` 另外新增 `Loan In` 手動單與交易類型 `LOAN IN`。

### 成功指標

N/A —— 本案新增兩種登記方式，沒有系統可以量測的改善指標。帳號餘額與銀行對帳單是否一致，取決於財務登記與沖銷的時機。

## 2. 核心功能變更

| # | 變更 (FR) | 說明 |
|---|---|---|
| FR-1 | `Unclaimed Deposit` 手動單 | `3.11` 在 `Adjust Balance` 之後新增按鈕 `Unclaimed Deposit`。表單有 `Payment Account`、`Amount`、`Remark` 三個欄位 |
| FR-2 | 交易類型 `UNCLAIM` | 建單成功後產生一筆 `UNCLAIM`。建單成功後帳號餘額增加。單號前綴 `UC` |
| FR-3 | 不計入今日累計 | `UNCLAIM` 不計入 `Today Deposit Amount` 與 `Today Withdraw Amount`。建單不受存款門檻、出款門檻與 `Allow Withdraw` 限制 |
| FR-4 | 權限 | 沿用 `3.11 › Adjust Balance` 權限節點，不新增節點 |
| FR-5 | `3.11` 篩選與列表 | `Type` 篩選增加 `UNCLAIM`。列表、`Total In`、`Export CSV` 支援 `UNCLAIM` |
| FR-6 | `Summary by Account` | 第 14 欄改名 `Adjust In (incl. Unclaim)`，值是 `ADJUST IN` 與 `UNCLAIM` 的金額合計 |
| FR-7 | 認領與結案 | 系統不自動沖銷。存款單核准、退款或建錯時，財務用 `Adjust Balance` 的 `Decrease` 扣掉同樣的金額 |
| FR-8 | `Loan In` 手動單 | `3.11` 在 `External Transfer` 之後新增按鈕 `Loan In`。表單有 `Payment Account`、`Amount`、`Sender Bank`、`Sender Account Name`、`Sender Account No`、`Tx ID`、`Remark`。建單成功後產生一筆 `LOAN IN`。建單成功後帳號餘額增加。單號前綴 `LI` |
| FR-9 | `LOAN IN` 不計入今日累計 | `LOAN IN` 不計入 `Today Deposit Amount` 與 `Today Withdraw Amount`。建單不受存款門檻、出款門檻、`Allow Withdraw` 與 `INACTIVE` 限制 |
| FR-10 | `Loan In` 權限 | 沿用 `3.11 › External Transfer` 權限節點，不新增節點 |
| FR-11 | `LOAN IN` 篩選、列表與合計 | `Type` 篩選在 `LOAN OUT` 之後增加 `LOAN IN`。列表、`Total In`、`Export CSV` 支援 `LOAN IN`。`Summary by Account` 在 `Loan Out` 之後新增第 13 欄 `Loan In`，表格共 15 欄 |

範圍：`3.11 Payment Account Transactions`。OUT：`UNCLAIM` 的認領狀態與存款單關聯、自動沖銷、作廢、`LOAN IN` 與 `LOAN OUT` 的關聯、借款餘額追蹤、狀態篩選、獨立的 `Unclaim` 欄、新的權限節點、Admin BO 新設定、`3.1`／`3.2`／`3.7` 的畫面與流程。

## 3. 介面設計

Mockup：`payment_account_unclaim_mockup.html`。重點：

- `3.11` 按鈕列由左到右是 `Internal Transfer`、`External Transfer`、`Loan In`、`Adjust Balance`、`Unclaimed Deposit`，最右邊 `Export CSV`。
- Admin BO 的 `Payment Account Transactions` 是 `Enable`，而且登入者有 `3.11 › VIEW` 與 `Adjust Balance` 時，前端顯示 `Unclaimed Deposit`。任一項不成立時，前端不顯示。
- 表單標題 `Unclaimed Deposit`，下方有 `Cancel` 與 `Submit`。建單成功後，前端關閉表單。建單成功後，前端重新載入列表。建單成功後，前端顯示 `Created {單號}`。
- `Type` 篩選選項依序為 `DEPOSIT`、`WITHDRAW`、`INTERNAL OUT`、`INTERNAL IN`、`LOAN OUT`、`LOAN IN`、`ADJUST IN`、`ADJUST OUT`、`UNCLAIM`。
- 列表的 `UNCLAIM` 列：`Amount` 前面加 `+`；`Details(Remark)` 只顯示 `Remark`。
- Admin BO 的 `Payment Account Transactions` 是 `Enable`，而且登入者有 `3.11 › VIEW` 與 `External Transfer` 時，前端顯示 `Loan In`。任一項不成立時，前端不顯示。
- 列表的 `LOAN IN` 列：`Amount` 前面加 `+`。`Counterparty` 有值時，`Details(Remark)` 顯示 `From: {Counterparty}` 與 `Remark`，以「·」分隔。`Counterparty` 為空時，`Details(Remark)` 只顯示 `Remark`。

**BO 欄位表**（`Unclaimed Deposit`）：

| 欄位 | 型別/精度 | 必填 | 說明 / enum / 邊界 |
|---|---|---|---|
| `Payment Account` | 帳號 ID | 是 | 下拉選單，選項是登入者所屬代理、未刪除的 BANK-OFFLINE 帳號，含 `INACTIVE`，不看 `Allow Withdraw`。前端＋後端都要擋 |
| `Amount` | `DECIMAL(18,2)` | 是 | 大於 0，最多兩位小數，前端＋後端都要擋。`Amount` 大於 `9999999999999999.99`，或建單後餘額大於 `9999999999999999.99` 時，後端回 `409 AMOUNT_LIMIT_EXCEEDED` |
| `Remark` | `VARCHAR(200)` | 是 | 最長 200 字。輸入框最多輸入 200 字。前端＋後端都要擋必填 |

**BO 欄位表**（`Loan In`）：

| 欄位 | 型別/精度 | 必填 | 說明 / enum / 邊界 |
|---|---|---|---|
| `Payment Account` | 帳號 ID | 是 | 選項與 `Unclaimed Deposit` 相同。前端＋後端都要擋 |
| `Amount` | `DECIMAL(18,2)` | 是 | 規則與 `Unclaimed Deposit` 相同 |
| `Sender Bank` | `VARCHAR(64)` | 否 | 最長 64 字 |
| `Sender Account Name` | `VARCHAR(64)` | 否 | 最長 64 字。AES-256 欄位加密 |
| `Sender Account No` | `VARCHAR(32)` | 否 | 最長 32 字。AES-256 欄位加密 |
| `Tx ID` | `VARCHAR(64)` | 否 | 銀行交易序號，最長 64 字 |
| `Remark` | `VARCHAR(200)` | 是 | 最長 200 字。前端＋後端都要擋必填 |

## 4. 資料模型

| Table | 欄位 | 型別 | 約束 |
|---|---|---|---|
| 第一期的交易紀錄表 | `type` | enum | 增加值 `UNCLAIM`、`LOAN IN`，共 9 個值 |
| 第一期的手動單 | 單號 | `VARCHAR` | 前綴增加 `UC`、`LI`，全系統不重複 |

沒有新增資料表或欄位。金額沿用 `DECIMAL(18,2)`。

## 5. 流程圖

![](https://guswei.github.io/betally-bo-mockup/payment-account-unclaim/diagrams/payment_account_unclaim_flow.png)

```mermaid
flowchart TD
    A[財務在 3.11 按 Unclaimed Deposit] --> B[選帳號、填 Amount、Remark]
    B --> C{後端檢查<br/>權限、帳號、金額、Remark、上限}
    C -- 不通過 --> E[回錯誤碼<br/>不建單]
    C -- 通過 --> D[產生 UNCLAIM<br/>餘額增加<br/>不計入今日累計]
    D --> F{之後的情況}
    F -- 存款單核准 --> G[系統產生 DEPOSIT<br/>餘額增加]
    G --> H[財務建 Adjust Balance Decrease<br/>Remark 寫 UC 單號與存款單號]
    F -- 退款或確定無人認領 --> I[財務建 Adjust Balance Decrease<br/>Remark 寫 UC 單號與原因]
    F -- UNCLAIM 建錯 --> M[財務建 Adjust Balance Decrease<br/>Remark 寫 UC 單號與「更正」]
    H --> K{餘額大於等於<br/>Decrease 金額}
    I --> K
    M --> K
    K -- 否 --> L[409 PAYMENT_ACCOUNT_INSUFFICIENT_BALANCE<br/>不建單, 等餘額足夠後再建]
    K -- 是 --> J[產生 ADJUST OUT<br/>沖銷完成]
    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef decision fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef fail fill:#fdecea,stroke:#c0392b,color:#7f1d1d
    classDef ok fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A,B,D,G,H,I,M step
    class C,F,K decision
    class E,L fail
    class J ok
```

`Loan In` 的流程是單一步驟：通過權限、帳號、金額、`Remark`、上限檢查就產生 `LOAN IN`，不另畫流程圖。

## 6. 選單位置

沿用現有，無新增選單。

| 選單路徑 | 角色 / 權限 | 說明 |
|---|---|---|
| `3. Payment Management › 3.11 Payment Account Transactions` | `3.11 › VIEW` 與 `3.11 › Adjust Balance` | 兩個節點都有時，可以建立 `Unclaimed Deposit`。 |
| `3. Payment Management › 3.11 Payment Account Transactions` | `3.11 › VIEW` 與 `3.11 › External Transfer` | 兩個節點都有時，可以建立 `Loan In`。Admin BO 的 `Payment Account Transactions` 是 `Deny` 時，所有 Agent 層級都看不到這一頁（第一期 13.4） |

## 7. 驗收標準（AC）

**建單 AC 的共同前提**（適用 AC-06 到 AC-11、AC-13 到 AC-23，成功與負向都適用）：Admin BO 的 `Payment Account Transactions` 是 `Enable`；登入者有 `3.11 › VIEW` 與 `Adjust Balance`；帳號是登入者所屬代理、未刪除的 BANK-OFFLINE 帳號；`Amount` 大於 0、最多兩位小數、不大於 `9999999999999999.99`；`Remark` 有填；建單後餘額不大於 `9999999999999999.99`。每條 AC 只改它要測的那一個條件，其他條件照共同前提。

| AC-ID | 對應 FR | 驗收條件 |
|---|---|---|
| AC-01 | FR-1、FR-4 | Admin BO 的 `Payment Account Transactions` 是 `Enable`，而且登入者有 `3.11 › VIEW` 與 `Adjust Balance` 時，`3.11` 在 `Adjust Balance` 之後顯示 `Unclaimed Deposit` |
| AC-02（負向） | FR-4 | 登入者沒有 `Adjust Balance` 時，前端不顯示 `Unclaimed Deposit` |
| AC-03（負向） | FR-4 | 登入者沒有 `VIEW` 卻呼叫建單 API 時，後端回 `403`，不產生交易紀錄 |
| AC-04（負向） | FR-4 | 登入者沒有 `Adjust Balance` 卻呼叫建單 API 時，後端回 `403`，不產生交易紀錄 |
| AC-05（負向） | FR-4 | Admin BO 的 `Payment Account Transactions` 是 `Deny` 時，建單 API 回 `403`，不產生交易紀錄 |
| AC-06 | FR-1、FR-2 | `Amount` 填 `1234.50` 送出時，系統產生一筆 `UNCLAIM`。這筆的 `Amount` 是 `1234.50` |
| AC-07 | FR-2 | `Amount` 為 `1234.50` 的 `UNCLAIM` 建單成功後，帳號餘額增加 `1234.50` |
| AC-08 | FR-1 | 建單成功後，前端顯示 `Created {單號}` |
| AC-09 | FR-2 | 建單成功後，`Reference No` 以 `UC` 開頭 |
| AC-10 | FR-2 | `UNCLAIM` 的 `Balance Before` 等於建單前的餘額 |
| AC-11 | FR-2 | `UNCLAIM` 的 `Balance After` 等於 `Balance Before` 加 `Amount` |
| AC-12 | FR-1 | 登入者可以開啟 `Unclaimed Deposit` 表單，而且登入者所屬代理有一個未刪除、`INACTIVE` 的 BANK-OFFLINE 帳號時，`Payment Account` 選項列出這個帳號 |
| AC-13 | FR-1 | 帳號是 `INACTIVE` 時，建單成功 |
| AC-14 | FR-3 | 建單成功後，帳號的 `Today Deposit Amount` 不變 |
| AC-15 | FR-3 | 建單成功後，帳號的 `Today Withdraw Amount` 不變 |
| AC-16 | FR-3 | 帳號的 `Today Deposit Amount` 已達 `Threshold` 時，建單成功 |
| AC-17 | FR-3 | 帳號是 `Allow Withdraw = No` 時，建單成功 |
| AC-18（負向） | FR-1 | 沒選帳號時，前端顯示 `Please select a payment account.`；後端回 `400 PAYMENT_ACCOUNT_REQUIRED`，不建單 |
| AC-19（負向） | FR-1 | `Amount` 留空、不是數字、是 `0`、負數或超過兩位小數時，前端顯示 `Amount must be greater than 0, with up to 2 decimal places.`；後端回 `400 AMOUNT_INVALID`，不建單 |
| AC-20（負向） | FR-1 | `Remark` 沒填時，前端顯示 `Remark is required.`；後端回 `400 REMARK_REQUIRED`，不建單 |
| AC-21（負向） | FR-1 | 帳號不存在、已刪除、不屬於登入者所屬代理或不是 BANK-OFFLINE 帳號時，後端回 `409 PAYMENT_ACCOUNT_UNAVAILABLE`，不建單 |
| AC-22（負向） | FR-2 | `Amount` 最多兩位小數而且大於 `9999999999999999.99` 時，後端回 `409 AMOUNT_LIMIT_EXCEEDED`。後端不建單。餘額不變 |
| AC-22b（負向） | FR-2 | 建單後餘額會大於 `9999999999999999.99` 時，後端回 `409 AMOUNT_LIMIT_EXCEEDED`。後端不建單。餘額不變 |
| AC-23（負向） | FR-2 | 一個可以成功建單的請求，用同一個 `Idempotency-Key` 送兩次時，只產生一筆 `UNCLAIM` |
| AC-23b（負向） | FR-2 | 上一條的兩次請求送完後，餘額只增加一次 |
| AC-24 | FR-5 | `Type` 選 `UNCLAIM` 後按 `Search`，列表只列出 `UNCLAIM` 的紀錄 |
| AC-25 | FR-5 | `UNCLAIM` 列的 `Amount` 前面有 `+` |
| AC-26 | FR-5 | `UNCLAIM` 列的 `Details(Remark)` 只顯示 `Remark` |
| AC-27 | FR-5 | `UNCLAIM` 列的 `Updated By` 是建單人 |
| AC-28 | FR-5 | 列表下方的 `Total In` 含 `UNCLAIM` 的金額 |
| AC-29 | FR-5 | `Transactions` 檢視的 `Export CSV` 仍是 16 欄 |
| AC-30 | FR-5 | `Transactions` 檢視的 `Export CSV` 裡，`UNCLAIM` 列的 `Amount` 沒有正負號 |
| AC-31 | FR-6 | `Summary by Account` 第 14 欄欄名是 `Adjust In (incl. Unclaim)` |
| AC-32 | FR-6 | `Summary by Account` 每一列第 14 欄的值，等於該帳號 `ADJUST IN` 與 `UNCLAIM` 的金額合計 |
| AC-33 | FR-6 | `Total` 列的第 14 欄等於全部列第 14 欄的加總 |
| AC-34 | FR-6 | `Summary by Account` 的 `Export CSV` 第 14 欄欄名是 `Adjust In (incl. Unclaim)` |
| AC-34b | FR-6 | `Summary by Account` 的 `Export CSV` 每一列第 14 欄的值與畫面相同 |
| AC-35 | FR-6 | `Summary by Account` 的 `Export CSV` 不含 `Total` 列 |
| AC-36 | FR-7 | 存款單核准時，系統照第一期產生 `DEPOSIT` |
| AC-36b | FR-7 | 存款單核准時，系統不改動 `UNCLAIM` 紀錄 |
| AC-37 | FR-7 | 財務建一筆合法的 `Adjust Balance` `Decrease`、金額等於 `UNCLAIM`、帳號餘額大於等於這個金額時，系統產生一筆 `ADJUST OUT` |
| AC-38 | FR-7 | 上一條的 `ADJUST OUT` 生效後，帳號餘額減少這個金額 |
| AC-39（負向） | FR-7 | 沖銷時帳號餘額小於 `Decrease` 的金額時，後端回 `409 PAYMENT_ACCOUNT_INSUFFICIENT_BALANCE`，不建單，餘額不變 |

**`Loan In` 建單 AC 的共同前提**（適用 AC-43 到 AC-57、AC-64 到 AC-72，成功與負向都適用）：Admin BO 的 `Payment Account Transactions` 是 `Enable`；登入者有 `3.11 › VIEW` 與 `External Transfer`；帳號是登入者所屬代理、未刪除的 BANK-OFFLINE 帳號；`Amount` 大於 0、最多兩位小數、不大於 `9999999999999999.99`；`Remark` 有填；建單後餘額不大於 `9999999999999999.99`。每條 AC 只改它要測的那一個條件，其他條件照共同前提。

| AC-ID | 對應 FR | 驗收條件 |
|---|---|---|
| AC-40 | FR-8、FR-10 | Admin BO 的 `Payment Account Transactions` 是 `Enable`，而且登入者有 `3.11 › VIEW` 與 `External Transfer` 時，`3.11` 在 `External Transfer` 之後顯示 `Loan In` |
| AC-41（負向） | FR-10 | 登入者沒有 `External Transfer` 時，前端不顯示 `Loan In` |
| AC-42（負向） | FR-10 | Admin BO 的 `Payment Account Transactions` 是 `Enable`、登入者有 `3.11 › VIEW` 與 `Adjust Balance`、沒有 `External Transfer`，卻呼叫 `Loan In` 建單 API 時，後端回 `403`，不產生交易紀錄 |
| AC-43 | FR-8 | `Amount` 填 `5000.00` 送出時，系統產生一筆 `LOAN IN`。這筆的 `Amount` 是 `5000.00` |
| AC-44 | FR-8 | `Amount` 為 `5000.00` 的 `LOAN IN` 建單成功後，帳號餘額增加 `5000.00` |
| AC-45 | FR-8 | 建單成功後，`Reference No` 以 `LI` 開頭 |
| AC-46 | FR-8 | `LOAN IN` 的 `Balance After` 等於 `Balance Before` 加 `Amount` |
| AC-47 | FR-8 | `Sender Bank` 填 `KBank`、`Sender Account Name` 填 `ABC Co`、`Sender Account No` 不填時，`LOAN IN` 的 `Counterparty` 是 `KBank / ABC Co` |
| AC-48 | FR-11 | 上一條的 `LOAN IN` 列，`Details(Remark)` 顯示 `From: KBank / ABC Co` 與 `Remark`，以「·」分隔 |
| AC-48b | FR-11 | `Sender Bank`、`Sender Account Name`、`Sender Account No` 都不填時，`LOAN IN` 列的 `Details(Remark)` 只顯示 `Remark` |
| AC-49 | FR-9 | 建單成功後，帳號的 `Today Deposit Amount` 不變 |
| AC-50 | FR-9 | 建單成功後，帳號的 `Today Withdraw Amount` 不變 |
| AC-51 | FR-9 | 帳號是 `INACTIVE` 時，建單成功 |
| AC-52 | FR-9 | 帳號是 `Allow Withdraw = No` 時，建單成功 |
| AC-53 | FR-9 | 帳號的 `Today Deposit Amount` 已達 `Threshold` 時，建單成功 |
| AC-54（負向） | FR-8 | `Remark` 沒填時，前端顯示 `Remark is required.`；後端回 `400 REMARK_REQUIRED`，不建單 |
| AC-55（負向） | FR-8 | `Amount` 留空、不是數字、是 `0`、負數或超過兩位小數時，前端顯示 `Amount must be greater than 0, with up to 2 decimal places.`；後端回 `400 AMOUNT_INVALID`，不建單 |
| AC-56（負向） | FR-8 | 建單後餘額會大於 `9999999999999999.99` 時，後端回 `409 AMOUNT_LIMIT_EXCEEDED`。後端不建單。餘額不變 |
| AC-57（負向） | FR-8 | 一個可以成功建單的請求，用同一個 `Idempotency-Key` 送兩次時，只產生一筆 `LOAN IN` |
| AC-58 | FR-11 | `Type` 選 `LOAN IN` 後按 `Search`，列表只列出 `LOAN IN` 的紀錄 |
| AC-59 | FR-11 | 列表下方的 `Total In` 含 `LOAN IN` 的金額 |
| AC-60 | FR-11 | `Transactions` 檢視的 `Export CSV` 裡，`LOAN IN` 列的 `Amount` 沒有正負號 |
| AC-61 | FR-11 | `Summary by Account` 第 13 欄欄名是 `Loan In`，表格共 15 欄 |
| AC-62 | FR-11 | `Summary by Account` 每一列第 13 欄的值，等於該帳號 `LOAN IN` 的金額合計 |
| AC-63 | FR-11 | `Summary by Account` 的 `Export CSV` 共 15 欄，第 13 欄欄名是 `Loan In` |
| AC-63b | FR-11 | `Summary by Account` 的 `Export CSV` 每一列第 13 欄的值與畫面相同 |
| AC-63c | FR-11 | `Total` 列的第 13 欄等於全部列第 13 欄的加總 |
| AC-64（負向） | FR-10 | 登入者沒有 `3.11 › VIEW` 卻呼叫 `Loan In` 建單 API 時，後端回 `403`，不產生交易紀錄 |
| AC-65（負向） | FR-10 | Admin BO 的 `Payment Account Transactions` 是 `Deny` 時，`Loan In` 建單 API 回 `403`，不產生交易紀錄 |
| AC-66（負向） | FR-8 | 沒選帳號時，前端顯示 `Please select a payment account.`；後端回 `400 PAYMENT_ACCOUNT_REQUIRED`，不建單 |
| AC-67（負向） | FR-8 | 帳號不存在、已刪除、不屬於登入者所屬代理或不是 BANK-OFFLINE 帳號時，後端回 `409 PAYMENT_ACCOUNT_UNAVAILABLE`，不建單 |
| AC-68（負向） | FR-8 | `Amount` 最多兩位小數而且大於 `9999999999999999.99` 時，後端回 `409 AMOUNT_LIMIT_EXCEEDED`。後端不建單。餘額不變 |
| AC-69（負向） | FR-8 | AC-57 的兩次請求送完後，餘額只增加一次 |
| AC-70 | FR-9 | 帳號的 `Today Withdraw Amount` 已達 `Withdraw Threshold` 時，建單成功 |
| AC-71（負向） | FR-10 | 登入者有權限時開啟 `Loan In` 表單、填入合法資料。送出前登入者的 `External Transfer` 被撤銷時，後端回 `403`，不產生交易紀錄，餘額不變 |
| AC-72（負向） | FR-10 | 登入者有權限時開啟 `Loan In` 表單、填入合法資料。送出前 Admin BO 的 `Payment Account Transactions` 改成 `Deny` 時，後端回 `403`，不產生交易紀錄，餘額不變 |

## 8. 非功能需求（NFR）

| NFR-ID | 類別 | 需求 |
|---|---|---|
| NFR-REL | 可靠性 | 交易紀錄與餘額變動同時生效或同時不生效。建單請求帶 `Idempotency-Key`。同一個 `Idempotency-Key` 重送時，後端不重複產生紀錄。第一期的七種交易類型、三種手動單與存款核准流程的行為不變。`LOAN OUT` 的行為不變 |
| NFR-DATA | 金額/資料精度 | `Amount`、`Balance Before`、`Balance After` 一律 `DECIMAL(18,2)`，不用 float。`Summary by Account` 第 8 到 15 欄是多筆 `DECIMAL(18,2)` 金額的加總，各帳號列與 `Total` 列都可能超過單筆上限。`Total In`、`Total Out` 與摘要卡總覽也可能超過單筆上限。後端完整表示這些合計，不截斷，不用 float（第一期 4.2）。API 的金額以字串傳遞十進位數值 |

## 9. 假設與限制（ASM / CST）

| ID | 內容 |
|---|---|
| ASM-1 | 第一期 #25258 已上線。本案的章節號、錯誤碼與 API 慣例都以第一期 Spec v0.35 為基礎 |
| ASM-2 | 客戶要的「標成已認領」不在本案範圍，PM 另外向客戶說明 |
| CST-1 | 存款單核准到財務沖銷之間，這筆錢在餘額裡算了兩次。系統不限制這段期間的轉出 |
| CST-2 | 不改 `3.1 Deposit List` 的核准流程，不改 `Today Deposit Amount` 的計算 |
| CST-3 | 系統不把 `LOAN IN` 與 `LOAN OUT` 關聯，也不計算尚未收回的借款 |
