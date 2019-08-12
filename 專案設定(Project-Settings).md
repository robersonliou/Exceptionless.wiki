## Exceptionless專案設定

* [Data Exclusions](#data-exclusions)
* [Error Stacking](#error-stacking)
* [Spam Detection](#spam-detection)
* [Client Configuration](#client-configuration)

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

## Data Exclusions

設定需移除的錯誤報表資料欄位名稱時需使用逗號分隔(例：擴充資料屬性、表單欄位、Cookies、查詢參數等)。Data Exclusions可於專案設定頁面進行設置，你也可以明確地在欄位名稱前後加上`*`指定Start With、End With、Contain三種型式。

#### 範例用法：

* 輸入`Password`將會移除所有**名稱**為`Password`的報表資料。
* 輸入`Password*`將會移除所有**開頭**為`Password`的報表資料。
* 輸入`*Password`將會移除所有**結尾**為`Password`的報表資料。
* 輸入`*Password*`將會移除所有**包含**`Password`的報表資料。

## Error Stacking
You can also control how errors are stacked by specifying user namespaces or common methods to ignore.

### User Namespaces
A comma delimited list of the namespace names that your applications code belongs to. If this value is set, only methods inside of these namespaces will be considered as stacking targets.

### Common Methods
A comma delimited list of common method names that should not be used as stacking targets. This is useful when your code contains shared utility methods that throw a lot of errors.

## Spam Detection
You can also specify a comma delimited list of user agents that should be ignored client side. This list supports wildcards and by default covers a vast major of bots. This helps reduce lots of noise.

## Client Configuration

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