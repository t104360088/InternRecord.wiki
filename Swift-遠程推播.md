# 推播的目的
在做推播之前，先來了解一下，推播的目的是什麼，才能了解自己是否真的需要『 推播 』<br>
所謂的『 推播 』就是發送通知給裝有這個App的裝置，如右圖[推播顯示](https://i.imgur.com/6kWdbmH.jpg?1)<br>
但這並不代表App用戶 (以下簡稱User) 一定收得到訊息，因為我們無法知道每個User的使用方式<br>
有可能User不給予App權限、網路未開啟、伺服器堵塞等等的問題，都會導致收不到通知<br>
所以當需要通知使用者某些事情時，可以用『 推播 』完成大多數提醒的動作<br>
但真的有非常重要的提醒時，還是發送email吧！這樣更能確保對方收到資訊

推播簡單分成以下兩種
<ul>
 <li>本地推播：不需透過伺服器發送，而是實作在App中，因此不需網路且只能發送給自己</li>
 <li>遠程推播：需藉由伺服器發送，因此需要網路且可以發送給他人，但也比較複雜</li>
</ul>

因此可依照需求來選擇推播類型，但目前大部分App都是使用遠程推播，因為提醒的對象選擇較多<br>
所以這篇文章只會提到遠程推播的實作方式，如果想使用本地推播可以觀看這篇文章[本地推播實作](https://medium.com/@mikru168/ios-%E6%9C%AC%E5%9C%B0%E9%80%9A%E7%9F%A5-local-notification-b25229f279ec)<br>
現在已經了解是否需要推播，以及該使用哪種類型之後，馬上就來看看遠程推播的原理吧！
# 推播原理
在ios中開發遠程推播並不難，但往往讓人覺得麻煩，因為Apple有很多安全的機制<br>
所以有很多步驟，包含：App端註冊與處理推播、製作Apple證書或金鑰、伺服器架設與發送推播<br>
但是不用緊張，下面會依依實作給大家看，在了解原理之前，先解釋幾個待會會出現的專有名詞<br>
<ul>
 <li>DeviceToken：類似一種識別證，推播發送後就是用它來辨別要發送給誰</li>
 <li>SSL憑證：全名SecureSocketsLayer，安全通訊技術，防止兩個系統間發送的資料被讀取及修改</li>
 <li>APNs：全名ApplePushNotificationService，Apple提供連線服務的伺服器</li>
 <li>Provider：發送推播的伺服器，類似供應商、寄件人</li>
</ul>

以下是推播的原理概述
<ol>
 <li>手機開啟App後，App向User請求推播權限，允許推播後，手機會發送App的SSL憑證給APNs</li>
 <li>APNs確認憑證正確後建立通道（Socket）並回送一個DevcieToken</li>
 <li>手機將DeviceToken給App進行處理，一般來說會將它存到雲端資料庫，當要發送推播時再取得</li>
 <li>當要發送推播時，Provider取得雲端資料庫中的DeviceToken，將推播內容交給APNs</li>
 <li>APNs會統一控管所有推播，取得推播內容中的DeviceToken，最後發送給指定的裝置</li>
</ol>

![推播原理](https://i.imgur.com/WbRtr6q.png)
![推播原理2](https://i.imgur.com/W2DWWWI.png)