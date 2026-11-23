# Payment Account 第二期：未認領入帳 `UNCLAIM` 與收回借款 `LOAN IN`（RD 開發 Spec）

- 對象系統：GCP Agent BO
- 位置：`3.11 Payment Account Transactions`
- 前提：第一期 Payment Account 管理（Redmine #25258，Spec v0.35）。本文引用的第一期 Spec 章節是 `2`、`4`、`4.1`、`4.2`、`11.4`、`11.7`、`12`、`12.4`、`12.2`、`13.1`、`13.4`、`14`
- 版本：v0.2（2026-11-23）

---

## 1. 背景與範圍

客戶依銀行對帳單記帳。玩家把錢轉進 BANK-OFFLINE 帳號、卻沒有提交存款單時，銀行已經入帳，系統裡找不到對應的存款單。這筆錢稱為未認領入帳。另外，第一期用 `External Transfer` 借出去的錢收回時，系統沒有對應的交易類型。

本次做六件事：

1. `3.11` 新增按鈕 `Unclaimed Deposit`，用來登記未認領入帳。
2. 新增交易類型 `UNCLAIM`，增加餘額。
3. `3.11` 新增按鈕 `Loan In`，用來登記從系統外收回的借款。
4. 新增交易類型 `LOAN IN`，增加餘額。
5. `3.11` 的 `Type` 篩選、列表、`Export CSV` 支援 `UNCLAIM` 與 `LOAN IN`。
6. `Summary by Account` 的 `Adjust In` 欄改成同時加總 `UNCLAIM`，並新增 `Loan In` 欄。

系統不把 `UNCLAIM` 與存款單關聯。系統不記錄認領狀態。認領時的沖銷由財務手動建單（第 4 節）。

---

## 2. 名詞

| 名詞 | 意思 |
|---|---|
| 未認領入帳 | 銀行已經入帳、但系統裡找不到對應存款單的錢 |
| `UNCLAIM` | 登記未認領入帳時產生的交易類型，增加餘額 |
| 收回借款 | 從系統外轉回 BANK-OFFLINE 帳號的借款 |
| `LOAN IN` | 登記收回借款時產生的交易類型，增加餘額 |
| 沖銷 | 存款單核准後，財務用 `Adjust Balance` 的 `Decrease` 扣掉先前登記的 `UNCLAIM` 金額 |

其他名詞（BANK-OFFLINE 帳號、帳號標示、餘額、手動單）與第一期 Spec 第 2 節相同。交易紀錄的欄位見第一期 Spec 11.4。

---

## 3. `Unclaimed Deposit` 手動單

### 3.1 按鈕

- 位置：`3.11` 篩選區下方，`Adjust Balance` 之後。按鈕順序由左到右是 `Internal Transfer`、`External Transfer`、`Loan In`、`Adjust Balance`、`Unclaimed Deposit`，最右邊 `Export CSV`。
- 按鈕沿用第一期 13.1 的 `Adjust Balance` 權限節點，不新增節點。
- Admin BO 的 `Payment Account Transactions` 是 `Enable`，而且登入者有 `VIEW` 與 `Adjust Balance` 兩個節點時，前端顯示這個按鈕。
- 上一條任一項不成立時，前端不顯示這個按鈕。
- 按下後開啟表單，標題 `Unclaimed Deposit`。

### 3.2 表單欄位

| 欄位 | 必填 | 規則 |
|---|---|---|
| `Payment Account` | 是 | 下拉選單，操作方式與第一期 12 節的共同規則相同。選項包含 `INACTIVE` 的帳號。選項不依 `Allow Withdraw` 篩選 |
| `Amount` | 是 | `DECIMAL(18,2)`，大於 0，最多兩位小數 |
| `Remark` | 是 | 最長 200 字。輸入框最多輸入 200 字，超過的字無法輸入 |

表單下方有 `Cancel` 與 `Submit` 兩個按鈕，行為與 `Adjust Balance` 相同。

### 3.3 建單規則

第一期 12 節「三種手動單的共同規則」全部適用於 `Unclaimed Deposit`。下列規則是本單特有的：

- 建單成功後，系統產生一筆 `UNCLAIM` 交易紀錄。
- 建單成功後，帳號餘額增加 `Amount`。
- 單號前綴是 `UC`。單號就是這筆交易紀錄的 `Reference No`。
- `UNCLAIM` 不計入 `Today Deposit Amount`。
- `UNCLAIM` 不計入 `Today Withdraw Amount`。
- 帳號的 `Today Deposit Amount` 已達 `Threshold` 時，後端照常建單。
- 帳號的 `Today Withdraw Amount` 已達 `Withdraw Threshold` 時，後端照常建單。
- 帳號是 `Allow Withdraw = No` 時，後端照常建單。
- 帳號是 `INACTIVE` 時，後端照常建單。
- `Amount` 最多兩位小數而且大於 `9999999999999999.99` 時，後端回 `409 AMOUNT_LIMIT_EXCEEDED`，不建單（第一期 4.2）。
- 建單會讓帳號餘額大於 `9999999999999999.99` 時，後端回 `409 AMOUNT_LIMIT_EXCEEDED`，不建單。
- 建單成功後，前端關閉表單。
- 建單成功後，前端重新載入列表。
- 建單成功後，前端顯示 `Created {單號}`。

### 3.4 錯誤碼

錯誤碼沿用第一期 12.4，不新增。適用的項目：

| 情況 | 回應 | 前端顯示 |
|---|---|---|
| 沒有 `VIEW` 或 `Adjust Balance` 權限、Admin BO 設定是 `Deny`，含表單開啟之後才變更 | `403` | 依既有的無權限處理，不建單 |
| 沒選帳號 | `400 PAYMENT_ACCOUNT_REQUIRED` | `Please select a payment account.` |
| 金額不是大於 0、或超過兩位小數 | `400 AMOUNT_INVALID` | `Amount must be greater than 0, with up to 2 decimal places.` |
| `Remark` 沒填 | `400 REMARK_REQUIRED` | `Remark is required.` |
| 帳號不存在、已刪除、不屬於登入者所屬代理，或不是 BANK-OFFLINE 帳號 | `409 PAYMENT_ACCOUNT_UNAVAILABLE` | `The selected payment account is no longer available. Please select another one.` |
| `Amount` 最多兩位小數而且大於 `9999999999999999.99`，或建單會讓餘額大於 `9999999999999999.99` | `409 AMOUNT_LIMIT_EXCEEDED` | `The amount exceeds the maximum value allowed for this account.` |

前端＋後端都要擋上表的 `400` 項目。

---

## 4. 認領、沒人認領與建錯

系統不自動沖銷 `UNCLAIM`。下列四種情況，財務都用 `Adjust Balance` 的 `Decrease` 處理：

| 情況 | 財務的操作 | `Remark` 要寫的內容 |
|---|---|---|
| 玩家提交存款單，存款單已核准 | 建一筆 `Decrease`，金額等於 `UNCLAIM` 的金額 | `UNCLAIM` 的單號與存款單號 |
| 錢退給玩家 | 建一筆 `Decrease`，金額等於 `UNCLAIM` 的金額 | `UNCLAIM` 的單號與原因 |
| 確定不會有人認領 | 建一筆 `Decrease`，金額等於 `UNCLAIM` 的金額 | `UNCLAIM` 的單號與原因 |
| `UNCLAIM` 建錯 | 建一筆 `Decrease`，金額等於建錯的金額 | `UNCLAIM` 的單號與「更正」 |

- 存款單核准後到財務沖銷之前，這筆錢在餘額裡算了兩次。系統不另外限制這段期間的轉出。
- 沖銷時餘額不足，後端依第一期 12.4 回 `409 PAYMENT_ACCOUNT_INSUFFICIENT_BALANCE`，不建單。財務等餘額足夠後再建。
- 存款單核准的流程、檢查與畫面都不變。存款單核准時，系統照第一期 4.1 產生 `DEPOSIT`。

---

## 5. `Loan In` 手動單

### 5.1 按鈕

- 位置：`3.11` 篩選區下方，`External Transfer` 之後。按鈕順序見 3.1。
- 按鈕沿用第一期 13.1 的 `External Transfer` 權限節點，不新增節點。
- Admin BO 的 `Payment Account Transactions` 是 `Enable`，而且登入者有 `VIEW` 與 `External Transfer` 兩個節點時，前端顯示這個按鈕。
- 上一條任一項不成立時，前端不顯示這個按鈕。
- 按下後開啟表單，標題 `Loan In`。

### 5.2 表單欄位

| 欄位 | 必填 | 規則 |
|---|---|---|
| `Payment Account` | 是 | 下拉選單，操作方式與第一期 12 節的共同規則相同。選項包含 `INACTIVE` 的帳號。選項不依 `Allow Withdraw` 篩選 |
| `Amount` | 是 | `DECIMAL(18,2)`，大於 0，最多兩位小數 |
| `Sender Bank` | 否 | 最長 64 字 |
| `Sender Account Name` | 否 | 最長 64 字。AES-256 欄位加密 |
| `Sender Account No` | 否 | 最長 32 字。AES-256 欄位加密 |
| `Tx ID` | 否 | 銀行交易序號，最長 64 字 |
| `Remark` | 是 | 最長 200 字。輸入框最多輸入 200 字，超過的字無法輸入 |

表單下方有 `Cancel` 與 `Submit` 兩個按鈕，行為與 `External Transfer`（第一期 12.2）相同。

### 5.3 建單規則

第一期 12 節「三種手動單的共同規則」全部適用於 `Loan In`。下列規則是本單特有的：

- 建單成功後，系統產生一筆 `LOAN IN` 交易紀錄。
- 建單成功後，帳號餘額增加 `Amount`。
- 單號前綴是 `LI`。單號就是這筆交易紀錄的 `Reference No`。
- `LOAN IN` 不計入 `Today Deposit Amount`。
- `LOAN IN` 不計入 `Today Withdraw Amount`。
- 帳號的 `Today Deposit Amount` 已達 `Threshold` 時，後端照常建單。
- 帳號的 `Today Withdraw Amount` 已達 `Withdraw Threshold` 時，後端照常建單。
- 帳號是 `Allow Withdraw = No` 時，後端照常建單。
- 帳號是 `INACTIVE` 時，後端照常建單。
- `Amount` 最多兩位小數而且大於 `9999999999999999.99` 時，後端回 `409 AMOUNT_LIMIT_EXCEEDED`，不建單（第一期 4.2）。
- 建單會讓帳號餘額大於 `9999999999999999.99` 時，後端回 `409 AMOUNT_LIMIT_EXCEEDED`，不建單。
- 建單成功後，前端關閉表單。
- 建單成功後，前端重新載入列表。
- 建單成功後，前端顯示 `Created {單號}`。
- `LOAN IN` 建錯時，財務用 `Adjust Balance` 的 `Decrease` 扣掉同樣的金額，`Remark` 寫 `LOAN IN` 的單號與「更正」。

### 5.4 錯誤碼

錯誤碼沿用第一期 12.4，不新增。適用的項目與 3.4 相同，只有權限那一列不同：

| 情況 | 回應 | 前端顯示 |
|---|---|---|
| 沒有 `VIEW` 或 `External Transfer` 權限、Admin BO 設定是 `Deny`，含表單開啟之後才變更 | `403` | 依既有的無權限處理，不建單 |

前端＋後端都要擋 3.4 的 `400` 項目。

---

## 6. `3.11` 的改動

### 6.1 交易類型

第一期第 4 節的交易類型表增加兩列。交易類型共 9 種。

| 交易類型 | 對餘額 | 何時產生 |
|---|---|---|
| `UNCLAIM` | 增加 | 建立 `Unclaimed Deposit` 手動單 |
| `LOAN IN` | 增加 | 建立 `Loan In` 手動單 |

### 6.2 `Type` 篩選

選項依序為：`DEPOSIT`、`WITHDRAW`、`INTERNAL OUT`、`INTERNAL IN`、`LOAN OUT`、`LOAN IN`、`ADJUST IN`、`ADJUST OUT`、`UNCLAIM`。預設 `Type: All`。

### 6.3 `Transactions` 列表與 `Export CSV`

- `Type` 欄顯示 `UNCLAIM`。
- `Amount` 欄：`UNCLAIM` 是增加餘額的類型，畫面上前面加 `+`。
- `Export CSV` 的 `Amount`：`UNCLAIM` 不加符號。
- `Details(Remark)` 欄：`UNCLAIM` 列原樣顯示 `Remark`。
- `UNCLAIM` 的 `Player` 為空。
- `UNCLAIM` 的 `Counterparty` 為空。
- `Updated By` 欄：建單人。
- `Completed Time` 欄：建單成功的時間。
- `Total In` 含 `UNCLAIM` 的金額。
- `Type` 欄顯示 `LOAN IN`。
- `Amount` 欄：`LOAN IN` 是增加餘額的類型，畫面上前面加 `+`。
- `Export CSV` 的 `Amount`：`LOAN IN` 不加符號。
- `LOAN IN` 的 `Counterparty` 是 `Sender Bank`、`Sender Account Name`、`Sender Account No`，以 ` / ` 相連，沒填的省略。
- `Details(Remark)` 欄：`LOAN IN` 列的 `Counterparty` 有值時，顯示 `From: {Counterparty}` 與 `Remark`，以「·」分隔。
- `Details(Remark)` 欄：`LOAN IN` 列的 `Counterparty` 為空時，只顯示 `Remark`。
- `LOAN IN` 的 `Player` 為空。
- `Total In` 含 `LOAN IN` 的金額。
- `Export CSV` 的欄位與順序不變，共 16 欄。

### 6.4 `Summary by Account`

| 欄位序 | 欄名 | 內容 |
|---|---|---|
| 13 | `Loan In`（新增） | `LOAN IN` 的金額合計 |
| 14 | `Adjust In (incl. Unclaim)` | `ADJUST IN` 與 `UNCLAIM` 的金額合計 |
| 15 | `Adjust Out` | 內容不變，欄位序由 14 改為 15 |

- 第 8 到 15 欄是多筆金額的加總，可能超過單筆上限。後端完整表示，不截斷（第一期 11.7、4.2）。
- 第 1 到 12 欄的欄名、內容與欄位序不變。
- 表格共 15 欄。
- `Total` 列的第 13 欄是全部列第 13 欄的加總。
- `Total` 列的第 14 欄是全部列第 14 欄的加總。
- `Total` 列的第 15 欄是全部列第 15 欄的加總。
- `Export CSV` 共 15 欄，欄名與順序同畫面。
- `Columns Settings` 列出 `Loan In`。`Loan In` 預設顯示，預設位置在 `Loan Out` 之後。

### 6.5 摘要卡

摘要卡的計算方式不變。

- `UNCLAIM` 改變 `Balance`。
- `UNCLAIM` 改變 `Total Balance`。
- `UNCLAIM` 不改變 `Today Deposit`。
- `UNCLAIM` 不改變 `Today Withdraw`。
- `LOAN IN` 改變 `Balance`。
- `LOAN IN` 改變 `Total Balance`。
- `LOAN IN` 不改變 `Today Deposit`。
- `LOAN IN` 不改變 `Today Withdraw`。

---

## 7. 介面需要的欄位

路徑與命名依第一期 14 節的慣例決定。金額一律以字串傳遞十進位數值，不用浮點數。

**建立 `Unclaimed Deposit`**（新增）

- 權限：`3.11` 的 `VIEW` 與 `Adjust Balance` 兩個節點。
- Admin BO 的 `Payment Account Transactions` 是 `Deny` 時，後端回 `403`（第一期 13.4）。
- 請求：帳號 ID、`amount`、`remark`；標頭帶 `Idempotency-Key`。
- 回應：手動單的單號。

**建立 `Loan In`**（新增）

- 權限：`3.11` 的 `VIEW` 與 `External Transfer` 兩個節點。
- Admin BO 的 `Payment Account Transactions` 是 `Deny` 時，後端回 `403`（第一期 13.4）。
- 請求：帳號 ID、`amount`、`senderBank`、`senderAccountName`、`senderAccountNo`、`txId`、`remark`；標頭帶 `Idempotency-Key`。
- 回應：手動單的單號。

**`3.11` 交易紀錄列表與匯出**（第一期既有）

- `type` 條件增加 `UNCLAIM` 與 `LOAN IN`。
- 回應的 `type` 可能是 `UNCLAIM` 或 `LOAN IN`。

**`3.11` 每帳號合計與匯出**（第一期既有）

- 新增第 13 欄 `Loan In` 的值。
- 第 14 欄的值改為 `ADJUST IN` 與 `UNCLAIM` 的合計。
- 欄位名稱依既有慣例決定。

---

## 8. 範圍外

- `UNCLAIM` 的認領狀態、已認領標記、與存款單的關聯。
- 存款單核准時自動沖銷 `UNCLAIM`。
- 作廢 `UNCLAIM` 或 `LOAN IN`。
- `LOAN IN` 與 `LOAN OUT` 的關聯、借款餘額的追蹤。
- 狀態篩選；`Summary by Account` 獨立的 `Unclaim` 欄。
- 新的權限節點；Admin BO 的新設定。
- `3.1 Deposit List`、`3.2 Withdraw List`、`3.7 Payment Account` 的畫面與流程。

---

## 9. 流程圖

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

`Loan In` 的流程是單一步驟：通過 5.3 的檢查就產生 `LOAN IN`，沒有後續狀態，不另畫流程圖。

本需求不新增狀態，沒有狀態轉換表。
