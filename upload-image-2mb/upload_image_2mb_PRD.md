# PRD：玩家前台上傳圖片：壓縮後上限 2MB

*版本*：v1.2（2026-12-08）　*類型*：功能變更　*負責*：PM／RD

*Mockup*： [玩家前台 Deposit／KYC](https://guswei.github.io/betally-bo-mockup/upload-image-2mb/upload_image_2mb_mockup.html) ；操作示範影片 [upload_image_2mb_demo.mp4](https://guswei.github.io/betally-bo-mockup/upload-image-2mb/upload_image_2mb_demo.mp4)

*相關*：Redmine #25701；本案 Spec `upload_image_2mb_spec.md`

## 1. 需求背景

客戶要求玩家前台上傳圖片的上限改為 2MB。後端的上限已是 2MB，前端的超過大小提示卻仍寫死 `Upload file size must be less than 1MB`，而且沒有多國語系。KYC 上傳框的提示 `KYC.UPLOAD_FILE_HINT` 現值是 `Support JPG, PNG, Maximum 1MB`，存款上傳框沒有提示。

本案讓前端在上傳前壓縮圖片，再檢查壓縮後的大小。超過時顯示 i18n 訊息。套用在建立存款單、建單後補傳、KYC 三個上傳點，Web/H5、iOS App、Android App 都要改。後端的上限不改。

### 成功指標

N/A —— 本案改提示文字與上傳前的處理，現況沒有「因檔案過大上傳失敗」的統計可比較。

## 2. 核心功能變更

| # | 變更 (FR) | 說明 |
|---|---|---|
| FR-1 | 選檔與格式檢查 | 三個上傳點的支援格式是 JPG、PNG、WebP。Web/H5 設 `accept=".jpg,.jpeg,.png,.webp"`。原檔不是支援格式時，前端不放進上傳欄位，也不顯示訊息 |
| FR-2 | 上傳前壓縮 | 圖片長邊大於 2048px 時，前端等比例縮到長邊 2048px；長邊不大於 2048px 時不縮。前端以品質 0.8 輸出 WebP。沒有輸出 WebP 時，前端改以品質 0.8 輸出 JPEG。JPEG 也沒有輸出、圖片無法解碼、或原生 App 無法縮圖時，輸出檔是原檔。Web/H5、iOS App、Android App 相同 |
| FR-3 | 壓縮後大小檢查 | 輸出檔大於 `2,097,152` bytes 時，前端顯示對話框，不放進上傳欄位。輸出檔不大於 `2,097,152` bytes 時，前端放進上傳欄位：可解碼時顯示預覽與 `×`，無法解碼時顯示原檔檔名與 `×`。送出時上傳輸出檔。被擋下時，上傳框維持選檔前的內容 |
| FR-4 | 超過大小的訊息改用 i18n | 存款兩處用 `PAYMENT.UPLOAD_FILE_TOO_LARGE`，KYC 用 `KYC.UPLOAD_FILE_TOO_LARGE`，`{0}` 帶入 `2MB` |
| FR-5 | 上傳框提示改用 i18n | 存款兩處新增 `PAYMENT.UPLOAD_FILE_HINT`，KYC 的 `KYC.UPLOAD_FILE_HINT` 改值，`{0}` 帶入 `2MB` |
| FR-6 | 後端收檔格式 | 三支上傳 API 都接受 `image/webp`、`image/jpeg`、`image/png`。後端確認 Agent BO、Admin BO 的存款審單頁與 KYC 審核頁能顯示 WebP 附圖；不能顯示時向 PM 回報 |
| FR-7 | 系統訊息 `100090015` | 三支上傳 API 至少一支超過大小時回 `100090015`，而且沒有其他上限 1MB 的 API 回這個碼時，後端把 EN 值的 `1 MB` 改成 `2 MB`。至少一支回這個碼、而且有其他上限 1MB 的 API 共用時，後端不改 EN 值，向 PM 回報共用的 API。三支都不回時不改 |

範圍：玩家前台 `/management/deposit`（建立存款單）、建單成功後的結果頁（補傳）、`/management/kyc`；Web/H5、iOS App、Android App；i18n 頁的 PC、MOBILE 頁籤，以及觸發 FR-7 時的 SYSTEM MESSAGE 頁籤。OUT：後端大小上限、已上傳的舊圖、Agent BO 與 Admin BO 的上傳、HEIC 與 GIF、上傳時機與 API 路徑、KYC 頁的欄位設定。

## 3. 介面設計

Mockup： [玩家前台 Deposit／KYC](https://guswei.github.io/betally-bo-mockup/upload-image-2mb/upload_image_2mb_mockup.html) 。只有標 `NEW` 的地方是本案改動。Mockup 的 `compress()` 是 Web/H5 的參考實作。重點：

- `Deposit`：`Upload Bukti Transfer` 下方新增提示。選檔後先檢查格式、壓縮，再檢查大小。可以上傳時顯示預覽，超過時顯示對話框。
- `Deposit Result`：建單成功後的補傳，行為與 `Deposit` 相同。
- `KYC`：上傳框的提示改值，格式檢查、壓縮與大小檢查與存款相同。
- 對話框沿用現行樣式（紅色驚嘆號、訊息、`Ok`），訊息改用 i18n。
- `i18n` 頁籤列出四個 key 的 13 種語系譯文。

*BO 欄位表*：N/A —— 本案改玩家前台的上傳欄位，不改 BO 欄位。前台上傳欄位的規則：

| 欄位 | 型別/精度 | 必填 | 說明 / enum / 邊界 |
|---|---|---|---|
| 建立存款單 `Upload Bukti Transfer` | 圖片檔 | 否（不改） | 格式 JPG、PNG、WebP。上傳輸出檔。輸出檔大於 `2,097,152` bytes 時前端擋下；後端上限 2MB 不改 |
| 補傳 `Upload Bukti Transfer` | 圖片檔 | 否（不改） | 同上 |
| KYC 上傳框 | 圖片檔 | 依 KYC 設定（不改） | 同上 |

## 4. 資料模型

N/A —— 本案無 schema 變更。上傳 API 收到的檔案格式多了 `image/webp`。

## 5. 流程圖

![](https://guswei.github.io/betally-bo-mockup/upload-image-2mb/diagrams/upload_image_2mb_flow.png)

```mermaid
flowchart TD
    A[玩家在上傳點選檔<br/>建立存款單／補傳／KYC] --> S{原檔是 JPG、PNG、WebP}
    S -- 否 --> Z[不放進上傳欄位<br/>不顯示訊息]
    S -- 是 --> C{圖片能解碼}
    C -- 否 --> O[輸出檔 = 原檔]
    C -- 是 --> N{原生 App 能縮圖<br/>Web/H5、WebView 一律是}
    N -- 否 --> O
    N -- 是 --> D[長邊大於 2048px 時<br/>等比例縮到 2048px]
    D --> K{縮圖、繪圖成功}
    K -- 否 --> O
    K -- 是 --> E[以品質 0.8 輸出 WebP]
    E --> F{有輸出 WebP<br/>編碼丟出例外算沒有}
    F -- 否 --> G[改以品質 0.8 輸出 JPEG<br/>iOS Safari／WKWebView／無 WebP 編碼器的 App]
    G --> J{有輸出 JPEG}
    J -- 否 --> O
    J -- 是 --> H
    F -- 是 --> H{輸出檔大於 2,097,152 bytes}
    O --> H
    H -- 是 --> X[顯示對話框<br/>存款兩處 PAYMENT.UPLOAD_FILE_TOO_LARGE<br/>KYC KYC.UPLOAD_FILE_TOO_LARGE<br/>上傳框維持選檔前的內容]
    H -- 否 --> P[放進上傳欄位<br/>可解碼：預覽與 ×<br/>無法解碼：原檔檔名與 ×<br/>送出時上傳輸出檔]
    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef decision fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef fail fill:#fdecea,stroke:#c0392b,color:#7f1d1d
    classDef ok fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A,O,D,E,G step
    class S,C,N,K,F,J,H decision
    class X,Z fail
    class P ok
```

## 6. 選單位置

沿用現有，無新增。玩家前台不適用 4-tier 權限，登入的玩家本人可以上傳。

| 選單路徑 | 角色 / 權限 | 說明 |
|---|---|---|
| `Pusat Transaksi` › `Deposit` | 登入的玩家 | 建立存款單與建單後補傳 |
| `Pusat Akun` › KYC（`/management/kyc`） | 登入的玩家 | KYC 上傳 |

## 7. 驗收標準（AC）

| AC-ID | 對應 FR | 驗收條件 |
|---|---|---|
| AC-01 | FR-1 | Web/H5 三個上傳點的 `input` 是 `accept=".jpg,.jpeg,.png,.webp"` |
| AC-02 | FR-1 | 三個上傳點選 WebP 圖片，輸出檔不大於 `2,097,152` bytes 時，前端放進上傳欄位 |
| AC-03（負向） | FR-1 | 三個上傳點選 GIF 或 HEIC 檔時，前端不放進上傳欄位，不顯示訊息，上傳欄位維持選檔前的內容 |
| AC-04 | FR-2 | Chrome 上選可解碼、長邊大於 2048px 的 PNG，輸出 WebP 成功、輸出檔不大於 `2,097,152` bytes 時，上傳的輸出檔長邊是 2048px |
| AC-05 | FR-2 | Chrome 上選可解碼、長邊不大於 2048px 的 PNG，輸出 WebP 成功、輸出檔不大於 `2,097,152` bytes 時，上傳的輸出檔寬高與原圖相同 |
| AC-06 | FR-2 | Chrome 上選可解碼的 JPG，輸出 WebP 成功、輸出檔不大於 `2,097,152` bytes 時，上傳的輸出檔是 `image/webp`，副檔名是 `.webp` |
| AC-07 | FR-2 | iOS Safari 上選可解碼的 PNG，沒有輸出 WebP、輸出 JPEG 成功、輸出檔不大於 `2,097,152` bytes 時，上傳的輸出檔是 `image/jpeg`，副檔名是 `.jpg` |
| AC-08 | FR-2 | 選 MIME 是 `image/jpeg`、無法解碼、不大於 `2,097,152` bytes 的檔案時，上傳框顯示原檔檔名，上傳的輸出檔與原檔逐位元組相同 |
| AC-09 | FR-3 | 原檔大於 2MB、輸出檔不大於 `2,097,152` bytes 時，前端顯示預覽，送出後上傳成功 |
| AC-10（負向） | FR-3 | 輸出檔大於 `2,097,152` bytes 時，前端顯示對話框，上傳框維持選檔前的內容 |
| AC-11（負向） | FR-3 | 選 MIME 是 `image/jpeg`、無法解碼、`2,097,153` bytes 的檔案時，前端顯示對話框，上傳框維持選檔前的內容 |
| AC-12 | FR-3 | 選 MIME 是 `image/jpeg`、無法解碼、`2,097,152` bytes 的檔案時，前端放進上傳欄位 |
| AC-13（負向） | FR-3 | 建立存款單、建單後補傳、KYC 三處被前端擋下的檔案，送出時請求不含該檔 |
| AC-14 | FR-4 | 語系是 ID、存款兩處的輸出檔大於 `2,097,152` bytes 時，對話框顯示 `Ukuran file terlalu besar. Ukuran maksimal adalah 2MB.` |
| AC-15 | FR-4 | 語系是 EN、KYC 的輸出檔大於 `2,097,152` bytes 時，對話框顯示 `The file is too large. The maximum file size is 2MB.` |
| AC-16（負向） | FR-4 | 三個上傳點都不得再顯示 `Upload file size must be less than 1MB` |
| AC-17 | FR-4 | 玩家按對話框的 `Ok` 或 `×` 時，對話框關閉 |
| AC-18 | FR-5 | 語系是 EN 時，存款兩處上傳框下方與 KYC 上傳框的提示是 `Support JPG, PNG, WebP, Maximum 2MB` |
| AC-19（負向） | FR-5 | 三個上傳點都不得再顯示 `Maximum 1MB` |
| AC-20 | FR-4、FR-5 | i18n 頁 PC 與 MOBILE 頁籤的四個 key 都有 13 種語系的值，與 Spec 第 7 節相同 |
| AC-21 | FR-6 | 三支上傳 API 各送一次不大於 2MB 的 `image/webp`、`image/jpeg`、`image/png`（共 9 次）時，每次都回應成功，保存的檔案與請求內的輸出檔逐位元組相同 |
| AC-22 | FR-7 | 三支上傳 API 以超過大小的檔案請求，至少一支回 `100090015`，而且沒有其他上限 1MB 的 API 回這個碼時，SYSTEM MESSAGE 的 EN 值是 `File exceeded 2 MB, please compress the file and upload again.` |
| AC-23 | FR-7 | 三支上傳 API 以超過大小的檔案請求，都不回 `100090015` 時，SYSTEM MESSAGE 的 EN 值維持 `File exceeded 1 MB, please compress the file and upload again.` |
| AC-24 | FR-7 | 三支上傳 API 以超過大小的檔案請求，至少一支回 `100090015`，而且有其他上限 1MB 的 API 回這個碼時，EN 值維持 1 MB，後端向 PM 回報共用的 API |
| AC-25 | FR-6 | 後端把 Agent BO、Admin BO 的存款審單頁與 KYC 審核頁能否顯示 WebP 附圖的檢查結果交給 PM，三頁各有一筆結果 |

## 8. 非功能需求（NFR）

| NFR-ID | 類別 | 需求 |
|---|---|---|
| NFR-REL | 可靠性 | 上傳 API、上傳時機與建立存款單的流程不變。前端壓縮失敗時改用原檔。輸出檔退回原檔、而且原檔不大於 `2,097,152` bytes 時，玩家可以上傳 |
| NFR-DATA | 金額/資料精度 | N/A —— 本案不改金額。存款金額欄位不改，仍是 `DECIMAL(18,2)`。圖片品質 0.8、縮小門檻長邊 2048px 是固定值 |

## 9. 假設與限制（ASM / CST）

| ID | 內容 |
|---|---|
| ASM-1 | 閘道以整個序列化後的 multipart 請求內容計量；三個上傳點附上 `2,097,152` bytes 的檔案時，整個請求內容（含分隔符、各段標頭、其他欄位）不超過閘道上限；IT 確認 |
| ASM-2 | Agent BO、Admin BO 的存款審單頁與 KYC 審核頁能顯示 WebP 附圖；後端 RD 依 FR-6 確認 |
| ASM-3 | App 的三個上傳點是 WebView 時，照 Web/H5 的做法 |
| ASM-4 | 後端 RD 依 FR-7 查 `100090015` 的使用範圍後處理 |
| CST-1 | 大小上限是 `2,097,152` bytes，前端與後端相同 |
| CST-2 | 後端大小上限不改 |
| CST-3 | 上傳時機、上傳 API 路徑與 KYC 頁的欄位設定不改 |
