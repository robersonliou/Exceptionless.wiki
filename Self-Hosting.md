# Docker
如果你想自架Exceptionless的話，千萬不要錯過這個章節！
 
### 系統需求
* <a href="https://www.docker.com" target="_blank">Docker 18.09.0+</a>
 
### 步驟提示
1. 請先複製(`Clone`)或下載這個版本庫到你的電腦[Exceptionless release最新版](https://github.com/exceptionless/Exceptionless/releases)
2. 在你複製或下載的目錄打開終端機，並執行`docker-compose up`指令。若要在背景執行請改使用`docker-compose up -d`指令，我們強烈建議使用這種方式自架。
3. 等待服務完成後，開啟你的瀏覽器，接著就可以在[http://localhost:5000](http://localhost:5000)看到Exceptionless了！

現在你可以建立帳號、組織及專案，並發送新的事件了！

#### 注意事項
* 我們建議你使用elasticsearch cluster。
* 請記得調整`docker-compose`配置檔內的elasticsearch記憶體限制。

#### 支援SSL
當使用`docker-compose`時會自動串接let encrypt的SSL憑證服務，請遵循下列步驟：
1. 如需自訂網域名稱請設定[DNS `A` records](https://support.dnsimple.com/articles/a-record/)，依需求轉送80或443 port。
2. 如需設置反向代理伺服器請將`docker-compose.yml`中`reverseproxy`區塊反註解，你也可以註解掉`api`及`ui`的區塊。設置細節請參考文件[docker-image](https://github.com/Valian/docker-nginx-auto-ssl)。
3. 依步驟1的dns設定更新`EX_ApiUrl`及`EX_BaseURL`。

# Kubernetes(k8s)
如需將Exceptionless架設在k8s環境，請參考本章節。我們做了很大的努力讓它可以跑在k8s上，非常感謝所有付出的contributor！

### 系統需求
* <a href="https://kubernetes.io" target="_blank">Kubernetes 1.14+</a>
* <a href="https://helm.sh" target="_blank">Helm 2.13.1+</a>

### 步驟提示
我們推薦你將正式環境Exceptionless跑在k8s內。如果您不想使用k8s，請跳至[Configuration](#Configuration)。請記得先執行`docker-compose up -d`在背景執行服務。

1. 請先複製(`Clone`)或下載這個版本庫到你的電腦[Exceptionless release最新版](https://github.com/exceptionless/Exceptionless/releases)
2. 我們還在進行中，不過可以參考我們在AKS中的[範例](https://github.com/exceptionless/Exceptionless/blob/master/k8s/azure-k8s.sh) 
3. 細節設置請參考[Configuration](#Configuration)
4. [設定Client端](https://github.com/exceptionless/Exceptionless.Net/wiki/Configuration#self-hosted-options)發送錯誤訊息至Exceptionless網站上。

現在你可以建立帳號、組織及專案，並發送新的事件了！

# Configuration
接著說明如何在k8s instance中使用`exceptionless-config`設定Exceptionless。所有的Exceptionlessxceptionless設定鍵值都是`EX_`開頭的。請注意，你也可以透過在docker中設定環境變數的方式設定這些指令。

所以的配置選項及設定都可以在這些[設定類別](https://github.com/exceptionless/Exceptionless/tree/master/src/Exceptionless.Core/Configuration)中找到。

_如果你想要在`docker-compose`檔中調整配置參數，請務必將`EX_`及`EX_ConnectionStrings__`開頭去掉。_

### ConnectionStrings
```yml
# connection string used for any provider specifying Redis. 
EX_ConnectionStrings__Redis: server=localhost:6379,abortConnect=false

EX_ConnectionStrings__Cache: provider=redis;
EX_ConnectionStrings__Elasticsearch: server=http://10.0.0.4:9200;
EX_ConnectionStrings__Email: smtps://user%40domain.com:password@smtp.domain.com:465
EX_ConnectionStrings__MessageBus: provider=redis;
EX_ConnectionStrings__Metrics: provider=statsd;server=localhost
EX_ConnectionStrings__Queue: provider=redis;
EX_ConnectionStrings__Storage: provider=azurestorage;
```
只要加上`;`符號，你就可以在任何連接字串中加入參數。舉例而言，你可以加上`EX_ConnectionStrings__Elasticsearch`字串透過為Elasticsearch加入[shards及replicas](https://www.elastic.co/guide/en/elasticsearch/reference/6.2/_basic_concepts.html#getting-started-shards-and-replicas)。以Elasticsearch cluster(3 nodes, 2 masters)為例，你需要加上`shards=3;replicas=1`。

`provider`的值代表使用的抽象媒介。我們簡化了一些設定，透過當前provider名稱自動查找對應資源的連接字串，並將成對的key-value連接在後(請參考上方redis配置)。

### General Configuration
1. `EX_ApiUrl`可設定api外部連結網址。
2. `EX_BaseUrl`可設定Exceptionless網站外部連結網址。如果你沒有遵照下方選項中的urls格式設定，請記得在base url後面加上hasgbang(`/#!`)。
3. 如果要解除寄信限制，請將`EX_AppMode`調整為`Production`，在`Deployment`模式預設是不會寄信的。
4. 請快速地將所有設置選項看過一遍，並確認你要使用的設定可以在[設定類別](https://github.com/exceptionless/Exceptionless/tree/master/src/Exceptionless.Core/Configuration)中找到。

#### AD驗證
若要使用AD驗證，請在`exceptionless-config`設定檔中加入`EX_ConnectionStrings__LDAP`連接字串，其值必須為你的Doamin LDAP URI(e.g. `LDAP://ad.domain.com/` or `LDAP://ad.domain.com/DC=domain,DC=com`)。

請注意下列事項：

1. 使用者仍需使用原先的流程註冊AD帳號，我們不會儲存AD憑證。
2. Exceptionless能從AD中獲取的屬性值如下：
    * `mail`: 使用者的信箱
    * `givenName`: 使用者的First Name
    * `sn`: 使用者的Last Name
    * `sAMAccountName`: 使用者名稱

#### 啟用Slack整合
1. 在Slack應用程式中建立你的workspace
    * __請不要將你的應用程式拆散到組織外__
2. 前往`OAuth & Permissions`功能，並加入一個新的重導向網址(redirect URL)。重導向網址必須是你Exceptionless的base URL。
3. 在Slack應用程式*basic info*頁面可以找到`Client ID`及`Client Secret`。
4. 於`exceptionless-config`設定檔中給定`ConnectionStrings__OAuth`數值，如`SlackId=YOUR_ID;SlackSecret=YOUR_SECRET;`，並重啟相關的pods。
5. 如果你已經載入過Exceptionless頁面，必須執行[強制重新整理](Exceptionless)後設定才會生效。

# Upgrading
此版本更新細節請參考[Upgrading](https://github.com/exceptionless/Exceptionless/wiki/Upgrading)

# Troubleshooting
如果你有問題可以試著依下列步驟解決，你可以透過open issue或使用[slack](https://slack.exceptionless.com)聯繫我們。
* 請確認是否已更新至[最新版本](https://github.com/exceptionless/Exceptionless/releases)，你可以透過[`http://localhost/api/v2/about`](http://localhost/api/v2/about)獲得目前版本資訊。
* 你可以將`Serilog__MinimumLevel__Default`值設定為`Debug`以取得更多log詳細資訊。

#### 如果你在尋找Exceptionless舊版文件的話請點選[這裡](https://github.com/exceptionless/Exceptionless/wiki/Self-Hosting-Previous-Versions)。

[原文參考](https://github.com/exceptionless/Exceptionless/wiki/Self-Hosting)