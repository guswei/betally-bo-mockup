# PRD：Payment Account：INACTIVE 帳號可以轉出

**版本**：v1.1（2026-12-01）　**類型**：功能變更　**負責**：PM／RD
**Mockup**：[Agent BO 3.2／3.11](https://guswei.github.io/betally-bo-mockup/payment-account-inactive-transfer/payment_account_inactive_transfer_mockup.html)、[操作示範影片](https://guswei.github.io/betally-bo-mockup/payment-account-inactive-transfer/payment_account_inactive_transfer_demo.mp4)
**相關**：關聯 Redmine #25258 Payment Account 管理（Spec v0.35、PRD v1.13）；本案 Spec `payment_account_inactive_transfer_spec.md`

## 1. 需求背景

財務把 Payment Account 設成 `INACTIVE`，是為了不讓這個帳號派給玩家存款。#25258 上線後，`INACTIVE` 帳號也不能用來核准出款、內部轉帳與轉到外部。

財務要從 `INACTIVE` 帳號轉錢時，得先把帳號改成 `ACTIVE`，轉完再改回 `INACTIVE`。帳號是 `ACTIVE` 的這段期間，會派給玩家存款。

本案讓 `INACTIVE` 帳號可以用於核准出款（指定帳號）、內部轉帳的轉出與轉入、轉到外部。轉出的檢查與 `ACTIVE` 帳號相同。存款派單、`Adjust Balance`、權限都不改。

### 成功指標

N/A —— 本案放寬既有的帳號限制，沒有上線前後可比較的量測資料。

## 2. 核心功能變更

| # | 變更 (FR) | 說明 |
|---|---|---|
| FR-1 | `3.2` 出款帳號清單列出 `INACTIVE` 帳號 | 核准出款選 `Specify account` 時，清單不再限定 `ACTIVE`。新增 `Status` 欄與 `Status` 篩選 |
| FR-2 | `3.2` 核准出款可用 `INACTIVE` 帳號 | 後端核准時不因帳號是 `INACTIVE` 而拒絕。#25258 Spec 第 6 節的三個條件照常檢查 |
| FR-3 | `Internal Transfer` 可用 `INACTIVE` 帳號 | `From Account`、`To Account` 的選項含 `INACTIVE` 帳號，選項後面顯示 ` \| Inactive` |
| FR-4 | `External Transfer` 可用 `INACTIVE` 帳號 | `From Account` 的選項含 `INACTIVE` 帳號，選項後面顯示 ` \| Inactive` |
| FR-5 | 不改的規則 | 存款派單只派給 `ACTIVE` 帳號。已刪除帳號不能轉出。後端不再回 `409 PAYMENT_ACCOUNT_INACTIVE` |

範圍：Agent BO `3.2 Withdraw List` 的 `Select Payment Channel` 對話框、`3.11 Payment Account Transactions` 的 `Internal Transfer` 與 `External Transfer`。OUT：`3.7` 的啟用與停用、存款派單、`Adjust Balance`、權限與 Admin BO 設定、`3.11` 的篩選與列表。

## 3. 介面設計

Mockup：[Agent BO 3.2／3.11](https://guswei.github.io/betally-bo-mockup/payment-account-inactive-transfer/payment_account_inactive_transfer_mockup.html)。只有標 `NEW` 的地方是本案改動，其餘是 #25258 上線後的現況。重點：

- `3.2` 帳號清單：列出 `ACTIVE` 與 `INACTIVE` 帳號。`Account No` 之後新增 `Status` 欄。工具列在 `Min Balance` 之後新增 `Status` 篩選。右上的可用帳號總數包含 `INACTIVE` 帳號。
- `3.11` 三個帳號下拉：選項含 `INACTIVE` 帳號，選項與選取後的欄位內容都在 `{帳號標示}` 後面顯示 ` | Inactive`。

**BO 欄位表**：

| 欄位 | 型別/精度 | 必填 | 說明 / enum / 邊界 |
|---|---|---|---|
| `3.2` 帳號清單 `Status`（新增） | enum `ACTIVE`／`INACTIVE` | 唯讀 | 顯示成標籤。不能排序 |
| `3.2` 帳號清單 `Status` 篩選（新增） | 下拉，單選 | 否 | 選項 `Status: All`（預設，前端不帶 `status`）、`ACTIVE`、`INACTIVE`。開啟清單時，前端設為 `Status: All`。切換通道時，前端設回 `Status: All`。由 `Not specified` 切到 `Specify account` 時，前端設回 `Status: All`。權限、資料範圍與其他參數都通過時，後端收到 `ACTIVE`、`INACTIVE` 以外的 `status` 回 `400 STATUS_INVALID`。Admin BO 是 `Deny` 時，後端回 `403` |
| `Internal Transfer` › `From Account` | 帳號 ID | 是 | 選項是登入者所屬代理、未刪除的 Payment Account，含 `INACTIVE`。前端＋後端都要擋已刪除帳號 |
| `Internal Transfer` › `To Account` | 帳號 ID | 是 | 選項同 `From Account`。不能與 `From Account` 相同（不改） |
| `External Transfer` › `From Account` | 帳號 ID | 是 | 選項同 `Internal Transfer` › `From Account` |

## 4. 資料模型

N/A —— 本案無 schema 變更。帳號清單 API 與帳號下拉選項 API 的每筆資料回傳 `status`（`ACTIVE`／`INACTIVE`）。金額欄位仍是 `DECIMAL(18,2)`。

## 5. 流程圖

![](https://guswei.github.io/betally-bo-mockup/payment-account-inactive-transfer/diagrams/payment_account_inactive_transfer_flow.png)

```mermaid
flowchart TD
    A[財務選轉出帳號<br/>3.2 核准出款／Internal Transfer／External Transfer] --> B{帳號已刪除}
    B -- 是 --> X[409 PAYMENT_ACCOUNT_UNAVAILABLE<br/>不轉出]
    B -- 否 --> C{帳號 Status}
    C -- ACTIVE --> D{Allow Withdraw = Yes<br/>餘額 ≥ 金額<br/>每日出款門檻可轉出}
    C -- INACTIVE --> D
    D -- 否 --> Y[回對應的 409 錯誤碼<br/>不轉出]
    D -- 是 --> G{交易後餘額與今日累計<br/>都不超過 9999999999999999.99<br/>內部轉帳的轉出與轉入兩邊都檢查}
    G -- 否 --> Z[409 AMOUNT_LIMIT_EXCEEDED<br/>整筆不生效，不產生交易紀錄]
    G -- 是 --> E[轉出成功<br/>扣餘額、增加今日出款累計<br/>產生交易紀錄]
    E --> F[帳號 Status 不變<br/>INACTIVE 帳號仍不派給玩家存款]
    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef decision fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef fail fill:#fdecea,stroke:#c0392b,color:#7f1d1d
    classDef ok fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A,E step
    class B,C,D,G decision
    class X,Y,Z fail
    class F ok
```

## 6. 選單位置

沿用現有，無新增。權限沿用 #25258 第 13 節。

| 選單路徑 | 角色 / 權限 | 說明 |
|---|---|---|
| `3. Payment Management` › `3.2 Withdraw List` | 能執行 Finance Approval 的角色 | 核准出款時選帳號 |
| `3. Payment Management` › `3.11 Payment Account Transactions` | `3.11 › Internal Transfer`、`3.11 › External Transfer` | 建手動單時選帳號。Admin BO 的 `Payment Account Transactions` 要是 `Enable` |

## 7. 驗收標準（AC）

| AC-ID | 對應 FR | 驗收條件 |
|---|---|---|
| AC-01 | FR-1 | `INACTIVE` 帳號屬於登入者所屬代理的 BANK-OFFLINE 帳號、未刪除、`Allow Withdraw = Yes`、餘額大於等於 `Amount`、依每日出款門檻可轉出、也符合目前搜尋與篩選時，`3.2` 帳號清單的全部頁裡有這個帳號 |
| AC-02 | FR-1 | `3.2` 帳號清單在 `Account No` 之後有 `Status` 欄 |
| AC-02b | FR-1 | `3.2` 帳號清單的 `Status` 欄，`INACTIVE` 帳號顯示 `INACTIVE` |
| AC-02c | FR-1 | `3.2` 帳號清單的工具列在 `Min Balance` 之後有 `Status` 下拉，開啟清單時預設 `Status: All` |
| AC-02d | FR-1 | `Status` 選 `INACTIVE` 時，`3.2` 帳號清單全部頁的帳號，等於其他搜尋與篩選條件相同、`Status: All` 時全部頁裡的 `INACTIVE` 帳號 |
| AC-02e | FR-1 | `Status` 選 `ACTIVE` 時，`3.2` 帳號清單全部頁的帳號，等於其他搜尋與篩選條件相同、`Status: All` 時全部頁裡的 `ACTIVE` 帳號 |
| AC-02f | FR-1 | `Status` 選 `ACTIVE` 或 `INACTIVE` 時，筆數的「可用的帳號總數」不變 |
| AC-02g | FR-1 | `Status` 選 `Status: All`、`ACTIVE` 或 `INACTIVE` 時，筆數的「符合目前搜尋與篩選的筆數」等於清單全部頁的帳號數 |
| AC-02h | FR-1 | 清單不在第 1 頁時，財務改了 `Status`，清單回到第 1 頁 |
| AC-02i | FR-1 | `Status` 不是 `Status: All` 時切換 `Payment Channel`，`Status` 設回 `Status: All` |
| AC-02j | FR-1 | `Status` 不是 `Status: All` 時由 `Not specified` 切到 `Specify account`，`Status` 設回 `Status: All` |
| AC-02k（負向） | FR-1 | 登入者依 #25258 既有規則可以存取這張出款單、可以對它執行 Finance Approval、Admin BO 是 `Enable`、其他參數有效時，直接呼叫帳號清單 API、帶 `ACTIVE`、`INACTIVE` 以外的 `status`（含空字串與小寫），後端回 `400 STATUS_INVALID` |
| AC-02l（負向） | FR-1 | Admin BO 的 `Payment Account Transactions` 是 `Deny` 時，直接呼叫帳號清單 API，不論有沒有帶 `status`、帶什麼值，後端都回 `403` |
| AC-03 | FR-1 | 右上的可用帳號總數包含屬於登入者所屬代理的 BANK-OFFLINE 帳號、未刪除、`Allow Withdraw = Yes`、餘額大於等於 `Amount`、依每日出款門檻可轉出的 `INACTIVE` 帳號，不論搜尋與篩選條件 |
| AC-04 | FR-2 | 用 `INACTIVE` 帳號核准出款成功時，產生一筆 `WITHDRAW` |
| AC-04b | FR-2 | 用 `INACTIVE` 帳號核准出款成功時，帳號餘額減少 `Amount` |
| AC-04c | FR-2 | 用 `INACTIVE` 帳號核准出款成功時，帳號今日出款累計增加 `Amount` |
| AC-05 | FR-2 | 用 `INACTIVE` 帳號核准出款成功後，帳號仍是 `INACTIVE` |
| AC-06（負向） | FR-2 | `INACTIVE` 帳號 `Allow Withdraw = No` 時，`3.2` 帳號清單不得列出這個帳號 |
| AC-07（負向） | FR-2 | 直接呼叫核准 API，帶 `Allow Withdraw = No` 的 `INACTIVE` 帳號時，後端回 `409 PAYMENT_ACCOUNT_UNAVAILABLE`，出款單、餘額、累計都不變 |
| AC-08（負向） | FR-2 | 直接呼叫核准 API，帶餘額小於 `Amount` 的 `INACTIVE` 帳號時，後端回 `409 PAYMENT_ACCOUNT_INSUFFICIENT_BALANCE`，不得扣餘額 |
| AC-09（負向） | FR-2 | 直接呼叫核准 API，帶依每日出款門檻不可轉出的 `INACTIVE` 帳號時，後端回 `409 PAYMENT_ACCOUNT_THRESHOLD_EXCEEDED`，不得扣餘額 |
| AC-10 | FR-3 | `Internal Transfer` 的 `From Account` 與 `To Account` 選項含 `INACTIVE` 帳號 |
| AC-10b | FR-3、FR-4 | 選取 `INACTIVE` 帳號後，欄位內容顯示 ` \| Inactive` |
| AC-10c | FR-3、FR-4 | 三個帳號下拉的 `INACTIVE` 帳號選項，在 `{帳號標示}` 後面顯示 ` \| Inactive` |
| AC-11 | FR-3 | 從 `INACTIVE` 帳號轉到 `INACTIVE` 帳號成功時，產生 `INTERNAL OUT` 與 `INTERNAL IN` |
| AC-11b | FR-3 | 從 `INACTIVE` 帳號轉到 `INACTIVE` 帳號成功時，轉出帳號餘額減少金額 |
| AC-11c | FR-3 | 從 `INACTIVE` 帳號轉到 `INACTIVE` 帳號成功時，轉出帳號今日出款累計增加金額 |
| AC-11d | FR-3 | 從 `INACTIVE` 帳號轉到 `INACTIVE` 帳號成功時，轉入帳號餘額增加金額 |
| AC-11e | FR-3 | 從 `INACTIVE` 帳號轉到 `INACTIVE` 帳號成功時，轉入帳號 `Today Deposit Amount` 增加金額 |
| AC-11f | FR-3 | 轉出帳號通過 #25258 Spec 第 6 節的三個條件、其他建單條件也成立時，轉入帳號是 `INACTIVE`、`Allow Withdraw = No`、今日存款累計已達存款門檻，內部轉帳成功 |
| AC-11g（負向） | FR-3 | 轉出帳號 `Allow Withdraw = No` 時，即使轉入帳號是 `INACTIVE`，後端回 `409 WITHDRAW_NOT_ALLOWED`，不建單 |
| AC-12 | FR-4 | `External Transfer` 的 `From Account` 選項含 `INACTIVE` 帳號 |
| AC-13 | FR-4 | 從 `INACTIVE` 帳號轉到外部成功時，產生一筆 `LOAN OUT` |
| AC-13b | FR-4 | 從 `INACTIVE` 帳號轉到外部成功時，帳號餘額減少金額 |
| AC-13c | FR-4 | 從 `INACTIVE` 帳號轉到外部成功時，帳號今日出款累計增加金額 |
| AC-14（負向） | FR-3、FR-4 | `INACTIVE` 轉出帳號 `Allow Withdraw = No` 時，後端回 `409 WITHDRAW_NOT_ALLOWED`，不建單 |
| AC-15（負向） | FR-3、FR-4 | `INACTIVE` 轉出帳號餘額小於金額時，後端回 `409 PAYMENT_ACCOUNT_INSUFFICIENT_BALANCE`，不建單 |
| AC-15b（負向） | FR-3、FR-4 | `INACTIVE` 轉出帳號依每日出款門檻不可轉出時，後端回 `409 PAYMENT_ACCOUNT_THRESHOLD_EXCEEDED`，不建單 |
| AC-16（負向） | FR-5 | `INACTIVE` 帳號收到 `INTERNAL IN` 之後，系統不得把這個帳號派給玩家存款 |
| AC-17（負向） | FR-5 | 直接呼叫核准 API 或手動單 API，帶已刪除的帳號時，後端回 `409 PAYMENT_ACCOUNT_UNAVAILABLE`，不得扣餘額 |
| AC-18（負向） | FR-5 | 用 `INACTIVE` 帳號建 `Internal Transfer` 或 `External Transfer` 時，後端不得回 `409 PAYMENT_ACCOUNT_INACTIVE` |
| AC-19（負向） | FR-2 | 沒有 Finance Approval 權限的使用者直接呼叫核准 API、帶 `INACTIVE` 帳號時，後端依既有權限拒絕，不得產生 `WITHDRAW`，不得變動餘額與累計 |
| AC-20（負向） | FR-3 | Admin BO 是 `Enable`、使用者有 `3.11 › VIEW`、沒有 `3.11 › Internal Transfer` 時，使用者直接呼叫內部轉帳建單 API、帶 `INACTIVE` 帳號，後端回 `403`，不建單 |
| AC-20b（負向） | FR-4 | Admin BO 是 `Enable`、使用者有 `3.11 › VIEW`、沒有 `3.11 › External Transfer` 時，使用者直接呼叫轉到外部建單 API、帶 `INACTIVE` 帳號，後端回 `403`，不建單 |
| AC-20c（負向） | FR-3 | Admin BO 是 `Enable`、使用者有 `3.11 › Internal Transfer`、沒有 `3.11 › VIEW` 時，使用者直接呼叫內部轉帳建單 API、帶 `INACTIVE` 帳號，後端回 `403`，不建單 |
| AC-21（負向） | FR-3、FR-4 | 表單開啟之後權限被收回，使用者送出 `INACTIVE` 帳號的手動單時，後端回 `403`，不建單 |
| AC-22（負向） | FR-2、FR-3、FR-4 | Admin BO 的 `Payment Account Transactions` 是 `Deny` 時，直接呼叫核准 API 帶 `INACTIVE` 帳號、或呼叫手動單 API，後端回 `403`，不得變動餘額與累計 |
| AC-23（負向） | FR-1、FR-3、FR-4 | `INACTIVE` 帳號不屬於登入者所屬代理時，`3.2` 帳號清單與三個帳號下拉不得列出這個帳號 |
| AC-24（負向） | FR-2、FR-3、FR-4 | 直接呼叫核准 API 或手動單 API、帶不屬於登入者所屬代理的 `INACTIVE` 帳號時，後端回 `409 PAYMENT_ACCOUNT_UNAVAILABLE`，不得變動餘額與累計 |

## 8. 非功能需求（NFR）

| NFR-ID | 類別 | 需求 |
|---|---|---|
| NFR-REL | 可靠性 | `ACTIVE` 帳號的核准出款、內部轉帳、轉到外部行為不變。#25258 §7.1 的結果要求（同時生效、不重複扣款、併發）同樣適用 `INACTIVE` 帳號。存款派單規則不變 |
| NFR-DATA | 金額/資料精度 | 金額沿用 `DECIMAL(18,2)`，禁用 float。轉出請求沿用 `Idempotency-Key` |

## 9. 假設與限制（ASM / CST）

| ID | 內容 |
|---|---|
| ASM-1 | 存款派單只派給 `ACTIVE` 帳號是既有行為，本案不改動派單程式 |
| CST-1 | 不改 `3.7` 的啟用與停用操作，不改 `Adjust Balance`，不改權限節點與 Admin BO 設定 |
| CST-2 | 已刪除帳號的規則不變：不出現在任何帳號清單、下拉選單與篩選候選，不能轉出。已刪除帳號的交易紀錄保留 |
