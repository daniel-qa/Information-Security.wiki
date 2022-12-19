* SonarQube 是一套```分析程式碼品質的工具```，支援超過 25 種程式語言，如 C/C++、C#/VB.NET、Java、JavaScript、Python…等。
* 使用 Sonar 開發 
![](https://assets-eu-01.kc-usercontent.com/e1f3885c-805a-0150-804f-0996e00cd37d/7ab965c2-7e2b-4316-b2de-60cef7b2f050/dev-cycle.png?w=1456&h=829&auto=format&fit=crop)

## [SonarQube 操作說明](https://github.com/daniel-qa/Information-Security/wiki/SonarQube-%E6%93%8D%E4%BD%9C%E8%AA%AA%E6%98%8E)

## [Gitlab整合Sonarqube自動檢測程式碼併傳送報告給提交者](https://github.com/daniel-qa/Information-Security/wiki/Gitlab%E6%95%B4%E5%90%88Sonarqube%E8%87%AA%E5%8B%95%E6%AA%A2%E6%B8%AC%E7%A8%8B%E5%BC%8F%E7%A2%BC%E4%BD%B5%E5%82%B3%E9%80%81%E5%A0%B1%E5%91%8A%E7%B5%A6%E6%8F%90%E4%BA%A4%E8%80%85)

## Install SonarQube

* [Install SonarQube](https://www.sonarqube.org/downloads/)
* linux 環境，創建一個 sonar 帳戶，把 sonar資料夾群組權限改為 sonar

``` chown -R sonar:sonar ```
* Start SonarQube

``` /bin/sonar.sh start ```
* Sonar, by default, creates an **Administrator account** with username **admin** and password **admin**.

* [GitLab Personal access tokens](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html)

* [SonarScanner](https://docs.sonarqube.org/latest/analyzing-source-code/scanners/sonarscanner/)

> Visit the [official documentation of the Scanner](https://redirect.sonarsource.com/doc/download-scanner.html) to download the latest version, and add the **bin directory** to the **%PATH%** environment variable