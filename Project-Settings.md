## Exceptionless專案設定

* [資料過濾(Data Exclusions)](#%E8%B3%87%E6%96%99%E9%81%8E%E6%BF%BEdata-exclusions)
* [錯誤堆疊(Error Stacking)](#%E9%8C%AF%E8%AA%A4%E5%A0%86%E7%96%8Aerror-stacking)
* [雜訊偵測(Spam Detection)](#%E9%9B%9C%E8%A8%8A%E5%81%B5%E6%B8%ACspam-detection)
* [Client端組態設定(Client Configuration)](#client%E7%AB%AF%E7%B5%84%E6%85%8B%E8%A8%AD%E5%AE%9Aclient-configuration)

# 專案設定

所有的專案設定幾乎都是即時同步的。當一個事件被送給Exceptionless後我們會發送一個包含當前組態版本的回應標頭(Response Header)。如果有較新的版本可用我們就會馬上取得並套用最新的組態設定。當Client閒置時我們也會定期地檢查是否有需更新的組態設定。

Client端預設在第一次啟動後隔5秒會執行第一次檢查(*如果在啟動過程沒有事件被送出的話*)，之後每隔2分鐘會自動檢查是否有需更新的組態設定。
  * 檢查組態更新不列入資源計畫限制中(雲端版)。 
  * 當檢查組態更新時只發送目前版本的組態設定(不會發送任何使用者資訊)。
  * 如果組態設定未更改，則不會取回任何組態設定。

你也可以**在系統閒置時關閉組態設定自動更新**，相關說明請查看原始文件。

**選擇你的Client端環境**
* [.NET](https://github.com/exceptionless/Exceptionless.Net/wiki/Client-Configuration-Values#updating-client-configuration-settings)
* [JavaScript / Node.js](https://github.com/exceptionless/Exceptionless.JavaScript/wiki/Client-Configuration-Values#updating-client-configuration-settings)

![Exceptionless Project Settings](https://exceptionless.com/assets/settings.png)

## 資料過濾(Data Exclusions)

設定需過濾的錯誤報表資料欄位名稱時需使用逗號分隔(例：擴充資料屬性、表單欄位、Cookies、查詢參數等)。資料過濾可於專案頁面進行設定，您也可以明確地在欄位名稱前後加上`*`指定Start With、End With及Contain三種配置方式，讓資料更安全地被過濾。

#### 範例用法：

* 輸入`Password`將會過濾所有**名稱**為`Password`的報表資料。
* 輸入`Password*`將會過濾所有**開頭**為`Password`的報表資料。
* 輸入`*Password`將會過濾所有**結尾**為`Password`的報表資料。
* 輸入`*Password*`將會過濾所有**包含**`Password`的報表資料。

## 錯誤堆疊(Error Stacking)
如果你想利用Error Stacking中篩選資料，可藉由使用者命名空間(User Namespaces)及常用方法(Common Methods)設定。

### 使用者命名空間(User Namespaces)
依應用程式命名空間使用逗號分隔所組成。當賦予任一值後，只有在命名空間清單中的方法發生錯誤會被回傳。

### 常用方法(Common Methods)
使用逗號分隔組成的常用方法並不會被送進錯誤堆疊。如果你的程式碼中有會引起大量錯誤的共用程式(Shared Utility)時，這招就很管用了！

## 雜訊偵測(Spam Detection)
將user agents用逗號分隔組成，可以設定想要忽略的Client端。這裡也可以使用`*`進行設定，而預設值中已包含一些主要的bot，對降低大量雜訊很有幫助！

## Client端組態設定(Client Configuration)

![Exceptionless Client Configurations](https://exceptionless.com/assets/client-configuration.png)

自訂Client組態設定可以讓我們即時地切換應用程式的行為模式，它是由一組字串型態的key-value結構所構成。EX：藉由改變組態參數`enableDataExclusions`來控制是否過濾敏感資料等。

### 事件過濾(Event Exclusions)
這邊我們使用一個簡單的命名規則(`@@EVENT_TYPE:SOURCE`)設定需被過濾的事件類型，修改組態設定後即可同步觸發至Exceptionless Client端。

這邊針對事件做更進一步的解說：每個事件都有`Type`及`Source`兩個屬性。`Type`主要常見類型如[`error`, `usage`, `log`, `404`, `session`](https://github.com/exceptionless/Exceptionless/blob/master/Source/Core/Models/Event.cs#L90-L98)，但如果想自定義`Type`也是可行的！`Source`通常用於錯誤事件的例外類型，或是`log`資料來源。

也就是說，只要根據命名規則(`@@EVENT_TYPE:SOURCE`)新增自訂的`EVENT_TYPE`及`SOURCE`，並將其值設定為`false`，就可以過濾任何事件的類型及來源！_你也可以在`SOURCE`中使用`*`指定過濾的配置方式。_

#### 範例
* 過濾所有類型為`System.ArgumentNullException`的錯誤：
  * **KEY:** `@@error:System.ArgumentNullException`
  * **VALUE:** `false`

* 使用`*`過濾所有錯誤：
  * **KEY:** `@@error:*`
  * **VALUE:** `false`

* 使用`*`過濾所有404事件：
  * **KEY:** `@@404:*`
  * **VALUE:** `false`

為了支援**Log最小等級**我們也額外加入了一些常用的數值！如：`Trace`、`Debug`、`Info`、`Warn`、`Error`、`Fatal`、`Off`。

* 將應用程式Log最小等級設定為`Info`：
  * **KEY:** `@@log:*`
  * **VALUE:** `Info`

* 你也可以根據Log來源指定等級，而原本設定的Log最小等級則會被覆蓋(假設你已經設定過`@@log:*`)
  * **KEY:** `@@log:*AuthController`
  * **VALUE:** `Trace`

### 進行Client端組態設定

**選擇你的Client端環境**
* [.NET](https://github.com/exceptionless/Exceptionless.Net/wiki/Client-Configuration-Values)
* [JavaScript / Node.js](https://github.com/exceptionless/Exceptionless.JavaScript/wiki/Client-Configuration-Values)