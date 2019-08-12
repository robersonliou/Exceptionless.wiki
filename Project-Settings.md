## Exceptionless專案設定

* [資料過濾(Data Exclusions)](#%E8%B3%87%E6%96%99%E9%81%8E%E6%BF%BEdata-exclusions)
* [錯誤堆疊(Error Stacking)](#%E9%8C%AF%E8%AA%A4%E5%A0%86%E7%96%8Aerror-stacking)
* [雜訊偵測(Spam Detection)](#%E9%9B%9C%E8%A8%8A%E5%81%B5%E6%B8%ACspam-detection)
* [Client組態設定(Client Configuration)](#client%E7%B5%84%E6%85%8B%E8%A8%AD%E5%AE%9Aclient-configuration)

# 專案設定

所有的專案設定幾乎都是即時同步的。當一個事件被送給Exceptionless後我們會發送一個包含當前組態版本的回應標頭(Response Header)。如果有較新的版本可用我們就會馬上取得並套用最新的組態設定。當Client閒置時我們也會定期地檢查是否有需更新的組態設定。

Client預設在第一次啟動後隔5秒會執行第一次檢查(*如果在啟動過程沒有事件被送出的話*)，之後每隔2分鐘會自動檢查是否有需更新的組態設定。
  * 檢查組態更新不列入資源計畫限制中。 
  * 當檢查組態更新時只發送目前版本的組態設定(不會發送任何使用者資訊)。
  * 如果組態設定未更改，則不會取回任何組態設定。

你也可以**在系統閒置時關閉組態設定自動更新**，相關說明請查看原始文件。

**選擇你的Client**
* [.NET](https://github.com/exceptionless/Exceptionless.Net/wiki/Client-Configuration-Values#updating-client-configuration-settings)
* [JavaScript / Node.js](https://github.com/exceptionless/Exceptionless.JavaScript/wiki/Client-Configuration-Values#updating-client-configuration-settings)

![Exceptionless Project Settings](https://exceptionless.com/assets/settings.png)

## 資料過濾(Data Exclusions)


設定需過濾的錯誤報表資料欄位名稱時需使用逗號分隔(例：擴充資料屬性、表單欄位、Cookies、查詢參數等)。資料過濾可於專案頁面進行設定，你也可以明確地在欄位名稱前後加上`*`指定Start With、End With、Contain三種配置方式。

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
使用逗號分隔組成的常用方法並不會被送進錯誤堆疊。如果你的程式碼中有會引起大量錯誤的共用程式(Shared Utility)時，相信我這招很有用！

## 雜訊偵測(Spam Detection)
將user agents用逗號分隔組成，可以設定想要忽略的Client端。這裡也可以使用`*`進行設定，而預設值中已包含一些主要的bot，對降低大量雜訊很有幫助！

## Client組態設定(Client Configuration)

![Exceptionless Client Configurations](https://exceptionless.com/assets/client-configuration.png)

Custom client configuration values allow you to control the behavior of your app in real time. They are a dictionary of key value pairs (string key, string value). Usage examples include controlling data exclusions to protecting sensitive data and or enabling/disabling features.

### Event Exclusions
The Exceptionless clients have the ability to automatically discard events based on client configuration settings! We have a plugin that looks at the client configuration settings using a simple key name convention.

To help us understand this consider that every event has a `Type` and `Source` property. The `Type` can be anything but we have a few first class types like [`error`, `usage`, `log`, `404`, `session`](https://github.com/exceptionless/Exceptionless/blob/master/Source/Core/Models/Event.cs#L90-L98). `Source` is usually set to the exception type when dealing with `error` events or the `log` source.

With that said, you can exclude any event type and source by adding a new client configuration key `@@EVENT_TYPE:SOURCE` by replacing the `EVENT_TYPE` and `SOURCE` respectively and specify a configuration value of `false`. _You can also specify a wild card `*` as part of the `SOURCE`!_

#### Example
* To discard all errors of type `System.ArgumentNullException`:
  * **KEY:** `@@error:System.ArgumentNullException`
  * **VALUE:** `false`

* To discard all errors in general you would use a wildcard `*`: 
  * **KEY:** `@@error:*`
  * **VALUE:** `false`

* To discard all 404s in general you would use a wildcard `*`: 
  * **KEY:** `@@404:*`
  * **VALUE:** `false`

We have also added some additional known values to support **minimum log levels**! The known values are: `Trace`, `Debug`, `Info`, `Warn`, `Error`, `Fatal`, `Off`.

* Sets a minimum log level of `Info` for my application:
  * **KEY:** `@@log:*`
  * **VALUE:** `Info`

* You can also set a log level on a per log source basis. This will override any general minimum log level (e.g., `@@log:*` you have defined!
  * **KEY:** `@@log:*AuthController`
  * **VALUE:** `Trace`

### Using Client Configuration Settings

**Choose your Client**
* [.NET](https://github.com/exceptionless/Exceptionless.Net/wiki/Client-Configuration-Values)
* [JavaScript / Node.js](https://github.com/exceptionless/Exceptionless.JavaScript/wiki/Client-Configuration-Values)