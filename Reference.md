Hayabusa 的規則都放在 Yamato Security 的 hayabusa-rules 庫，主要有兩個來源：

markdown table

來源	內容	特色
SigmaHQ（社群，最大宗）	全球資安人員共同維護，共 3000 多條。最新版 r2026-07-01 新增 20 條、更新 60 條、修正 22 條	Yamato 會先轉換再收錄：補上 Channel 和 EventID，並把 process_creation 等規則改寫成也能套用在 Windows 內建記錄，不一定要裝 Sysmon
Yamato Security 自寫	Hayabusa 團隊自己寫的規則	多一個 details 欄位，告警時直接顯示重點資訊；每條都用樣本記錄測過；支援 Sigma 沒有的比對方式，例如 |equalsfield

兩個來源加起來 4000 多條，規則庫分成兩種目錄：

builtin/：Windows 內建記錄（Security、System、PowerShell 等），按記錄類型再細分
sysmon/：需要裝 Sysmon 才有的記錄，你的環境用得上

等級從 informational、low、medium、high 到 critical。informational 只算一般事件，low 以上才算告警。另外有一份 noisy（容易誤報）清單，預設不載入。

授權是 DRL 1.1，個人和公司內部都能免費用。規則數量和組成比例官方頁面沒寫，上面的 4000 多條和 3000 多條是之前查到的數字。要看你本機實際載入幾條，執行 hayabusa dfir-timeline 時開頭的統計會列出來。