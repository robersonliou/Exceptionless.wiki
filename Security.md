## Exceptionless資料安全（雲端版）

為了遵守軟體業的最佳實踐，Exceptionless使用白箱的SSL簽章，希望能提供一個讓您安心存放資訊的平臺。

### 資料過濾(Data Exclusions)

設定需過濾的錯誤報表資料欄位名稱時需使用逗號分隔(例：擴充資料屬性、表單欄位、Cookies、查詢參數等)。資料過濾可於專案頁面進行設定，您也可以明確地在欄位名稱前後加上`*`指定Start With、End With及Contain三種配置方式，讓資料更安全地被過濾。

#### 範例用法：

* 輸入`Password`將會過濾所有**名稱**為`Password`的報表資料。
* 輸入`Password*`將會過濾所有**開頭**為`Password`的報表資料。
* 輸入`*Password`將會過濾所有**結尾**為`Password`的報表資料。
* 輸入`*Password*`將會過濾所有**包含**`Password`的報表資料。
