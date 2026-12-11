# Payment Level：匯入會員（RD 開發 Spec）

- 頁面：Agent BO `3.4 Payment Level`
- Mockup：`payment_level_import_mockup.html`

## 1. 背景與範圍

代理要把一批指定的會員放進某個 Payment Level。現在只能到會員詳情一個一個改。

本需求在 `3.4 Payment Level` 每一列加 `Import` 按鈕。財務可以輸入一個 Username，或上傳 CSV 一次匯入多個會員。批次上傳的做法參考 `3.10 Manual Balance Adjustment` 的 `Batch Add`。

## 2. 名詞

| 名詞 | 意思 |
|---|---|
| 目標 Level | 財務按 `Import` 的那一列 Payment Level |
| 匯入 | 把會員的 Payment Level 改成目標 Level |
| 預覽表 | 送出前列出每個 Username 檢查結果的表 |
| 失敗列 | 預覽表裡 `Fail` 欄有值的列 |
| 有效列 | 預覽表裡 `Fail` 欄空白的列 |
| 比對 | 去掉 Username 前後空白後，整個字串相同，不分大小寫 |
| 可見的 Level | 登入者在 `3.4 Payment Level` 列表看得到的 Level |
| 可見的會員 | 登入者在 `2.1 Player List` 查得到的會員 |
| 原 Level | 會員被移動前的 Payment Level |

可見的 Level 與可見的會員，沿用 `3.4` 與 `2.1` 既有的資料範圍，本需求不改動。

## 3. 入口

- `3.4` 列表每一列的 `Actions` 欄，在現有圖示之後加圖示按鈕 `Import`。
- `Import` 的圖示是 Material icon `group_add`，顏色與大小同現有圖示。
- 滑鼠移到 `Import` 圖示上時，圖示下方顯示浮動字 `Import`，樣式同現有圖示的浮動字（`Edit`、`Player List`、`Reset`）。
- `Reset Level` 那一列也有 `Import`。
- 登入者有 `3.4 › Edit` 權限時，前端顯示 `Import`。
- 登入者沒有 `3.4 › Edit` 權限時，前端不顯示 `Import`。
- 財務按 `Import` 時，前端開啟 `Import Players` 對話框。
- 對話框標題顯示 `Import Players — {Level Name}`。

## 4. `Import Players` 對話框

對話框有兩個頁籤：`Single`、`Batch`。

- 開啟對話框時，前端停在 `Single`。
- 切換頁籤時，前端清空預覽表，`Submit` 變成不能按。
- 切換頁籤或關閉對話框時，前端丟棄還沒回來的預覽結果。

### 4.1 `Single` 頁籤

| 欄位 | 型別 | 必填 | 規則 |
|---|---|---|---|
| `Username` | 文字 | 是 | 一個或多個 Username，用半形逗號 `,` 分隔。每個 Username 依第 2 節的「比對」找會員 |

1. 財務輸入一個或多個 `Username`，用半形逗號分隔（例：`test,test2`）。
2. 財務按 `Check`。
3. 前端用半形逗號切開輸入，每段去掉前後空白，略過空白段。
4. 前端呼叫預覽 API，帶切好的 Username 清單。
5. 前端在下方顯示預覽表，一個 Username 一列，順序與輸入相同。

- 輸入框的 placeholder 是 `Enter usernames, separated by commas`。
- 財務按 `Check` 時，切開後沒有任何 Username，前端不呼叫預覽 API。
- 財務按 `Check` 時，切開後沒有任何 Username，欄位下方顯示 `Enter a username.`。
- 財務按 `Check` 時，切開後的筆數超過筆數上限，前端不呼叫預覽 API。
- 財務按 `Check` 時，切開後的筆數超過筆數上限，欄位下方顯示 `Enter no more than {筆數上限} usernames.`。
- 筆數上限與第 4.2 節的 CSV 筆數上限相同。
- 同一個 Username 輸入多次時，照第 4.3 節判斷，第二次起是 `DUPLICATED`。
- 財務改了 `Username` 時，前端清空預覽表，`Submit` 變成不能按。
- 財務改了 `Username` 時，前端丟棄還沒回來的預覽結果。
- 財務連按多次 `Check` 時，前端只顯示最後一次 `Check` 的回應，丟棄較早的回應。
- 至少有一列有效列時，`Submit` 可以按。
- 全部是失敗列時，`Submit` 不能按。

### 4.2 `Batch` 頁籤

1. 財務按 `Download Example`，下載範本 `payment_level_import_example.csv`。
2. 財務按 `Upload CSV` 選擇檔案。
3. 前端把檔案送到預覽 API。
4. 前端顯示預覽表。
5. 財務可以按 `Export CSV` 匯出預覽表，檔名 `payment_level_import_preview.csv`。

- 範本內容只有一列標題 `Username`。
- 財務選了新檔案時，前端先清空預覽表，`Submit` 變成不能按。
- 財務選了新檔案時，前端丟棄前一個檔案還沒回來的預覽結果。
- 副檔名不是 `.csv` 時，前端不呼叫預覽 API，顯示 `Upload a .csv file.`。
- `Export CSV` 只在 `Batch` 頁籤顯示。
- 匯出檔有 3 欄：`Username`、`Current Level`、`Fail`。
- 匯出檔照 RFC 4180 寫：欄位含逗號、雙引號或換行時，前後加雙引號，欄內的雙引號寫成兩個。
- 至少有一列有效列時，`Submit` 可以按。

CSV 讀取規則：

| 項目 | 規則 |
|---|---|
| 副檔名 | `.csv`，不分大小寫。檔案選擇視窗只列 `.csv` |
| 編碼 | UTF-8。檔頭有 UTF-8 BOM 時，後端略過 BOM |
| 換行 | `CRLF` 或 `LF`。單獨的 `CR` 不是換行，在雙引號內或外都算不符合 RFC 4180 |
| 欄位內換行 | 欄位內容不可含 `CR` 或 `LF`。雙引號內有換行時，算不符合 RFC 4180 |
| 解析 | 照 RFC 4180。用雙引號包住的欄位，去掉外層雙引號後再判斷 |
| 第一列 | 標題列。後端解析出第一欄，去掉前後空白後，內容是 `Username`，大小寫要相同 |
| 欄數 | 每一列 1 欄 |
| 資料列 | 第二列起，一列一個 Username |
| 空白列 | 去掉空白後沒有內容的列。後端略過，不算進筆數 |
| 筆數上限 | 與 `3.10 Batch Add` 的筆數上限相同 |

下列情況，後端整個檔案不收，不回預覽表。後端由上往下套用第一個成立的情況：

| 順序 | 情況 | 後端回應 | 前端顯示 |
|---|---|---|---|
| 1 | 副檔名不是 `.csv` | `400 FILE_TYPE_INVALID` | `Upload a .csv file.` |
| 2 | 檔案的原始位元組不是有效的 UTF-8（含 UTF-16 檔） | `400 FILE_FORMAT_INVALID` | `The file format is invalid. Use the example file.` |
| 3 | 檔案不符合 RFC 4180（例：雙引號沒有成對、沒包雙引號的欄位裡有雙引號、單獨的 `CR`、雙引號內有換行） | `400 FILE_FORMAT_INVALID` | `The file format is invalid. Use the example file.` |
| 4 | 檔案沒有任何內容，或第一列的第一欄去掉前後空白後不是 `Username` | `400 FILE_FORMAT_INVALID` | `The file format is invalid. Use the example file.` |
| 5 | 有任何一列超過 1 欄 | `400 FILE_FORMAT_INVALID` | `The file format is invalid. Use the example file.` |
| 6 | 第一列正確，但沒有資料列 | `400 FILE_EMPTY` | `The file has no data.` |
| 7 | 資料列超過筆數上限 | `400 FILE_TOO_MANY_ROWS` | `The file has too many rows.` |

- 資料列等於筆數上限時，後端回預覽表。

### 4.3 預覽表

| 欄名 | 內容 |
|---|---|
| `Username` | 檔案或輸入框裡的 Username，去掉前後空白 |
| `Current Level` | 會員目前的 Payment Level 名稱。`Fail` 是 `DOES_NOT_EXIST` 或 `MULTIPLE_MATCHES` 時顯示 `-` |
| `Fail` | 失敗原因代碼。有效列空白 |

預覽表上方顯示三個數字：`Total`（列數）、`Valid`（有效列數）、`Failed`（失敗列數）。

後端照名單順序逐列判斷 `Fail`。每一列由上往下套用第一個成立的情況：

| 順序 | 情況 | `Fail` |
|---|---|---|
| 1 | 可見的會員裡，比對到 0 個會員 | `DOES_NOT_EXIST` |
| 2 | 可見的會員裡，比對到 2 個（含）以上的會員 | `MULTIPLE_MATCHES` |
| 3 | 同一份名單的前面列，已經有比對結果相同的 Username | `DUPLICATED` |
| 4 | 會員目前的 Payment Level 是目標 Level | `ALREADY_IN_LEVEL` |
| 5 | 第 1～4 條都不成立 | 空白（有效列） |

- 第 1～4 條都不成立、會員目前在別的 Level 時，這一列是有效列。
- 會員的帳號狀態（例如停用、封鎖）不影響判斷。

### 4.4 送出

1. 財務按 `Submit`。
2. 前端跳確認框：`Move players to {Level Name}? Players: {Valid}`。
3. 財務按 `Cancel` 時，前端關閉確認框，不呼叫匯入 API。
4. 財務按 `Confirm` 時，前端呼叫匯入 API，帶跳確認框當下預覽表的有效列 Username。
5. 後端回傳成功筆數與失敗筆數。
6. 匯入 API 回 `200` 時，前端關閉對話框，顯示 `Import finished. Moved: {成功筆數}. Failed: {失敗筆數}.`。
7. 匯入 API 回 `200` 時，前端重新查詢 `3.4` 列表。

- 匯入 API 回 `403` 或 `400` 時，前端關閉確認框，在對話框顯示第 5.3 節的文字，對話框保持開啟。
- 前端不顯示 `failures` 的明細。

- 預覽表沒有有效列時，`Submit` 不能按。
- 預覽表被清空時，前端關閉確認框。
- 後端照名單順序逐個處理會員。
- 處理每個會員時，後端以當下的資料照第 4.3 節的表判斷。
- 判斷結果是有效列的會員，後端把 Payment Level 改成目標 Level。
- 判斷結果是失敗列的會員，後端不改動，算進失敗筆數。
- 一個會員只有一個 Payment Level。

每個會員的處理是一個交易。下列四件事同時生效，或同時不生效：

| 項目 | 結果 |
|---|---|
| 會員的 Payment Level | 改成目標 Level |
| 目標 Level 的 `Player Count` | 加 1 |
| 原 Level 的 `Player Count` | 減 1 |
| 異動紀錄 | 寫一筆（第 4.5 節） |

- 某個會員的交易失敗時，這個會員不改動，算進失敗筆數，`Fail` 是 `UNKNOWN_ERROR`。
- 某個會員的交易失敗時，其他會員照常處理。

同一個會員同時出現在兩個匯入請求時，後端一次只處理其中一個請求的這個會員。另一個請求等前一個處理完，再以當下的資料照第 4.3 節的表判斷。

下表是後一個請求處理這一列時，第 4.3 節第 1～3 條都不成立的結果（會員仍可見、仍只比對到一個，而且不是同一份名單前面列已出現的 Username）：

| 前一個請求處理這個會員的結果 | 後一個請求的結果 |
|---|---|
| 會員移到與後一個請求相同的目標 Level | `ALREADY_IN_LEVEL`，不改動，不寫紀錄 |
| 會員移到與後一個請求不同的目標 Level | 有效。交易成功時，會員移到後一個請求的目標 Level，再寫一筆紀錄；交易失敗時是 `UNKNOWN_ERROR` |
| 會員沒有移動（判為失敗列，或交易失敗） | 照第 4.3 節判斷 |

- 匯入 API 不使用 `Idempotency-Key`。
- 財務再送一次時（含回應逾時後再送），後端當成新的匯入，照第 4.3 節重新判斷。
- 會員是 `ALREADY_IN_LEVEL` 時，後端不改動會員，也不寫異動紀錄。

### 4.5 異動紀錄

- 每個被移動的會員，後端在既有的會員異動紀錄寫一筆。
- 異動紀錄內容：操作者、時間、原 Level、新 Level。

### 4.6 與自動分級的關係

- 匯入不加鎖定。
- 匯入後，後端不新增讓自動分級跳過這個會員的標記。
- 匯入後，會員照現有的自動分級規則運作，與會員詳情手動改 Level 相同。

## 5. API

API 路徑由後端命名。兩支 API 都用 `POST`。

### 5.1 預覽 API

請求格式 `multipart/form-data`：

| 欄位 | 型別 | 必填 | 規則 |
|---|---|---|---|
| `paymentLevelId` | 整數 | 是 | 目標 Level 的 id |
| `usernames` | 字串陣列 | `Single` 時必填 | 前端切好的 Username 清單，以多個同名欄位傳送。至少 1 筆，筆數上限與 CSV 筆數上限相同 |
| `file` | 檔案 | `Batch` 時必填 | 檔案內容由第 6 節順序 4 檢查 |

- `usernames` 與 `file` 只能帶其中一個。
- `usernames` 與 `file` 都帶或都沒帶時，後端回 `400 REQUEST_INVALID`。
- 下列情況，後端回 `400 REQUEST_INVALID`：`usernames` 超過筆數上限、有元素去掉前後空白後沒有內容。
- 預覽 API 不改動任何資料。

成功回應 `200`：

| 欄位 | 型別 | 內容 |
|---|---|---|
| `rows` | 陣列 | 每列 `username`（字串）、`currentLevelName`（字串或 `null`）、`fail`（字串或 `null`） |
| `total` | 整數 | 列數 |
| `valid` | 整數 | 有效列數 |
| `failed` | 整數 | 失敗列數 |

- 有效列的 `fail` 是 `null`。
- `fail` 是 `DOES_NOT_EXIST` 或 `MULTIPLE_MATCHES` 時，`currentLevelName` 是 `null`。
- `currentLevelName` 是 `null` 時，前端顯示 `-`。

### 5.2 匯入 API

請求格式 JSON：

| 欄位 | 型別 | 必填 | 規則 |
|---|---|---|---|
| `paymentLevelId` | 整數 | 是 | 目標 Level 的 id |
| `usernames` | 字串陣列 | 是 | 預覽表的有效列 Username。至少 1 筆，筆數上限與 CSV 筆數上限相同 |

- 下列情況，後端回 `400 REQUEST_INVALID`，不改動會員：`usernames` 不是字串陣列、是空陣列、超過筆數上限、有元素去掉前後空白後沒有內容。
- 後端照陣列順序，以第 4.3 節的表逐個判斷 `usernames`。

成功回應 `200`：

| 欄位 | 型別 | 內容 |
|---|---|---|
| `successCount` | 整數 | 移動成功的列數 |
| `failedCount` | 整數 | 失敗的列數，等於 `failures` 的筆數 |
| `failures` | 陣列 | 每筆 `username`（字串）、`fail`（字串） |

- `successCount` 加 `failedCount` 等於 `usernames` 的筆數。
- `failures[].fail` 的值：`DOES_NOT_EXIST`、`MULTIPLE_MATCHES`、`DUPLICATED`、`ALREADY_IN_LEVEL`、`UNKNOWN_ERROR`。

### 5.3 錯誤回應

錯誤回應的 body 是 `{ "code": "<錯誤碼>" }`。後端不回顯示文字，前端依錯誤碼顯示：

| HTTP | `code` | 前端顯示 |
|---|---|---|
| `403` | `FORBIDDEN` | `You cannot import players to this payment level.` |
| `400` | `REQUEST_INVALID` | `The request is invalid.` |
| `400` | `FILE_TYPE_INVALID`、`FILE_FORMAT_INVALID`、`FILE_EMPTY`、`FILE_TOO_MANY_ROWS` | 照第 4.2 節 |

## 6. 權限與資料範圍

兩支 API 都照下表檢查，由上往下套用第一個成立的情況：

| 順序 | 情況 | 後端回應 |
|---|---|---|
| 1 | 登入者沒有 `3.4 › Edit` | `403 FORBIDDEN` |
| 2 | 請求不符合第 5.1、5.2 節的任何欄位規則（含 `usernames` 與 `file` 互斥、空白元素；不含檔案內容） | `400 REQUEST_INVALID` |
| 3 | `paymentLevelId` 不是可見的 Level（含不存在、已刪除、在可見範圍外） | `403 FORBIDDEN` |
| 4 | 預覽 API 的檔案符合第 4.2 節的整檔不收情況 | 照第 4.2 節 |
| 5 | 以上都不成立 | 預覽 API 照第 4.3 節處理；匯入 API 照第 4.4 節處理 |

- 第 1～4 條成立時，後端不回預覽表，不改動會員。
- 前端＋後端都要擋：沒有 `3.4 › Edit` 時不可匯入。
- 不是可見的會員時，比對結果是 `DOES_NOT_EXIST`，後端不改動這個會員。

## 7. 前端與後端的分工

| 項目 | 前端（BO） | 後端（API） |
|---|---|---|
| 入口 | `3.4` 每列加 `Import`，依 `3.4 › Edit` 顯示 | 無 |
| 範本 | `Download Example` 下載範本 | 提供範本檔 |
| 預覽 | `Single` 用半形逗號切開輸入後送出 Username 清單，`Batch` 送出 CSV，顯示預覽表與三個數字。`Batch` 有 `Export CSV`。選檔先擋非 `.csv` | 預覽 API：第 4.2、4.3、5.1、6 節 |
| 送出 | 確認框、結果訊息、重新查詢列表 | 匯入 API：第 4.4、4.5、5.2、6 節 |
| 錯誤顯示 | 依錯誤碼顯示第 5.3 節的文字 | 回第 5.3 節的錯誤碼 |
| 權限 | 依 `3.4 › Edit` 顯示 `Import` | 兩支 API 照第 6 節檢查 |

## 8. 範圍外

- 不做批次移出 Level。要移出時，匯入到另一個 Level。
- 不做匯入歷史頁。
- 不改自動分級規則。
- 不改 `3.4` 的新增、編輯、排序、重置。
- 不改會員詳情單筆改 Level 的功能。
- 不改 `3.4` 與 `2.1` 的資料範圍。
- 不收 Excel 檔。

本需求不涉及狀態轉換。
