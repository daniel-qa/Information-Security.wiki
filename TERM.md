# TERM

## WebRTC Leak

### 什麼是 WebRTC？

**WebRTC（Web Real-Time Communication）是現代瀏覽器內建的一項功能，主要用來實現瀏覽器之間的點對點語音通話、視訊會議或檔案傳輸，不需要中介伺服器**。

常見支援 WebRTC 的瀏覽器有：

Chrome

Firefox

Microsoft Edge

Opera

Safari（部分支援）

⚠️ 什麼是 WebRTC 洩漏（WebRTC Leak）？

即使你使用 VPN 保護隱私，WebRTC 的機制仍可能讓你的真實 IP 位址（特別是公眾 IP）被網站發現。

這是因為 **WebRTC 會透過瀏覽器直接向 STUN 伺服器查詢你的 IP，並回傳結果**。

這個過程不會被 VPN 阻止，導致：

**網站可以藉由 JavaScript 查出你的原始 IP**

**隱私遭到洩漏，特別是在地理位置或匿名瀏覽時**

## 🧪 怎麼檢查自己有沒有 WebRTC 洩漏？

你可以透過以下網站進行測試：

https://browserleaks.com/webrtc

https://ipleak.net/

這些網站會顯示你目前的 IP 和是否有 WebRTC 洩漏的風險。

🛡️ 如何防止 WebRTC 洩漏？
1. 停用瀏覽器的 WebRTC 功能：

Firefox：

在網址列輸入 about:config

搜尋 media.peerconnection.enabled

將值設為 false

Chrome / Edge（無法直接停用，只能透過擴充功能）：

安裝擴充套件如：

WebRTC Network Limiter

uBlock Origin（部分功能）

ScriptSafe

Brave 瀏覽器：

進入「設定」>「隱私與安全」>「安全性」> 關閉 WebRTC 傳輸非代理 IP

## 2. 使用具備 WebRTC 保護的 VPN

某些 VPN（如 NordVPN、ExpressVPN）內建 WebRTC 防洩漏機制，可以加強保護。



## STUN 

### STUN 在 WebRTC 中的角色

**WebRTC 要讓兩個瀏覽器直接溝通，就必須知道彼此的 IP。因為多數使用者在 NAT 後面，無法直接看到彼此的公眾 IP。**

**STUN 就是 WebRTC 中的一部分，用來解決這個問題：**

幫助取得自己的公眾 IP

判斷 NAT 是否支援 P2P 連線

**這個查詢會繞過 VPN 保護，造成 WebRTC 洩漏**

### ⚠ STUN 如何造成隱私問題？

**STUN 查詢是在本機瀏覽器執行的 JavaScript 中發出的，VPN 無法攔截或改寫這個請求。**

**網站只要用一小段 JavaScript，就能讓你的瀏覽器查出自己的真實 IP 並回傳給它。**

**這就是所謂的 WebRTC 洩漏。**


| 項目      | STUN                    | TURN                  |
| --------- | ----------------------- | --------------------- |
| 功能      | 查出公眾 IP、協助 P2P 建立 | 轉送媒體資料（當無法 P2P） |
| 效率      | 高（直接 P2P）             | 低（需經過伺服器）         |
| 伺服器負載 | 輕                       | 重                     |
| 是否洩漏 IP | 是（會顯示真實 IP）           | 通常不會                |


## VPN

**VPN + WebRTC Leak 防護插件 才能真正隱藏你的真實 IP。**
