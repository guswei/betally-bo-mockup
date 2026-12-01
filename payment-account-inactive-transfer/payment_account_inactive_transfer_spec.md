# Payment Account：INACTIVE 帳號可以轉出（RD 開發 Spec）

- 版本：v1.1（2026-12-01）
- 關聯需求單：#25258 Payment Account 管理。
- 基準：#25258 Spec v0.35。下文的「#25258 §x.x」是該份 Spec 的節號。#25258 Spec 中沒有列在下文的規則維持不變。
- Mockup：`payment_account_inactive_transfer_mockup.html`

## 1. 背景與範圍

財務把 Payment Account 設成 `INACTIVE`，是為了不讓這個帳號派給玩家存款。現在 `INACTIVE` 帳號也不能用來核准出款、內部轉帳與轉到外部。財務要先把帳號改成 `ACTIVE` 才能轉出，這段期間帳號又會派給玩家存款。

本需求讓 `INACTIVE` 帳號可以用於下列三個動作：

| 動作 | 畫面 | 開放的欄位 |
|---|---|---|
| 核准出款（指定帳號） | `3.2 Withdraw List` 的 `Select Payment Channel` 對話框 | 帳號清單 |
| 內部轉帳 | `3.11` 的 `Internal Transfer` | `From Account`、`To Account` |
| 轉到外部 | `3.11` 的 `External Transfer` | `From Account` |

`Adjust Balance` 原本就可以選 `INACTIVE` 帳號，不改。

## 2. 名詞

| 名詞 | 意思 |
|---|---|
| Payment Account | `3.7 Payment Account` 裡、掛在 `BANK-OFFLINE` 通道底下的帳號 |
| `INACTIVE` 帳號 | `Status = INACTIVE`、未刪除的 Payment Account |
| 轉出 | 核准出款（指定帳號）、內部轉帳的轉出、轉到外部，三個會扣帳號餘額的動作 |
| 帳號標示 | 有 `Account Code` 時是 `{Account Code} - {Bank Name} / {Account Name} / {Account No}`；沒有時是 `{Bank Name} / {Account Name} / {Account No}`（同 #25258） |

## 3. 停用帳號的規則（改 #25258 §3.7）

#25258 §3.7 的這一句：

> 停用（`INACTIVE`）的帳號：不能用於核准出款、內部轉帳與轉到外部，可以調整餘額；餘額與交易紀錄照常顯示。

改成：

- `INACTIVE` 帳號可以用於核准出款、內部轉帳的轉出與轉入、轉到外部。
- `INACTIVE` 帳號可以調整餘額。
- `INACTIVE` 帳號的餘額與交易紀錄照常顯示。
- 存款派單只派給 `ACTIVE` 帳號（既有行為，不改）。

已刪除帳號的規則不改。已刪除的帳號不能用於任何轉出，也不能調整餘額。

## 4. 轉出的檢查（#25258 第 6 節，不改）

`INACTIVE` 帳號轉出時，後端照 #25258 第 6 節檢查三個條件：`Allow Withdraw = Yes`、餘額大於等於金額、依每日出款門檻可轉出。`INACTIVE` 帳號與 `ACTIVE` 帳號用同一套檢查。

## 5. `3.2` 核准出款的帳號清單（改 #25258 §5.4、§7、§14）

### 5.1 列出哪些帳號

#25258 §5.4「列出哪些帳號」第 2 條：

> `Status = ACTIVE`，且未被刪除。

改成：

> 未被刪除。`ACTIVE` 與 `INACTIVE` 都列出。

第 1、3、4 條不改。

### 5.2 新增 `Status` 欄與 `Status` 篩選

帳號清單的表格欄位，在 `Account No` 之後新增一欄：

| 欄名 | 內容 |
|---|---|
| `Status` | 帳號的 `ACTIVE` 或 `INACTIVE`，顯示成標籤 |

- `Status` 欄不能排序。
- 右上筆數的「這張單可用的帳號總數」包含 `INACTIVE` 帳號。

工具列在 `Min Balance` 之後新增 `Status` 下拉：

| 選項 | 清單列出 |
|---|---|
| `Status: All`（預設） | `ACTIVE` 與 `INACTIVE` 帳號 |
| `ACTIVE` | 只列 `ACTIVE` 帳號 |
| `INACTIVE` | 只列 `INACTIVE` 帳號 |

- `Status` 下拉與三個文字欄位、`Bank` 下拉、`Min Balance` 之間是「而且」的關係。
- 開啟帳號清單時，前端把 `Status` 設為 `Status: All`。
- 切換 `Payment Channel` 時，前端把 `Status` 設回 `Status: All`。
- 由 `Not specified` 切到 `Specify account` 時，前端把 `Status` 設回 `Status: All`。
- 財務改了 `Status` 時，清單回到第 1 頁。
- 選 `Status: All` 時，前端不帶 `status`。
- 選 `ACTIVE` 或 `INACTIVE` 時，前端在帳號清單 API 的請求帶 `status`，值與選項相同。
- 筆數的「符合目前搜尋與篩選的筆數」套用 `Status`。
- 筆數的「可用的帳號總數」，後端不套用 `Status` 計算。

權限、資料範圍與其他參數都通過 #25258 既有檢查時，帳號清單 API 依 `status` 回傳：

| 請求的 `status` | 後端回傳 |
|---|---|
| 未帶 | 5.1 條件成立、也符合其他搜尋與篩選條件的 `ACTIVE` 與 `INACTIVE` 帳號 |
| `ACTIVE` | 5.1 條件成立、也符合其他搜尋與篩選條件的 `ACTIVE` 帳號 |
| `INACTIVE` | 5.1 條件成立、也符合其他搜尋與篩選條件的 `INACTIVE` 帳號 |
| 其他值，含空字串與小寫的 `active`、`inactive` | `400 STATUS_INVALID`，不回帳號 |

後端先找出全部符合的帳號，再依排序與分頁回傳該頁的帳號。

- Admin BO 的 `Payment Account Transactions` 是 `Deny` 時，不論請求有沒有帶 `status`，後端都回 `403`（不改）。這時後端不檢查 `status`。

### 5.3 後端核准時的檢查

#25258 §7.1 第 3 條：

> 以 `BANK-OFFLINE` 核准、帶了帳號：送出當下，該帳號必須是登入者所屬代理的 BANK-OFFLINE 帳號、`Status = ACTIVE`、未刪除，且依第 6 節可轉出。任何一項不成立就拒絕

改成：

> 以 `BANK-OFFLINE` 核准、帶了帳號：送出當下，該帳號必須是登入者所屬代理的 BANK-OFFLINE 帳號、未刪除，且依第 6 節可轉出。任何一項不成立就拒絕

#25258 §7.2 `409 PAYMENT_ACCOUNT_UNAVAILABLE` 的情況欄，拿掉「不是 `ACTIVE`」。其餘情況、回應與前端顯示不改。

`INACTIVE` 帳號核准成功時，後端照 #25258 §7.1 第 5 條處理，與 `ACTIVE` 帳號相同。

## 6. `3.11` 手動單（改 #25258 第 12 節）

### 6.1 帳號下拉的選項

| 表單 | 欄位 | #25258 的選項 | 改成 |
|---|---|---|---|
| `Internal Transfer` | `From Account` | `ACTIVE` 的帳號 | 登入者所屬代理、未刪除的 Payment Account，含 `INACTIVE` |
| `Internal Transfer` | `To Account` | `ACTIVE` 的帳號 | 登入者所屬代理、未刪除的 Payment Account，含 `INACTIVE` |
| `External Transfer` | `From Account` | `ACTIVE` 的帳號 | 登入者所屬代理、未刪除的 Payment Account，含 `INACTIVE` |
| `Adjust Balance` | `Payment Account` | 含 `INACTIVE` 的帳號 | 不改 |

- `INACTIVE` 帳號的選項，在 `{帳號標示}` 後面顯示 ` | Inactive`。
- 四個帳號下拉都用這個寫法，與 `Adjust Balance` 現行的寫法相同。
- 選取 `INACTIVE` 帳號後，欄位內容也顯示 ` | Inactive`。

### 6.2 內部轉帳轉入 `INACTIVE` 帳號

- `INTERNAL IN` 照 #25258 §12.1 增加轉入帳號的餘額與 `Today Deposit Amount`。
- 轉入之後，帳號仍是 `INACTIVE`。
- 轉入帳號不檢查 `Allow Withdraw` 與每日出款門檻（不改）。
- 轉入不受存款門檻限制（不改）。

### 6.3 錯誤碼

#25258 §12.4 的這一列刪除：

| 情況 | 回應 | 前端顯示 |
|---|---|---|
| 內部轉帳或轉到外部的帳號不是 `ACTIVE` | `409 PAYMENT_ACCOUNT_INACTIVE` | `The account is inactive.` |

- 後端不再回 `409 PAYMENT_ACCOUNT_INACTIVE`。
- 帳號已刪除時，後端回 `409 PAYMENT_ACCOUNT_UNAVAILABLE`（不改）。

## 7. 前端與後端的分工

| 項目 | 前端（BO） | 後端（API） |
|---|---|---|
| `3.2` 帳號清單 | 新增 `Status` 欄。新增 `Status` 篩選下拉，選 `ACTIVE` 或 `INACTIVE` 時帶 `status` | 帳號清單 API 不再過濾 `INACTIVE`，每筆回傳 `status`。請求新增選填參數 `status`（`ACTIVE`／`INACTIVE`） |
| `3.2` 核准 | 不改 | 核准 API 不再以 `INACTIVE` 拒絕 |
| `3.11` 帳號下拉 | 三個下拉顯示 `INACTIVE` 帳號與 ` \| Inactive`。三個轉帳下拉呼叫 `3.11` 帳號下拉選項 API 時，前端不帶「只要 `ACTIVE`」條件 | API 回傳 `INACTIVE` 帳號，每筆回傳 `status` |
| `3.11` 建單 | 拿掉 `The account is inactive.` 的處理 | 不再回 `409 PAYMENT_ACCOUNT_INACTIVE` |

前端＋後端都要擋的規則（#25258 第 6 節三個條件、已刪除帳號）不改。

## 8. 範圍外

- `3.7` 啟用與停用的操作不改。
- 存款派單規則不改。
- `Adjust Balance` 不改。
- 權限（#25258 第 13 節）與 Admin BO 的 `Payment Account Transactions` 設定不改。
- `3.11` 的篩選、列表、摘要卡不改。
- Spay2 對帳存款沒有產生 `DEPOSIT` 紀錄的問題，另見 bug #25642。

本需求不涉及狀態轉換。
