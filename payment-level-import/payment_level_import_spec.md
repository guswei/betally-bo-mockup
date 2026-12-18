# Payment Level：匯入會員（RD 開發 Spec）

- 版本：v1.1（2026-12-18）
- 頁面：Agent BO `3.4 Payment Level`
- Mockup：`payment_level_import_mockup.html`

## 1. 背景與範圍

代理要把一批指定的會員放進某個 Payment Level。現在只能到會員詳情一個一個改。

本需求在 `3.4 Payment Level` 每一列加 `Import` 按鈕。財務可以輸入 Username，或上傳 CSV 一次匯入多個會員。批次上傳的做法參考 `3.10 Manual Balance Adjustment` 的 `Batch Add`。

送出後，後端建立一個匯入批次，在背景逐個處理會員。財務在結果畫面查看每個匯入批次的處理結果。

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
| 筆數上限 | 1000 筆。一次預覽或一次匯入最多 1000 個 Username |
| 匯入批次 | 財務按 `Confirm` 後，後端為這次送出的名單建立的一筆處理紀錄 |
| 處理中的批次 | 狀態是 `PROCESSING` 的匯入批次 |
| 結果畫面 | 顯示匯入批次處理結果的畫面（第 4.6 節） |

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
- 目標 Level 有處理中的批次時，`3.4` 列表不顯示任何處理中的提示。

## 4. `Import Players` 對話框

對話框有兩個頁籤：`Single`、`Batch`。

- 開啟對話框時，前端停在 `Single`。
- 切換頁籤時，前端清空預覽表，`Submit` 變成不能按。
- 切換頁籤或關閉對話框時，前端丟棄還沒回來的預覽結果。

### 4.1 `Single` 頁籤

| 欄位 | 型別 | 必填 | 規則 |
|---|---|---|---|
| `Username` | 文字 | 是 | 一個或多個 Username，用半形逗號 `,` 分隔，最多 1000 個。每個 Username 依第 2 節的「比對」找會員 |

1. 財務輸入一個或多個 `Username`，用半形逗號分隔（例：`test,test2`）。
2. 財務按 `Check`。
3. 前端用半形逗號切開輸入，每段去掉前後空白，略過空白段。
4. 前端呼叫預覽 API，帶切好的 Username 清單。
5. 前端在下方顯示預覽表，一個 Username 一列，順序與輸入相同。

- 輸入框的 placeholder 是 `Enter usernames, separated by commas`。
- 財務按 `Check` 時，切開後沒有任何 Username，前端不呼叫預覽 API。
- 財務按 `Check` 時，切開後沒有任何 Username，欄位下方顯示 `Enter a username.`。
- 財務按 `Check` 時，切開後超過 1000 個 Username，前端不呼叫預覽 API。
- 財務按 `Check` 時，切開後超過 1000 個 Username，欄位下方顯示 `Enter no more than 1000 usernames.`。
- 切開後剛好 1000 個 Username 時，前端呼叫預覽 API。
- 同一個 Username 輸入多次時，每一列照第 4.3 節的表判斷。可見的會員裡只比對到一個會員時，第二次起是 `DUPLICATED`。
- 財務改了 `Username` 時，前端清空預覽表，`Submit` 變成不能按。
- 財務改了 `Username` 時，前端丟棄還沒回來的預覽結果。
- 財務連按多次 `Check` 時，前端只顯示最後一次 `Check` 的回應，丟棄較早的回應。
- 至少有一列有效列，而且這個目標 Level 不在送出後的倒數中時，`Submit` 可以按（倒數見第 4.4 節）。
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
- 至少有一列有效列，而且這個目標 Level 不在送出後的倒數中時，`Submit` 可以按（倒數見第 4.4 節）。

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
| 筆數上限 | 資料列最多 1000 列（含 1000 列） |

下列情況，後端整個檔案不收，不回預覽表。後端由上往下套用第一個成立的情況：

| 順序 | 情況 | 後端回應 | 前端顯示 |
|---|---|---|---|
| 1 | 副檔名不是 `.csv` | `400 FILE_TYPE_INVALID` | `Upload a .csv file.` |
| 2 | 檔案的原始位元組不是有效的 UTF-8（含 UTF-16 檔） | `400 FILE_FORMAT_INVALID` | `The file format is invalid. Use the example file.` |
| 3 | 檔案不符合 RFC 4180（例：雙引號沒有成對、沒包雙引號的欄位裡有雙引號、單獨的 `CR`、雙引號內有換行） | `400 FILE_FORMAT_INVALID` | `The file format is invalid. Use the example file.` |
| 4 | 檔案沒有任何內容，或第一列的第一欄去掉前後空白後不是 `Username` | `400 FILE_FORMAT_INVALID` | `The file format is invalid. Use the example file.` |
| 5 | 有任何一列超過 1 欄 | `400 FILE_FORMAT_INVALID` | `The file format is invalid. Use the example file.` |
| 6 | 第一列正確，但沒有資料列 | `400 FILE_EMPTY` | `The file has no data.` |
| 7 | 資料列多於 1000 列 | `400 FILE_TOO_MANY_ROWS` | `The file has too many rows.` |

- 資料列剛好 1000 列時，後端回預覽表。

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

### 4.4 送出與背景處理

送出：

1. 財務按 `Submit`。
2. 前端跳確認框：`Move players to {Level Name}? Players: {Valid}`。
3. 財務按 `Cancel` 時，前端關閉確認框，不呼叫匯入 API。
4. 財務按 `Confirm` 時，前端呼叫匯入 API，帶跳確認框當下預覽表的有效列 Username。
5. 後端照第 6 節檢查。檢查都通過時，後端建立一個匯入批次，狀態是 `PROCESSING`。
6. 後端回 `202`，回應帶匯入批次的 id。
7. 匯入 API 回 `202` 時，前端關閉對話框，顯示 `Import started. Players: {送出的筆數}.`。
8. 匯入 API 回 `202` 時，前端重新查詢 `3.4` 列表。

- `{送出的筆數}` 等於確認框的 `Players`。
- 前端不顯示匯入批次的 id。
- 匯入 API 回 `403`、`400` 或 `409` 時，前端關閉確認框，在對話框顯示第 5.3 節的文字，對話框保持開啟。
- 匯入 API 回 `403`、`400` 或 `409` 時，後端不建立匯入批次，不改動會員。
- 預覽表沒有有效列時，`Submit` 不能按。
- 預覽表被清空時，前端關閉確認框。
- 背景還在處理時，`3.4` 列表的 `Player Count` 顯示查詢當下的數字。

送出後 60 秒內不能再送：

- 前端收到匯入 API 的 `202` 時，這個目標 Level 開始 60 秒倒數。
- 倒數中，這個目標 Level 的 `Submit` 不能按，前端不呼叫匯入 API。
- 倒數中，`Submit` 的文字是 `Submit ({剩餘秒數}s)`，例：`Submit (59s)`。
- 滿 60 秒時，`Submit` 的文字恢復 `Submit`。
- 滿 60 秒後，預覽表有有效列時，`Submit` 可以按。
- 每個目標 Level 分開倒數。Level A 在倒數中時，Level B 的 `Submit` 不受影響。
- 倒數只存在前端。重新整理頁面時，全部倒數歸零。
- 匯入 API 回 `403`、`400`、`409` 或沒有回應時，前端不開始倒數。
- 倒數中，`Check` 與 `Upload CSV` 照常可以用。
- 後端不檢查 60 秒。後端靠 `409 IMPORT_IN_PROGRESS` 擋同一個目標 Level 的重複送出。

同一個目標 Level 一次只有一個處理中的批次：

- 目標 Level 有處理中的批次時，匯入 API 回 `409 IMPORT_IN_PROGRESS`，不建立新的匯入批次。
- 從 `Single` 或 `Batch` 送出都照這條檢查。
- 預覽 API 不檢查處理中的批次。目標 Level 有處理中的批次時，預覽 API 照常回預覽表。
- 同一個目標 Level 同時收到兩個匯入請求、兩個請求都通過第 6 節順序 1～3 時，後端只建立一個匯入批次，另一個請求回 `409 IMPORT_IN_PROGRESS`。
- 同時收到的請求沒有通過第 6 節順序 1～3 時，這個請求照第 6 節回應，不影響另一個請求。
- 目標 Level 不同的匯入批次，可以同時處理。

背景處理（逐列判斷）：

- 後端照名單順序逐列處理。名單的一列是 `usernames` 的一個位置，同一個 Username 出現兩次就是兩列。
- 處理每一列時，後端先檢查目標 Level 是否還存在。
- 目標 Level 已不存在時，這一列是失敗列，`Fail` 是 `UNKNOWN_ERROR`，後端不改動會員，不再照第 4.3 節判斷。
- 目標 Level 還存在時，後端以處理當下的資料照第 4.3 節的表判斷這一列。
- 背景處理用處理這一列當下、送出者的資料範圍判斷可見的會員。
- 送出之後，後端不再檢查送出者的 `3.4 › Edit` 權限。資料範圍照上一條，每一列處理時重新取。
- 本節以下說「逐列判斷」時，指本節上面四條的順序。

每一列的結果：

| 逐列判斷的結果 | 後端做的事 | 筆數 | 失敗明細 |
|---|---|---|---|
| 有效列，交易成功 | 會員移到目標 Level | 成功筆數加 1 | 不寫 |
| 有效列，交易失敗 | 不改動會員 | 失敗筆數加 1 | 寫一筆，`Fail` 是 `UNKNOWN_ERROR` |
| 失敗列 | 不改動會員 | 失敗筆數加 1 | 寫一筆，`Fail` 是逐列判斷的結果 |

有效列的處理是一個交易。下列五件事同時生效，或同時不生效：

| 項目 | 結果 |
|---|---|
| 會員的 Payment Level | 改成目標 Level |
| 目標 Level 的 `Player Count` | 加 1 |
| 原 Level 的 `Player Count` | 減 1 |
| 異動紀錄 | 寫一筆（第 4.5 節） |
| 這一列的處理結果 | 記為成功，成功筆數加 1 |

- 有效列的交易失敗時，後端另外保存這一列的失敗結果（`UNKNOWN_ERROR`）。
- 某一列失敗時，同一個匯入批次的其他列照常處理。
- 失敗列的處理結果保存一次：失敗筆數加 1，失敗明細寫一筆。
- 一個會員只有一個 Payment Level。
- 全部列都處理完時，後端把匯入批次的狀態改成 `COMPLETED`。

中斷恢復：

- 背景處理中斷時（例：服務重啟），後端恢復後從還沒保存處理結果的列繼續處理，直到匯入批次變成 `COMPLETED`。
- 已保存處理結果的列，後端不重新處理，不重複計入筆數，不重複寫失敗明細。
- 中斷前已保存為成功的列，恢復後仍是成功。中斷前已保存的失敗列，恢復後保留原本的 `Fail`。

同一個會員出現在兩個處理中的批次：

- 兩個處理中的批次，目標 Level 一定不同。
- 後端一次只處理其中一個批次的這個會員。另一個批次等前一個處理完，再對這一列做逐列判斷。
- 例：前一個批次把會員從 A 移到 B。後處理的批次（目標 C）處理這一列時，會員仍在 B、仍可見、只比對到一個、不是名單內重複。這一列是有效列。
- 例：後處理的批次處理這一列前，會員已被其他操作移到 C。這一列是 `ALREADY_IN_LEVEL`。

重送：

- 匯入 API 不使用 `Idempotency-Key`。
- 財務再送一次時（含回應逾時後再送），後端當成新的匯入，照第 6 節檢查。
- 再送的請求通過第 6 節的檢查時，後端建立新的匯入批次，背景對每一列做逐列判斷。
- 會員是 `ALREADY_IN_LEVEL` 時，後端不改動會員，也不寫異動紀錄。

### 4.5 異動紀錄

- 每個被移動的會員，後端在既有的會員異動紀錄寫一筆。
- 異動紀錄內容：操作者、時間、原 Level、新 Level。
- 異動紀錄的操作者是送出匯入批次的登入者。

### 4.6 結果畫面

- 結果畫面的位置與入口由 RD 決定。
- RD 有現成的批次處理結果畫面時，用現成畫面。
- 結果的保留期限沿用 RD 選用的現成畫面。
- 結果畫面一定要有下列內容。

每個匯入批次顯示：

| 內容 | mockup 欄名 | 規則 |
|---|---|---|
| 目標 Level | `Payment Level` | 目標 Level 的名稱 |
| 操作者 | `Operator` | 送出匯入批次的登入者帳號 |
| 送出時間 | `Submitted At` | 後端建立匯入批次的時間 |
| 狀態 | `Status` | `PROCESSING` 顯示 `Processing`，`COMPLETED` 顯示 `Completed` |
| 總筆數 | `Total` | 匯入 API 收到的 `usernames` 筆數（列數） |
| 成功筆數 | `Success` | 已處理、結果是成功的列數 |
| 失敗筆數 | `Failed` | 已處理、結果是失敗的列數，等於失敗明細的筆數 |
| 失敗明細 | `Username`、`Fail` | 每筆失敗一列，依名單順序排 |

- 失敗明細的 `Fail` 值：`DOES_NOT_EXIST`、`MULTIPLE_MATCHES`、`DUPLICATED`、`ALREADY_IN_LEVEL`、`UNKNOWN_ERROR`。
- 狀態是 `PROCESSING` 時，成功筆數、失敗筆數、失敗明細是到查詢當下為止已保存處理結果的列。
- 狀態是 `COMPLETED` 時，成功筆數加失敗筆數等於總筆數。
- 結果畫面每次查詢時，顯示當下的狀態與筆數。結果畫面不需要自動更新。
- 同一次查詢顯示的成功筆數、失敗筆數與失敗明細，來自同一個時間點的資料。失敗筆數等於畫面上失敗明細的筆數。
- 匯入批次依送出時間排序，新的在上面。
- 登入者有 `3.4 › Edit` 時，結果畫面列出可見的 Level 的匯入批次，不限操作者。
- 目標 Level 已刪除的匯入批次，不是可見的 Level 的批次，結果畫面不列出。後端照常保存這個批次的處理結果。
- 登入者沒有 `3.4 › Edit` 時，前端不顯示結果畫面的入口。
- 登入者沒有 `3.4 › Edit` 時，後端不回任何匯入批次。

### 狀態轉換表：ImportBatch

| 從 | 到 | 觸發動作 | 誰能操作 | 條件 |
|---|---|---|---|---|
| [*] | PROCESSING | 匯入 API 建立批次 | 有 3.4 › Edit 的登入者 | 第 6 節的檢查都通過 |
| PROCESSING | COMPLETED | 背景處理完全部列 | 系統 | 名單裡每一列都已保存成功或失敗的結果 |

終態（成功）：COMPLETED
終態（失敗）：無

### 4.7 與自動分級的關係

- 匯入不加鎖定。
- 匯入後，後端不新增讓自動分級跳過這個會員的標記。
- 匯入後，會員照現有的自動分級規則運作，與會員詳情手動改 Level 相同。

## 5. API

API 路徑由後端命名。預覽 API 與匯入 API 都用 `POST`。查詢結果畫面的 API 由後端設計，回應要有第 4.6 節的內容。

### 5.1 預覽 API

預覽 API 同步回應。請求格式 `multipart/form-data`：

| 欄位 | 型別 | 必填 | 規則 |
|---|---|---|---|
| `paymentLevelId` | 整數 | 是 | 目標 Level 的 id |
| `usernames` | 字串陣列 | `Single` 時必填 | 前端切好的 Username 清單，以多個同名欄位傳送。至少 1 筆，最多 1000 筆（含 1000 筆） |
| `file` | 檔案 | `Batch` 時必填 | 檔案內容由第 6 節順序 5 檢查 |

- `usernames` 與 `file` 只能帶其中一個。
- `usernames` 與 `file` 都帶或都沒帶時，後端回 `400 REQUEST_INVALID`。
- `usernames` 多於 1000 筆時，後端回 `400 REQUEST_INVALID`。
- `usernames` 有元素去掉前後空白後沒有內容時，後端回 `400 REQUEST_INVALID`。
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

匯入 API 建立匯入批次後立即回應，會員在背景處理。請求格式 JSON：

| 欄位 | 型別 | 必填 | 規則 |
|---|---|---|---|
| `paymentLevelId` | 整數 | 是 | 目標 Level 的 id |
| `usernames` | 字串陣列 | 是 | 預覽表的有效列 Username。至少 1 筆，最多 1000 筆（含 1000 筆） |

- `usernames` 不是字串陣列時，後端回 `400 REQUEST_INVALID`。
- `usernames` 是空陣列時，後端回 `400 REQUEST_INVALID`。
- `usernames` 多於 1000 筆時，後端回 `400 REQUEST_INVALID`。
- `usernames` 有元素去掉前後空白後沒有內容時，後端回 `400 REQUEST_INVALID`。
- 背景處理時，後端照陣列順序，對 `usernames` 的每一列做第 4.4 節的逐列判斷。

成功回應 `202`：

| 欄位 | 型別 | 內容 |
|---|---|---|
| `importBatchId` | 整數 | 新建立的匯入批次 id |

### 5.3 錯誤回應

錯誤回應的 body 是 `{ "code": "<錯誤碼>" }`。後端不回顯示文字，前端依錯誤碼顯示：

| HTTP | `code` | 前端顯示 |
|---|---|---|
| `403` | `FORBIDDEN` | `You cannot import players to this payment level.` |
| `400` | `REQUEST_INVALID` | `The request is invalid.` |
| `409` | `IMPORT_IN_PROGRESS` | `An import to this payment level is in progress. Try again later.` |
| `400` | `FILE_TYPE_INVALID`、`FILE_FORMAT_INVALID`、`FILE_EMPTY`、`FILE_TOO_MANY_ROWS` | 照第 4.2 節 |

- `409 IMPORT_IN_PROGRESS` 只會由匯入 API 回傳。

## 6. 權限與資料範圍

預覽 API 與匯入 API 都照下表檢查，由上往下套用第一個成立的情況：

| 順序 | 情況 | 適用 API | 後端回應 |
|---|---|---|---|
| 1 | 登入者沒有 `3.4 › Edit` | 兩支 | `403 FORBIDDEN` |
| 2 | 請求不符合第 5.1、5.2 節的任何欄位規則（含 `usernames` 與 `file` 互斥、空白元素、多於 1000 筆；不含檔案內容） | 兩支 | `400 REQUEST_INVALID` |
| 3 | `paymentLevelId` 不是可見的 Level（含不存在、已刪除、在可見範圍外） | 兩支 | `403 FORBIDDEN` |
| 4 | 目標 Level 有處理中的批次 | 只有匯入 API | `409 IMPORT_IN_PROGRESS` |
| 5 | 預覽 API 的檔案符合第 4.2 節的整檔不收情況 | 只有預覽 API | 照第 4.2 節 |
| 6 | 以上都不成立 | 兩支 | 預覽 API 照第 4.3 節回預覽表；匯入 API 照第 4.4 節建立匯入批次 |

- 第 1～5 條成立時，後端不回預覽表，不建立匯入批次，不改動會員。
- 預覽 API 不套用第 4 條。
- 前端＋後端都要擋：沒有 `3.4 › Edit` 時不可匯入。
- 照第 4.3 節比對時，不是可見的會員不算比對到。可見的會員裡比對到 0 個時，結果是 `DOES_NOT_EXIST`，後端不改動會員。

## 7. 前端與後端的分工

| 項目 | 前端（BO） | 後端（API） |
|---|---|---|
| 入口 | `3.4` 每列加 `Import`，依 `3.4 › Edit` 顯示 | 無 |
| 範本 | `Download Example` 下載範本 | 提供範本檔 |
| 預覽 | `Single` 用半形逗號切開輸入後送出 Username 清單，`Batch` 送出 CSV，顯示預覽表與三個數字。`Batch` 有 `Export CSV`。選檔先擋非 `.csv`。`Single` 先擋多於 1000 個 Username | 預覽 API：第 4.2、4.3、5.1、6 節 |
| 送出 | 確認框、`Import started` 訊息、重新查詢列表、送出後 60 秒倒數（第 4.4 節） | 匯入 API：第 4.4、5.2、6 節。建立匯入批次、背景處理、異動紀錄（第 4.5 節） |
| 結果畫面 | 第 4.6 節的內容，入口依 `3.4 › Edit` 顯示 | 查詢 API 回第 4.6 節的內容，依 `3.4 › Edit` 與可見的 Level 過濾 |
| 錯誤顯示 | 依錯誤碼顯示第 5.3 節的文字 | 回第 5.3 節的錯誤碼 |
| 權限 | 依 `3.4 › Edit` 顯示 `Import` | 兩支 API 照第 6 節檢查 |

## 8. 範圍外

- 不做批次移出 Level。要移出時，匯入到另一個 Level。
- 不做取消或重跑匯入批次。
- 不改自動分級規則。
- 不改 `3.4` 的新增、編輯、排序、重置。
- 不改會員詳情單筆改 Level 的功能。
- 不改 `3.4` 與 `2.1` 的資料範圍。
- 不收 Excel 檔。
