# PRD：Payment Level：匯入會員

**版本**：v1.0（2026-12-11）　**類型**：功能變更　**負責**：PM／RD

**Mockup**：[Agent BO 3.4 Import Players](https://guswei.github.io/betally-bo-mockup/payment-level-import/payment_level_import_mockup.html)、[操作示範影片](https://guswei.github.io/betally-bo-mockup/payment-level-import/payment_level_import_demo.mp4)

**相關**：本案 Spec `payment_level_import_spec.md`

## 1. 需求背景

代理要把一批指定的會員放進某個 Payment Level，例如把 VIP 名單放進出款條件較寬的 Level。現在只能到會員詳情一個一個改，名單一多就很花時間。

本案在 Agent BO `3.4 Payment Level` 每一列加 `Import`。財務可以輸入一個 Username，或上傳 CSV 一次匯入多個會員。批次上傳的流程參考 `3.10 Manual Balance Adjustment` 的 `Batch Add`：先出預覽表，只送沒有失敗的列。本案不做批次移出、不做匯入歷史頁、不改自動分級規則。

### 成功指標

N/A —— 本案新增操作入口，沒有上線前可比較的量測資料。

## 2. 核心功能變更

| # | 變更 (FR) | 說明 |
|---|---|---|
| FR-1 | `3.4` 每列加 `Import` | 圖示按鈕加浮動字。有 `3.4 › Edit` 權限才顯示，開啟 `Import Players` 對話框，預設在 `Single` 頁籤 |
| FR-2 | 輸入匯入 | `Single` 頁籤輸入一個或多個 `Username`（半形逗號分隔），按 `Check` 出預覽表，一個 Username 一列 |
| FR-3 | 批次匯入 | `Batch` 頁籤下載範本、上傳 `.csv`、出預覽表、可匯出預覽表 |
| FR-4 | 預覽與失敗原因 | 預覽表欄位 `Username`、`Current Level`、`Fail`。`Fail` 依序判斷 `DOES_NOT_EXIST`、`MULTIPLE_MATCHES`、`DUPLICATED`、`ALREADY_IN_LEVEL`。Username 去掉前後空白後完全比對、不分大小寫。會員帳號狀態不影響判斷 |
| FR-5 | 送出 | 確認框後只送有效列。後端以處理當下的資料重新判斷。每個會員的 Level、兩邊 `Player Count`、異動紀錄同時生效 |
| FR-6 | 異動紀錄 | 每個被移動的會員，在既有的會員異動紀錄寫一筆：操作者、時間、原 Level、新 Level |
| FR-7 | 權限與資料範圍 | 前端＋後端都要擋：沒有 `3.4 › Edit` 不可匯入。目標 Level 要是登入者在 `3.4` 看得到的 Level；會員要是登入者在 `2.1 Player List` 查得到的會員 |
| FR-8 | 不加鎖定 | 匯入後，會員照現有自動分級規則運作，後端不新增讓自動分級跳過會員的標記 |

範圍：Agent BO `3.4 Payment Level` 列表與新的 `Import Players` 對話框。OUT：批次移出、匯入歷史頁、自動分級規則、`3.4` 的新增／編輯／排序／重置、會員詳情單筆改 Level、`3.4` 與 `2.1` 的資料範圍、Excel 檔。

## 3. 介面設計

Mockup：[Agent BO 3.4 Import Players](https://guswei.github.io/betally-bo-mockup/payment-level-import/payment_level_import_mockup.html)。只有標 `NEW` 的地方是本案改動。重點：

- `3.4` 列表：`Actions` 欄在現有圖示之後加圖示按鈕 `Import`（Material icon `group_add`），每一列都有，`Reset Level` 也有。滑鼠移上去時顯示浮動字 `Import`，樣式同現有圖示的浮動字（`Edit`、`Player List`、`Reset`）。
- `Import Players` 對話框：標題 `Import Players — {Level Name}`。兩個頁籤 `Single`、`Batch`，開啟時在 `Single`。
- 預覽表上方顯示 `Total`、`Valid`、`Failed` 三個數字。`Export CSV` 只在 `Batch` 頁籤。
- 確認框：`Move players to {Level Name}? Players: {Valid}`。
- 送出後的訊息：`Import finished. Moved: {成功筆數}. Failed: {失敗筆數}.`。

**BO 欄位表**：

| 欄位 | 型別/精度 | 必填 | 說明 / enum / 邊界 |
|---|---|---|---|
| `Single` › `Username` | 文字 | 是 | 一個或多個 Username，用半形逗號分隔；placeholder `Enter usernames, separated by commas`。前端切開、每段去掉前後空白、略過空白段。每個 Username 完全比對、不分大小寫。按 `Check` 時沒有任何 Username，前端不呼叫預覽 API，顯示 `Enter a username.`。超過筆數上限時，前端不呼叫預覽 API，顯示 `Enter no more than {筆數上限} usernames.`。改了內容時前端清空預覽表。連按多次 `Check` 時只顯示最後一次的回應 |
| `Batch` › 上傳檔案 | `.csv`，UTF-8 | 是 | 副檔名不分大小寫。單獨的 `CR`（雙引號內或外）與欄位內換行都算格式錯誤。第一列解析出第一欄、去掉前後空白後是 `Username`（大小寫要相同），每列 1 欄，一列一個 Username。空白列略過。筆數上限與 `3.10 Batch Add` 相同。前端＋後端都要擋非 `.csv`。選新檔時前端先清空預覽表 |
| 預覽表 `Username` | 文字 | 唯讀 | 去掉前後空白後的值 |
| 預覽表 `Current Level` | 文字 | 唯讀 | 會員目前的 Payment Level 名稱。`DOES_NOT_EXIST`、`MULTIPLE_MATCHES` 時顯示 `-` |
| 預覽表 `Fail` | enum | 唯讀 | 依序判斷 `DOES_NOT_EXIST` → `MULTIPLE_MATCHES` → `DUPLICATED` → `ALREADY_IN_LEVEL`，套用第一個成立的；有效列空白。送出後的失敗另有 `UNKNOWN_ERROR` |

檔案整個不收的情況（後端依序套用第一個成立的）：

| 順序 | 情況 | 後端回應 | 前端顯示 |
|---|---|---|---|
| 1 | 副檔名不是 `.csv` | `400 FILE_TYPE_INVALID` | `Upload a .csv file.` |
| 2 | 檔案的原始位元組不是有效的 UTF-8（含 UTF-16 檔） | `400 FILE_FORMAT_INVALID` | `The file format is invalid. Use the example file.` |
| 3 | 檔案不符合 RFC 4180（例：雙引號沒有成對、單獨的 `CR`、雙引號內有換行） | `400 FILE_FORMAT_INVALID` | `The file format is invalid. Use the example file.` |
| 4 | 檔案沒有內容，或第一列的第一欄去掉前後空白後不是 `Username` | `400 FILE_FORMAT_INVALID` | `The file format is invalid. Use the example file.` |
| 5 | 有任何一列超過 1 欄 | `400 FILE_FORMAT_INVALID` | `The file format is invalid. Use the example file.` |
| 6 | 第一列正確，但沒有資料列 | `400 FILE_EMPTY` | `The file has no data.` |
| 7 | 資料列超過筆數上限 | `400 FILE_TOO_MANY_ROWS` | `The file has too many rows.` |

其他錯誤（兩支 API 共用）：

| 情況 | 後端回應 | 前端顯示 |
|---|---|---|
| 沒有 `3.4 › Edit`，或目標 Level 不是登入者在 `3.4` 看得到的 Level（含不存在、已刪除） | `403 FORBIDDEN` | `You cannot import players to this payment level.` |
| 請求欄位不符合 Spec 第 5 節（例：`usernames` 是空陣列） | `400 REQUEST_INVALID` | `The request is invalid.` |

- 兩支 API 的檢查順序：沒有 `3.4 › Edit`（`403`）→ 請求欄位，含互斥與空白元素（`400 REQUEST_INVALID`）→ 目標 Level 看不到（`403`）→ 檔案內容（`400 FILE_*`）。
- 匯入 API 回 `403` 或 `400` 時，前端關閉確認框，在對話框顯示上表文字，對話框保持開啟。

## 4. 資料模型

N/A —— 本案沒有新的資料表。匯入改的是會員既有的 Payment Level 欄位，與會員詳情改 Level 相同。異動紀錄寫進既有的會員異動紀錄。

## 5. 流程圖

![](https://guswei.github.io/betally-bo-mockup/payment-level-import/diagrams/payment_level_import_flow.png)

圖的原始檔：`payment_level_import_flow.mmd`。

```mermaid
flowchart TD
    A[財務進入 3.4 Payment Level] --> B{有 3.4 Edit 權限}
    B -- 否 --> X[前端不顯示 Import<br/>直接呼叫 API 回 403]
    B -- 是 --> C[某一列按 Import<br/>開在 Single 頁籤]
    C --> D{Single 或 Batch}
    D -- Single --> E{逗號切開後有 Username<br/>且不超過上限}
    E -- 否 --> Y1[顯示 Enter a username.<br/>或 Enter no more than ... usernames.<br/>不呼叫 API]
    E -- 是 --> P[呼叫預覽 API]
    D -- Batch --> G0{副檔名是 .csv}
    G0 -- 否 --> Y0[前端顯示 Upload a .csv file.<br/>不呼叫 API]
    G0 -- 是 --> P
    P --> K1{後端檢查：Edit 權限<br/>請求欄位<br/>目標 Level 看得到}
    K1 -- 否 --> X2[依序：無 Edit 回 403 FORBIDDEN<br/>欄位不合法回 400 REQUEST_INVALID<br/>Level 看不到回 403 FORBIDDEN<br/>不出預覽表]
    K1 -- 是 --> S{請求是 Batch}
    S -- 否 Single --> F
    S -- 是 --> G{檔案符合 CSV 規則<br/>且不超過上限}
    G -- 否 --> Y2[依整檔不收表回 400 FILE_*<br/>前端顯示對應文字<br/>不出預覽表]
    G -- 是 --> F[預覽表<br/>逐列判斷 Fail]
    F --> H{有有效列}
    H -- 否 --> Y3[Submit 不能按]
    H -- 是 --> I{確認框}
    I -- Cancel --> Y4[不呼叫匯入 API]
    I -- Confirm --> K2{後端檢查：Edit 權限<br/>請求欄位<br/>目標 Level 看得到}
    K2 -- 否 --> X3[依序：無 Edit 回 403 FORBIDDEN<br/>欄位不合法回 400 REQUEST_INVALID<br/>Level 看不到回 403 FORBIDDEN<br/>不改動會員，對話框顯示錯誤]
    K2 -- 是 --> J[逐個會員重新判斷<br/>每個會員一個交易]
    J --> M{有會員移動成功}
    M -- 否 --> Y5[不改動會員<br/>顯示 Moved: 0 與 Failed 筆數<br/>關閉對話框並重查列表]
    M -- 是 --> Z[成功的會員移到目標 Level<br/>兩邊 Player Count 更新<br/>寫異動紀錄<br/>顯示 Moved 與 Failed 筆數<br/>關閉對話框並重查列表]
    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef decision fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef fail fill:#fdecea,stroke:#c0392b,color:#7f1d1d
    classDef ok fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A,C,P,F,J step
    class B,D,E,G0,K1,S,G,H,I,K2,M decision
    class X,X2,X3,Y0,Y1,Y2,Y3,Y4,Y5 fail
    class Z ok
```

## 6. 選單位置

沿用現有，無新增。4-tier RBAC：沿用既有的角色權限設定，本案不新增權限項，用既有的 `3.4 › Edit`。資料範圍沿用 `3.4` 與 `2.1` 既有的範圍，本案不改動。

| 選單路徑 | 角色 / 權限 | 說明 |
|---|---|---|
| `3. Payment Management` › `3.4 Payment Level` | 有 `3.4 › Edit` 的角色 | 看得到並可以用 `Import`。只能匯入在 `2.1 Player List` 查得到的會員，到在 `3.4` 看得到的 Level |
| `3. Payment Management` › `3.4 Payment Level` | 沒有 `3.4 › Edit` 的角色 | 看不到 `Import`。直接呼叫 API 回 `403 FORBIDDEN` |

## 7. 驗收標準（AC）

| AC-ID | 對應 FR | 驗收條件 |
|---|---|---|
| AC-01 | FR-1 | 登入者有 `3.4 › Edit` 時，`3.4` 每一列的 `Actions` 欄有 `Import`，`Reset Level` 那一列也有 |
| AC-57 | FR-1 | `Import` 是 Material icon `group_add` 圖示按鈕；滑鼠移上去時，圖示下方顯示浮動字 `Import`，樣式與 `Edit` 圖示的浮動字相同 |
| AC-58 | FR-2 | 在 `Single` 輸入 `qa001, qa003,,qa005`，按 `Check`，預覽表出 3 列，順序是 `qa001`、`qa003`、`qa005`，空白段略過 |
| AC-59 | FR-2、FR-4 | 在 `Single` 輸入 `qa001,QA001`（同一個可見會員），按 `Check`，第二列 `Fail` 是 `DUPLICATED` |
| AC-60（負向） | FR-2 | 在 `Single` 輸入的 Username 切開後比筆數上限多 1 筆，按 `Check` 時，前端不得呼叫預覽 API，欄位顯示 `Enter no more than {筆數上限} usernames.` |
| AC-61 | FR-2、FR-5 | 在 `Single` 輸入 2 個有效、1 個查不到的 Username，按 `Check` 後 `Submit` 可以按；送出後 2 個會員移到目標 Level，前端顯示 `Moved: 2. Failed: 0.` |
| AC-02 | FR-1 | 按某一列的 `Import`，開啟 `Import Players` 對話框，標題是 `Import Players — {這一列的 Level 名稱}`，停在 `Single` 頁籤 |
| AC-03（負向） | FR-1、FR-7 | 登入者沒有 `3.4 › Edit` 時，`3.4` 列表不得顯示 `Import` |
| AC-04 | FR-2、FR-4 | 在 `Single` 輸入一個可見、只比對到一個會員、目前在別的 Level 的 Username，按 `Check`，預覽表出一列，`Current Level` 是會員目前的 Level，`Fail` 空白，`Submit` 可以按 |
| AC-05（負向） | FR-2 | `Single` 的輸入用半形逗號切開後沒有任何 Username（例：空白、只有空白、`, ,`）、財務按 `Check` 時，前端不得呼叫預覽 API，欄位顯示 `Enter a username.` |
| AC-06（負向） | FR-2 | `Single` 按 `Check` 後改了 `Username`，預覽表清空，`Submit` 不能按 |
| AC-07 | FR-4 | 可見範圍只有一個會員 `qa001`、目前在別的 Level 時，輸入前後各有一個空白的 `QA001` 按 `Check`，預覽表比對到 `qa001` |
| AC-08 | FR-3 | 按 `Download Example`，下載 `payment_level_import_example.csv`，內容只有標題列 `Username` |
| AC-09 | FR-3 | 上傳符合 CSV 規則的檔案，出現預覽表，`Total` 等於資料列數（不含空白列） |
| AC-10 | FR-3 | 上傳檔頭有 UTF-8 BOM、其餘符合規則的檔案，出現預覽表 |
| AC-11 | FR-3 | 在 `Batch` 按 `Export CSV`，下載 `payment_level_import_preview.csv`，解析回來的列數、欄數與欄值都與預覽表相同 |
| AC-12（負向） | FR-3 | `Single` 頁籤不得顯示 `Export CSV` |
| AC-13（負向） | FR-3 | 在 `Batch` 選副檔名不是 `.csv` 的檔案時，前端顯示 `Upload a .csv file.`，不呼叫預覽 API，不出預覽表 |
| AC-14（負向） | FR-3 | 上傳 `.csv`、每列 1 欄、第一列是 `username`（大小寫不同）的檔案時，後端回 `400 FILE_FORMAT_INVALID`，前端顯示 `The file format is invalid. Use the example file.`，不出預覽表 |
| AC-15（負向） | FR-3 | 上傳 `.csv`、第一列是 `Username`、第二列是 `qa001,LEVEL 2`（2 欄）的檔案時，後端回 `400 FILE_FORMAT_INVALID`，前端顯示 `The file format is invalid. Use the example file.`，不出預覽表 |
| AC-16（負向） | FR-3 | 上傳 `.csv`、只有一列 `Username`、沒有資料列的檔案時，後端回 `400 FILE_EMPTY`，前端顯示 `The file has no data.`，不出預覽表 |
| AC-17（負向） | FR-3 | 上傳 `.csv`、格式正確、資料列比筆數上限多 1 筆的檔案時，後端回 `400 FILE_TOO_MANY_ROWS`，前端顯示 `The file has too many rows.`，不出預覽表 |
| AC-18 | FR-3 | 上傳 `.csv`、格式正確、資料列等於筆數上限的檔案時，出現預覽表 |
| AC-19 | FR-4 | 可見的會員裡比對不到這個 Username 時，這一列 `Fail` 是 `DOES_NOT_EXIST`，`Current Level` 是 `-` |
| AC-20 | FR-4 | 可見、只比對到一個會員的 Username 在檔案出現兩次（大小寫不同也算）時，第一次的列照常判斷，第二次的列 `Fail` 是 `DUPLICATED` |
| AC-21 | FR-4 | 比對不到的 Username 在檔案出現兩次時，兩列都是 `DOES_NOT_EXIST` |
| AC-22 | FR-4 | 可見、只比對到一個會員、只出現一次、目前就在目標 Level 的 Username，這一列 `Fail` 是 `ALREADY_IN_LEVEL` |
| AC-23 | FR-4 | 可見、只比對到一個會員、帳號是停用或封鎖、目前在別的 Level、只出現一次的 Username，這一列是有效列 |
| AC-24 | FR-4 | 預覽表上方的 `Total`、`Valid`、`Failed` 與表中列數相符 |
| AC-25 | FR-5 | 按 `Submit` 跳確認框 `Move players to {Level Name}? Players: {Valid}`；按 `Cancel` 不呼叫匯入 API，任何會員都不變 |
| AC-26 | FR-5 | 按 `Confirm` 後，匯入 API 的 `usernames` 只包含預覽表的有效列，筆數等於 `Valid`；後端重新判斷仍是有效、而且交易成功的會員，Payment Level 改成目標 Level |
| AC-27 | FR-5 | 匯入後，每移動一個會員，目標 Level 的 `Player Count` 加 1，會員原本 Level 的 `Player Count` 減 1 |
| AC-28 | FR-5 | 匯入 API 回 `200` 時，前端顯示 `Import finished. Moved: {成功筆數}. Failed: {失敗筆數}.`，關閉對話框並重新查詢列表 |
| AC-29（負向） | FR-5 | 預覽表沒有有效列時，`Submit` 不能按 |
| AC-30（負向） | FR-5 | 預覽後、送出前，有效列的會員被別人移到目標 Level，而且送出時這個 Username 仍只比對到這個會員時，送出後後端不改動這個會員、不寫紀錄，`failures` 這筆是 `ALREADY_IN_LEVEL` |
| AC-31（負向） | FR-5 | 預覽後、送出前，有效列的會員被刪除，而且送出時沒有其他可見會員比對到這個 Username 時，送出後後端不改動任何會員，`failures` 這筆是 `DOES_NOT_EXIST` |
| AC-32（負向） | FR-5 | 預覽後、送出前，全部有效列都變成失敗列時，送出後前端顯示 `Moved: 0`，任何會員都不變 |
| AC-33（負向） | FR-5 | 會員原本不在目標 Level，兩個請求同時把這個會員移到同一個目標 Level，各帶這個 Username 一次。先處理的請求交易成功、後處理時會員仍可見且只比對到一個時，這個會員只移動一次、只寫一筆紀錄，兩邊 `Player Count` 只變動一次；後處理的請求這筆是 `ALREADY_IN_LEVEL` |
| AC-34（負向） | FR-5 | 會員已在目標 Level、沒有被其他操作移走時，再送一次同一份名單，後端不得改動會員，不得寫異動紀錄 |
| AC-35 | FR-6 | 每個被移動的會員，在既有的會員異動紀錄有一筆：操作者、時間、原 Level、新 Level |
| AC-36（負向） | FR-7 | 沒有 `3.4 › Edit` 的使用者直接呼叫預覽 API 或匯入 API 時，後端回 `403 FORBIDDEN`，不回預覽表，不改動會員 |
| AC-37（負向） | FR-7 | 有 `3.4 › Edit` 的使用者直接呼叫預覽 API 或匯入 API、請求欄位合法、帶在 `3.4` 看不到的 Level（其他代理的、已刪除的、不存在的 id）時，後端回 `403 FORBIDDEN`，不回預覽表，不改動會員 |
| AC-38（負向） | FR-5 | 有 `3.4 › Edit` 的使用者直接呼叫匯入 API、帶可見的 Level、`usernames` 是空陣列或超過筆數上限時，後端回 `400 REQUEST_INVALID`，不改動會員 |
| AC-39（負向） | FR-7 | 有 `3.4 › Edit` 的使用者帶可見的 Level，直接呼叫預覽 API、帶在 `2.1` 查不到的會員 Username 時，這一列是 `DOES_NOT_EXIST`；呼叫匯入 API 帶這個 Username 時，後端不改動這個會員，`failures` 這筆是 `DOES_NOT_EXIST` |
| AC-40（負向） | FR-8 | 匯入後，後端不得在會員上新增讓自動分級跳過的標記；會員詳情仍可以單筆改這個會員的 Level |
| AC-41 | FR-4 | 可見的會員裡有 2 個（含）以上比對到同一個 Username 時，這一列 `Fail` 是 `MULTIPLE_MATCHES`，`Current Level` 是 `-`；按 `Confirm` 時這個 Username 不在匯入 API 的 `usernames` 內 |
| AC-42（負向） | FR-5 | 送出兩個有效會員。第一個會員寫異動紀錄失敗時，第一個會員的 Level、兩邊 `Player Count`、異動紀錄都不變，`failures` 這筆是 `UNKNOWN_ERROR`。第二個會員重新判斷仍有效、交易成功時，照常移動 |
| AC-43 | FR-5 | 會員原本在 Level A。兩個請求同時把這個會員分別移到 Level B、Level C，兩個交易都成功時，會員最後在後處理的那個 Level。兩個請求各寫一筆紀錄。A、B、C 的 `Player Count` 與會員最後所在位置相符 |
| AC-44（負向） | FR-3 | 上傳 `.csv`、第一列是 `Username`、第二列是 `"qa001`（雙引號沒有成對）的檔案時，後端回 `400 FILE_FORMAT_INVALID`，不出預覽表 |
| AC-45（負向） | FR-3 | 有 `3.4 › Edit` 的使用者直接呼叫預覽 API、帶可見的 Level、副檔名不是 `.csv` 的檔案時，後端回 `400 FILE_TYPE_INVALID` |
| AC-46（負向） | FR-2、FR-3 | 有 `3.4 › Edit` 的使用者直接呼叫預覽 API、帶可見的 Level、同時帶 `usernames` 與 `file` 時，後端回 `400 REQUEST_INVALID` |
| AC-47（負向） | FR-3 | `Batch` 已有預覽表時，選新檔案的當下，預覽表清空、`Submit` 不能按；前一個檔案的預覽結果之後回來也不得顯示 |
| AC-48 | FR-3 | 上傳副檔名是 `.CSV`（大寫）、其餘符合規則的檔案時，出現預覽表 |
| AC-49（負向） | FR-5、FR-7 | 預覽後、送出前，目標 Level 被刪除時，按 `Confirm` 後後端回 `403 FORBIDDEN`，前端在對話框顯示 `You cannot import players to this payment level.`，不改動會員 |
| AC-50（負向） | FR-7 | 有 `3.4 › Edit` 的使用者直接呼叫匯入 API、帶看不到的 Level、`usernames` 是空陣列時，後端回 `400 REQUEST_INVALID`（欄位檢查在 Level 檢查之前） |
| AC-51（負向） | FR-3 | 上傳 `.csv`、標題列正確、資料列含不合法 UTF-8 位元組的檔案時，後端回 `400 FILE_FORMAT_INVALID`，不出預覽表 |
| AC-52（負向） | FR-3 | 上傳 `.csv`、標題列正確、資料列含單獨的 `CR`（例：`qa` `CR` `001`）的檔案時，後端回 `400 FILE_FORMAT_INVALID`，不出預覽表 |
| AC-53（負向） | FR-2 | `Single` 先輸入 `qa001` 按 `Check`，回應回來前改成 `qa003` 再按 `Check`。第二次按 `Check` 之後，`qa001` 的回應不論早於或晚於 `qa003` 的回應回來，前端都不得顯示；預覽表只顯示 `qa003` |
| AC-54（負向） | FR-5 | 有 `3.4 › Edit` 的使用者直接呼叫匯入 API、帶可見的 Level、`usernames` 是 `["missing", "MISSING"]`（都查不到）時，回應 `successCount` 是 0、`failedCount` 是 2，`failures` 有 2 筆 `DOES_NOT_EXIST` |
| AC-55 | FR-3 | 上傳 `.csv`、第一列是前後各有一個空白的 `Username`、其餘符合規則的檔案時，出現預覽表 |
| AC-56（負向） | FR-3 | 上傳 UTF-16 編碼（有 BOM）的 `.csv` 時，後端回 `400 FILE_FORMAT_INVALID`，不出預覽表 |

## 8. 非功能需求（NFR）

| NFR-ID | 類別 | 需求 |
|---|---|---|
| NFR-REL | 可靠性 | 會員詳情單筆改 Level、自動分級、`3.4` 既有功能行為不變。每個會員的 Level、兩邊 `Player Count`、異動紀錄在同一個交易內生效。一個會員失敗不影響其他會員。同一個會員同時出現在兩個請求時，後端一次只處理一個 |
| NFR-DATA | 金額/資料精度 | 本案不新增也不改動金額欄位。`3.4` 的金額門檻沿用 `DECIMAL(18,2)`，禁用 float |

## 9. 假設與限制（ASM / CST）

| ID | 內容 |
|---|---|
| ASM-1 | 筆數上限沿用 `3.10 Batch Add` 的上限。前端程式碼看不到這個值，請 RD 提供確切數字 |
| ASM-2 | 假設既有的會員異動紀錄有地方記 Payment Level 的變動。請 RD 確認紀錄的位置；沒有時，請 RD 提出要寫在哪裡 |
| ASM-3 | 匯入不加鎖定，照現有自動分級規則運作。請 RD 說明自動分級的觸發時機，以及手動改過 Level 的會員會不會被下一次自動分級改走 |
| ASM-4 | 請 RD 說明 `Freeze Period` 的意思，以及它對匯入的會員有沒有作用 |
| CST-1 | 不改自動分級規則、`3.4` 的新增／編輯／排序／重置、會員詳情單筆改 Level、`3.4` 與 `2.1` 的資料範圍 |
| CST-2 | 不做批次移出、不做匯入歷史頁、不收 Excel 檔 |
