# 玩家前台上傳圖片：壓縮後上限 2MB（RD 開發 Spec）

- 版本：v1.2（2026-12-08）
- 需求單：Redmine #25701
- Mockup：`upload_image_2mb_mockup.html`

## 1. 背景與範圍

客戶要求玩家前台上傳圖片的上限改為 2MB。後端的上限已是 2MB。前端的超過大小提示仍寫死 `Upload file size must be less than 1MB`，也沒有多國語系。

本需求讓前端先壓縮圖片，再檢查壓縮後的大小，超過時顯示 i18n 訊息。套用在下列三個上傳點：

| 上傳點 | 頁面 | 前端元件（Web） | 上傳 API |
|---|---|---|---|
| 建立存款單 | `/management/deposit` | `ole-by-nx-deposit-slip-upload` | 建立存款單 API（不改） |
| 建單後補傳 | 建立存款單成功後的結果頁 | 結果頁的 `Upload Bukti Transfer` | `player-service/s/upload-deposit-info`（不改） |
| KYC | `/management/kyc` | `ole-by-nx-kyc-image-upload` | KYC 上傳 API（不改） |

三個上傳點在 Web/H5、iOS App、Android App 都要改。

## 2. 名詞

| 名詞 | 意思 |
|---|---|
| 上傳點 | 第 1 節表格列出的三處：建立存款單、建單後補傳、KYC |
| 支援格式 | JPG、PNG、WebP（MIME `image/jpeg`、`image/png`、`image/webp`） |
| 輸出檔 | 前端處理後要上傳的檔案。前端沒有產生新檔時，輸出檔就是原檔 |
| 大小上限 | `2,097,152` bytes（2 × 1024 × 1024） |

## 3. 選檔與格式檢查（前端（Web/H5、App））

- Web/H5 三個上傳點的 `input` 設 `accept=".jpg,.jpeg,.png,.webp"`。
- 建立存款單的現況是 `accept=".jpg,.png"`。KYC 的現況是空字串（不限格式）。
- 玩家選檔後，前端先檢查格式。
- 原檔不是支援格式時，前端不放進上傳欄位，也不顯示訊息。
- 原檔不是支援格式時，上傳欄位維持選檔前的內容。
- Web/H5 依原檔的 MIME 判斷格式；MIME 是空字串時，依副檔名判斷（`.jpg`、`.jpeg`、`.png`、`.webp`，不分大小寫）。

## 4. 上傳框提示（前端（Web/H5、App））

| 上傳點 | 提示的位置 | i18n key |
|---|---|---|
| 建立存款單 | 上傳框下方 | `PAYMENT.UPLOAD_FILE_HINT`（新增） |
| 建單後補傳 | 上傳框下方 | `PAYMENT.UPLOAD_FILE_HINT`（新增） |
| KYC | 上傳框內，`Upload File` 下方（現行位置） | `KYC.UPLOAD_FILE_HINT`（改值） |

- `{0}` 由前端帶入 `2MB`。
- `KYC.UPLOAD_FILE_HINT` 在 i18n 頁已有 key，現值是 `Support JPG, PNG, Maximum 1MB`。

## 5. 壓縮與大小檢查（前端（Web/H5、App））

原檔是支援格式時，前端依序做下列步驟：

1. 圖片無法解碼時，輸出檔是原檔，前端跳到第 7 步。
2. 圖片長邊大於 2048px 時，前端等比例縮到長邊 2048px。縮小後的寬與高都不小於 1px。縮圖或繪圖丟出例外時，輸出檔是原檔，前端跳到第 7 步。
3. 圖片長邊不大於 2048px 時，前端不縮小。
4. 前端以品質 0.8 輸出 WebP。
5. 第 4 步沒有輸出 WebP 時，前端改以品質 0.8 輸出 JPEG。
6. 第 5 步也沒有輸出 JPEG 時，輸出檔是原檔。
7. 輸出檔大於大小上限時，前端顯示超過大小的對話框（第 6 節），不放進上傳欄位。
8. 輸出檔不大於大小上限時，前端把輸出檔放進上傳欄位。
9. 送出時，前端上傳輸出檔。

第 4、5 步的「沒有輸出」包含下列情況：編碼器回傳空值、輸出格式不是要求的格式、編碼時丟出例外。

各端的做法：

| 端 | 第 2、3 步 | 第 4 步 | 判斷有沒有輸出 WebP |
|---|---|---|---|
| Web/H5 | `canvas` 縮圖 | `canvas.toBlob(cb, 'image/webp', 0.8)` | 回傳的 `blob` 不是 `null`，而且 `blob.type === 'image/webp'`。iOS Safari 與 WKWebView 會輸出 PNG，要走第 5 步 |
| iOS App（原生） | 系統 API 縮圖 | 用 App 採用的 WebP 編碼器輸出。沒有採用 WebP 編碼器時，直接走第 5 步 | 編碼器回傳的資料不是空的 |
| Android App（原生） | 系統 API 縮圖 | API 30（含）以上用 `Bitmap.CompressFormat.WEBP_LOSSY`，品質 80。API 小於 30 用 `Bitmap.CompressFormat.WEBP`，品質 80 | `Bitmap.compress` 回傳 `true` |

- Web/H5 第 5 步的判斷：`blob` 不是 `null`，而且 `blob.type === 'image/jpeg'`。
- 原生 App 無法縮圖時，輸出檔是原檔，前端跳到第 7 步。Web/H5 與 WebView 一律走第 2、3 步。
- App 的三個上傳點（建立存款單、建單後補傳、KYC）是 WebView 時，照 Web/H5 的做法。

### 5.1 輸出檔的檔名與 MIME

| 輸出檔 | 檔名 | MIME |
|---|---|---|
| WebP | 原檔主檔名＋`.webp` | `image/webp` |
| JPEG | 原檔主檔名＋`.jpg` | `image/jpeg` |
| 原檔，原檔 MIME 不是空字串 | 原檔檔名 | 原檔 MIME |
| 原檔，原檔 MIME 是空字串 | 原檔檔名 | 依副檔名：`.jpg`、`.jpeg` 是 `image/jpeg`；`.png` 是 `image/png`；`.webp` 是 `image/webp` |

- Web/H5 用 `new File([資料], 檔名, { type: MIME })` 包成檔案，再放進 `FormData`。

### 5.2 上傳框的顯示

| 輸出檔放進上傳欄位時 | 上傳框顯示 |
|---|---|
| 圖片可以解碼 | 輸出檔的預覽圖與 `×` |
| 圖片無法解碼 | 原檔檔名與 `×` |

- 前端在大小檢查通過後才更新上傳框。被擋下時，上傳框維持選檔前的內容。
- 玩家按 `×` 時，前端清空上傳欄位。

### 5.3 連續選檔

- 玩家在同一個上傳框連續選檔時，前端只採用最後一次選檔的結果。最後一次選的檔不是支援格式時，前端不採用任何一次的結果。
- 較早的選檔處理完時，前端不更新上傳欄位，也不顯示對話框。

Mockup 的 `compress()` 與 `wire()` 函式是 Web/H5 的參考實作。

## 6. 超過大小的對話框（前端（Web/H5、App））

- 對話框沿用現行樣式：紅色驚嘆號圖示、訊息、`Ok` 按鈕。
- 訊息改用 i18n，不再寫死。
- `{0}` 由前端帶入 `2MB`。

| 上傳點 | i18n key |
|---|---|
| 建立存款單、建單後補傳 | `PAYMENT.UPLOAD_FILE_TOO_LARGE`（新增） |
| KYC | `KYC.UPLOAD_FILE_TOO_LARGE`（新增） |

- 玩家按 `Ok` 或右上的 `×` 時，前端關閉對話框。
- 關閉後，上傳欄位維持選檔前的內容。

## 7. i18n 譯文

前端在 `https://i18n.ogp99.xyz/` 的 PC 與 MOBILE 兩個頁籤寫入下列 key。

`PAYMENT.UPLOAD_FILE_TOO_LARGE`、`KYC.UPLOAD_FILE_TOO_LARGE`（兩個 key 的值相同）：

| 語系 | 值 |
|---|---|
| EN | The file is too large. The maximum file size is {0}. |
| ES | El archivo es demasiado grande. El tamaño máximo es {0}. |
| HI | फ़ाइल बहुत बड़ी है। अधिकतम आकार {0} है। |
| HK | 檔案過大，大小上限為 {0}。 |
| ID | Ukuran file terlalu besar. Ukuran maksimal adalah {0}. |
| JP | ファイルサイズが大きすぎます。最大サイズは {0} です。 |
| KR | 파일이 너무 큽니다. 최대 크기는 {0}입니다. |
| PT | O arquivo é muito grande. O tamanho máximo é {0}. |
| TH | ไฟล์มีขนาดใหญ่เกินไป ขนาดสูงสุดคือ {0} |
| TL | Masyadong malaki ang file. Ang maximum na laki ay {0}. |
| VI | Tệp quá lớn. Kích thước tối đa là {0}. |
| ZH | 文件过大，大小上限为 {0}。 |
| MY | ဖိုင်အရွယ်အစား ကြီးလွန်းပါသည်။ အများဆုံး {0} ဖြစ်ရပါမည်။ |

`PAYMENT.UPLOAD_FILE_HINT`、`KYC.UPLOAD_FILE_HINT`（兩個 key 的值相同）：

| 語系 | 值 |
|---|---|
| EN | Support JPG, PNG, WebP, Maximum {0} |
| ES | Admite JPG, PNG, WebP, máximo {0} |
| HI | JPG, PNG, WebP समर्थित, अधिकतम {0} |
| HK | 支援 JPG、PNG、WebP，上限 {0} |
| ID | Mendukung JPG, PNG, WebP, maksimal {0} |
| JP | JPG、PNG、WebP 対応、最大 {0} |
| KR | JPG, PNG, WebP 지원, 최대 {0} |
| PT | Suporta JPG, PNG, WebP, máximo {0} |
| TH | รองรับ JPG, PNG, WebP สูงสุด {0} |
| TL | Sinusuportahan ang JPG, PNG, WebP, maximum {0} |
| VI | Hỗ trợ JPG, PNG, WebP, tối đa {0} |
| ZH | 支持 JPG、PNG、WebP，上限 {0} |
| MY | JPG, PNG, WebP ပံ့ပိုးသည်၊ အများဆုံး {0} |

## 8. 前端與後端的分工

| 項目 | 前端（Web/H5、App） | 後端（API） |
|---|---|---|
| 選檔與格式檢查 | 第 3 節 | 不改 |
| 上傳框提示 | 第 4 節 | 不改 |
| 壓縮、大小檢查、檔名 | 第 5 節 | 大小上限已是 2MB，不改 |
| 收檔格式 | 上傳輸出檔 | 三支上傳 API 都接受 `image/webp`、`image/jpeg`、`image/png` |
| 後台顯示 WebP | 不改 | 確認 Agent BO、Admin BO 的存款審單頁與 KYC 審核頁能顯示 WebP 附圖；不能顯示時向 PM 回報 |
| 超過大小的對話框 | 第 6 節 | 不改 |
| i18n PC、MOBILE 頁籤 | 第 7 節 | 不改 |
| i18n SYSTEM MESSAGE 頁籤 | 不改 | 第 9 節 |

## 9. 系統訊息 `100090015`（後端（API））

系統訊息 `100090015` 目前的 EN 值是 `File exceeded 1 MB, please compress the file and upload again.`。

| 三支上傳 API 超過大小時回 `100090015` | 有其他上限仍是 1MB 的 API 回 `100090015` | 後端要做的事 |
|---|---|---|
| 至少一支 | 沒有 | EN 值改成 `File exceeded 2 MB, please compress the file and upload again.` |
| 至少一支 | 有 | 不改 EN 值，向 PM 回報共用的 API |
| 都不回 | 不論 | 不改 EN 值 |

## 10. 範圍外

- 後端的大小上限不改。
- 已上傳的舊圖不重新壓縮。
- Agent BO 與 Admin BO 的上傳不改。
- 支援格式以外的格式（包含 HEIC、GIF）不支援。
- 上傳時機、上傳 API 與 KYC 頁的欄位設定不改。

本需求不涉及狀態轉換。
