* [Laradock Sonarqube](https://github.com/daniel-qa/Information-Security/wiki/Laradock-Sonarqube)

* [Sonarqube Community](https://community.sonarsource.com/?_gl=1*1nzxvh9*_ga*MTc2OTI0NjUyNS4xNjgzMjU1MDAw*_ga_9JZ0GZ5TC6*MTY4MzUxMTc1Ny4xLjEuMTY4MzUxMzQ3MS42MC4wLjA.)

***
### Sonarqube 主體服務
* 啟動容器服務

> 單純啟動容器
```
docker run --name sonar -ti -p 9000:9000 --rm sonarqube-custom
```
> 如果要有Source Code 對應
```
docker run --name sonar -ti -p 9000:9000 -v  /root/code:/root/code --rm sonarqube-custom 
```
* 啟動 sonar 指令　（sonar.sh start )

> 身分先切為 sonar (1000)
```
cd /opt/sonarqube/sonarqube-9.8.0.63668/bin/linux-x86-64

./sonar.sh start
```



* [產品資安檢測](https://github.com/daniel-qa/Information-Security/wiki/%E7%94%A2%E5%93%81%E8%B3%87%E5%AE%89%E6%AA%A2%E6%B8%AC)

* [Sonarqube 及 Sonar Scanner 容器化](https://github.com/daniel-qa/Information-Security/wiki/Sonarqube-%E5%8F%8A-Sonar-Scanner-%E5%AE%B9%E5%99%A8%E5%8C%96)


### 流程優化

* [Sonarqube 自動化導入](https://github.com/daniel-qa/Information-Security/wiki/Sonarqube-%E8%87%AA%E5%8B%95%E5%8C%96%E5%B0%8E%E5%85%A5)

* [整合SonarQube到VSTS的Build Step](https://github.com/daniel-qa/Information-Security/wiki/%E6%95%B4%E5%90%88SonarQube%E5%88%B0VSTS%E7%9A%84Build-Step)

* [ESLint](https://eslint.org/docs/latest/use/getting-started)

ESLint是一個很棒的 JavaScript 代碼檢查工具。

* [Source Code Analysis Tools](https://github.com/daniel-qa/Information-Security/wiki/Source-Code-Analysis-Tools)
* [Sonarqube 文檔](https://github.com/daniel-qa/Information-Security/wiki/SonarQube-%E6%96%87%E6%AA%94)

* [Nessus 弱掃工具]()


* [OWASP](https://owasp.org/Top10/zh_TW/)

* 弱點掃描&滲透測試
```
弱點掃描&滲透測試，使用工具和情境有哪些？
弱點掃描和滲透測試分別適用在什麼情況？以及常見的檢測工具分別有哪些？簡單說明如下：

弱點掃描
主要用在修補作業系統服務層、網頁伺服器、網頁服務元件、網頁應用程式、開放原始碼的網頁應用程式碼、網站管理後台的漏洞。
弱點掃描有針對網站（網頁）和系統弱點掃描，網站（網頁）弱點掃描，採用工具主要有Acunetix、Web Vulnerability Scanner；
系統弱點掃描工具為Tenable Nessus Professional。

滲透測試
攻擊者透過企業的應用程式，使用不同路徑損害組織的商業機密或資產，每個路徑都代表著一種風險，可能造成企業或大或小的損失。
企業應隨時檢視可能遭受的威脅、攻擊媒介、安全漏洞等，才能對組織的商業機密和業務影響作出有效的評估。

掃描檢測工具主要有Acunetix、Web Vulnerability Scanner、Tenable Nessus Professional等網站安全檢測工具，
其它還有像是Burp Suite、Metasploit、Nmap、Brutus、Canvas等。
此外，針對開放原始碼的安全測試方法則有OSSTMM、ISSAF、NIST、OWASP。

```

* 網站（網頁）弱點掃描
[Acunetix](https://www.acunetix.com/#)

* 白箱掃描

[Sonarqube](https://www.sonarqube.org/downloads/)

是一個開源的代碼品質管理系統

```
安裝方式
SonarQube 支援跨平台，安裝方式也相單簡單，至官方 GitHub 專案位置下載並解壓縮後，執行啟動指令檔即可運作起來。

# on linux
bin/linux-x86-64/sonar.sh start 
# on macOS
bin/macosx-universal-64/sonar.sh start
# on Windows
bin\windows-x86-64\StartSonar.bat 

接著，使用瀏覽器連接至 
http://localhost:9000/ 即可進入使用。

```
