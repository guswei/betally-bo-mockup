# 玩家前台上傳圖片：壓縮後上限 2MB（RD 開發 Spec）

- 版本：v1.4（2026-12-09）
- 需求單：Redmine #25701
- Mockup：`upload_image_2mb_mockup.html`

## 1. 背景與範圍

客戶要求玩家前台上傳圖片的上限改為 2MB。前端的超過大小提示仍寫死 `Upload file size must be less than 1MB`，也沒有多國語系。

本需求讓所有前端先把圖片壓縮成 JPEG，再檢查壓縮後的大小，超過時顯示 i18n 訊息。套用在下列三個上傳點：

| 上傳點 | 頁面 | 前端元件（Web） | 上傳 API |
|---|---|---|---|
| 建立存款單 | `/management/deposit` | `ole-by-nx-deposit-slip-upload` | 建立存款單 API（不改） |
| 建單後補傳 | 建立存款單成功後的結果頁 | 結果頁的 `Upload Bukti Transfer` | `player-service/s/upload-deposit-info`（不改） |
| KYC | `/management/kyc` | `ole-by-nx-kyc-image-upload` | KYC 上傳 API（不改） |

| 端 | 本需求要做的事 |
|---|---|
| Web/H5 | 第 3～7 節 |
| iOS App、Android App | 第 8 節 |
| 後端（API） | 不改。上傳大小上限維持 10MB |

## 2. 名詞

| 名詞 | 意思 |
|---|---|
| 上傳點 | 第 1 節表格列出的三處：建立存款單、建單後補傳、KYC |
| 支援格式 | Web/H5 選檔可選的格式：JPG、PNG、WebP（MIME `image/jpeg`、`image/png`、`image/webp`） |
| 輸出檔 | 前端處理後要上傳的檔案。前端沒有產生新檔時，輸出檔就是原檔 |
| 大小上限 | `2,097,152` bytes（2 × 1024 × 1024） |

## 3. 選檔與格式檢查（前端（Web/H5））

- Web/H5 三個上傳點的 `input` 設 `accept=".jpg,.jpeg,.png,.webp"`。
- 建立存款單的現況是 `accept=".jpg,.png"`。KYC 的現況是空字串（不限格式）。
- 玩家選檔後，前端先檢查格式。
- 原檔不是支援格式時，前端不放進上傳欄位，也不顯示訊息。
- 原檔不是支援格式時，上傳欄位維持選檔前的內容。
- 前端依原檔的 MIME 判斷格式；MIME 是空字串時，依副檔名判斷（`.jpg`、`.jpeg`、`.png`、`.webp`，不分大小寫）。

## 4. 上傳框提示（前端（Web/H5、App））

| 上傳點 | 提示的位置（Web/H5） | i18n key |
|---|---|---|
| 建立存款單 | 上傳框下方 | `PAYMENT.UPLOAD_FILE_HINT`（新增） |
| 建單後補傳 | 上傳框下方 | `PAYMENT.UPLOAD_FILE_HINT`（新增） |
| KYC | 上傳框內，`Upload File` 下方（現行位置） | `KYC.UPLOAD_FILE_HINT`（改值） |

- `{0}` 由前端帶入 `2MB`。
- `KYC.UPLOAD_FILE_HINT` 在 i18n 頁已有 key，現值是 `Support JPG, PNG, Maximum 1MB`，只改大小。
- App 的提示位置見第 8 節。

## 5. 壓縮與大小檢查（前端（Web/H5））

原檔是支援格式時，前端依序做下列步驟：

1. 圖片無法解碼時，輸出檔是原檔，前端跳到第 5 步。
2. 圖片長邊大於 2048px 時，前端用 `canvas` 等比例縮到長邊 2048px。縮小後的寬與高都不小於 1px。
3. 圖片長邊不大於 2048px 時，前端不縮小。
4. 前端用 `canvas.toBlob(cb, 'image/jpeg', 0.8)` 輸出 JPEG。
5. 第 2～4 步丟出例外，或第 4 步沒有輸出 JPEG 時，輸出檔是原檔。
6. 輸出檔大於大小上限時，前端顯示超過大小的對話框（第 6 節），不放進上傳欄位。
7. 輸出檔不大於大小上限時，前端把輸出檔放進上傳欄位。
8. 送出時，前端上傳輸出檔。

- 第 4 步「沒有輸出 JPEG」：回傳的 `blob` 是 `null`，或 `blob.type` 不是 `image/jpeg`。
- 原檔是 PNG 或 WebP 時，前端一樣輸出 JPEG。

### 5.1 輸出檔的檔名與 MIME

| 輸出檔 | 檔名 | MIME |
|---|---|---|
| JPEG | 原檔主檔名＋`.jpg` | `image/jpeg` |
| 原檔，原檔 MIME 不是空字串 | 原檔檔名 | 原檔 MIME |
| 原檔，原檔 MIME 是空字串 | 原檔檔名 | 依副檔名：`.jpg`、`.jpeg` 是 `image/jpeg`；`.png` 是 `image/png`；`.webp` 是 `image/webp` |

- 前端用 `new File([資料], 檔名, { type: MIME })` 包成檔案，再放進 `FormData`。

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
- 玩家按 `×` 後，處理中的選檔完成時，前端不更新上傳欄位。

Mockup 的 `compress()` 與 `wire()` 函式是 Web/H5 的參考實作。

## 6. 超過大小的對話框（前端（Web/H5））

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

Web/H5 前端在 `https://i18n.ogp99.xyz/` 的 PC 與 MOBILE 兩個頁籤寫入下列 key。

`PAYMENT.UPLOAD_FILE_TOO_LARGE`、`KYC.UPLOAD_FILE_TOO_LARGE`（兩個 key 的值相同）：

| 語系 | 值 |
|---|---|
| EN | Upload file size must be less than {0} |
| ES | El tamaño del archivo debe ser menor que {0} |
| HI | अपलोड फ़ाइल का आकार {0} से कम होना चाहिए |
| HK | 上傳檔案大小必須小於 {0} |
| ID | Ukuran gambar tidak boleh lebih dari {0} |
| JP | アップロードするファイルのサイズは {0} 未満にしてください |
| KR | 업로드 파일 크기는 {0} 미만이어야 합니다 |
| PT | O tamanho do arquivo deve ser menor que {0} |
| TH | ขนาดไฟล์ที่อัปโหลดต้องน้อยกว่า {0} |
| TL | Ang laki ng file na i-upload ay dapat mas mababa sa {0} |
| VI | Kích thước tệp tải lên phải nhỏ hơn {0} |
| ZH | 上传文件大小必须小于 {0} |
| MY | အပ်လုဒ်တင်မည့် ဖိုင်အရွယ်အစားသည် {0} ထက် နည်းရပါမည်။ |

`PAYMENT.UPLOAD_FILE_HINT`、`KYC.UPLOAD_FILE_HINT`（兩個 key 的值相同）：

| 語系 | 值 |
|---|---|
| EN | Support JPG, PNG, Maximum {0} |
| ES | Admite JPG, PNG, máximo {0} |
| HI | JPG, PNG समर्थित, अधिकतम {0} |
| HK | 支援 JPG、PNG，上限 {0} |
| ID | Mendukung JPG, PNG, maksimal {0} |
| JP | JPG、PNG 対応、最大 {0} |
| KR | JPG, PNG 지원, 최대 {0} |
| PT | Suporta JPG, PNG, máximo {0} |
| TH | รองรับ JPG, PNG สูงสุด {0} |
| TL | Sinusuportahan ang JPG, PNG, maximum {0} |
| VI | Hỗ trợ JPG, PNG, tối đa {0} |
| ZH | 支持 JPG、PNG，上限 {0} |
| MY | JPG, PNG ပံ့ပိုးသည်၊ အများဆုံး {0} |

## 8. App（iOS、Android）

### 8.1 壓縮與大小檢查

- 三個上傳點都要壓縮，KYC 也要。
- 壓縮方式由 App 決定，縮不縮圖、品質多少都由 App 決定。
- App 的輸出檔一律是 JPEG（`image/jpeg`，副檔名 `.jpg`）。
- App 檢查輸出檔的大小。
- 輸出檔大於大小上限時，App 顯示錯誤訊息，不上傳。
- 輸出檔不大於大小上限時，App 上傳輸出檔。
- App 不做選檔格式檢查。

### 8.2 錯誤訊息與提示

- 錯誤訊息的畫面由 App 決定。
- 錯誤訊息的文字用第 6 節的 i18n key：存款兩處用 `PAYMENT.UPLOAD_FILE_TOO_LARGE`，KYC 用 `KYC.UPLOAD_FILE_TOO_LARGE`。
- 上傳框的提示用第 4 節的 i18n key：存款兩處用 `PAYMENT.UPLOAD_FILE_HINT`，KYC 用 `KYC.UPLOAD_FILE_HINT`。
- 提示的位置由 App 決定。
- App 從 i18n 平台（`https://i18n.ogp99.xyz/`）讀這四個 key。
- `{0}` 由 App 帶入 `2MB`。

### 8.3 現況要改掉的地方

- iOS 現在用 `jpegData(compressionQuality: 1)` 計算 KYC 的大小，上限 5MB。改成檢查實際要上傳的輸出檔，上限是大小上限。
- iOS 的 KYC 現在超過大小時只寫 log、不顯示訊息。改成顯示 8.2 的錯誤訊息。

## 9. 前端與後端的分工

| 項目 | Web/H5 | App | 後端（API） |
|---|---|---|---|
| 選檔與格式檢查 | 第 3 節 | 不做 | 不改 |
| 上傳框提示 | 第 4 節 | 8.2 | 不改 |
| 壓縮與大小檢查 | 第 5 節 | 8.1 | 不改，上限 10MB |
| 超過大小的訊息 | 第 6 節 | 8.2 | 不改 |
| i18n PC、MOBILE 頁籤 | 第 7 節 | 讀取第 7 節的 key | 不改 |

## 10. 範圍外

- 後端的上傳 API、大小上限（10MB）與系統訊息 `100090015` 不改。
- API 前面的 2MB 限制由 Server Team 移除，不在本需求的 RD 工作內。
- 前端不輸出 WebP。iOS、Android 不支援 WebP。
- 已上傳的舊圖不重新壓縮。
- Agent BO 與 Admin BO 的上傳不改。
- 支援格式以外的格式（包含 HEIC、GIF）在 Web/H5 不支援。
- 上傳時機、上傳 API 與 KYC 頁的欄位設定不改。

本需求不涉及狀態轉換。
