Lottery 抽獎程式
================

## justfont 設定方式

連線至 http://www.justfont.com 

註冊一個 justfont 帳號 (免費帳號即可)   
註冊完後登入，會出現下圖介面，點選新增專案   
![JustFont Add Project](http://i.imgur.com/vs8IHTN.png)


專案名稱打 `Lottery`  
設定網址打 `localhost`   
如下圖   
![JustFont Setting Project](http://i.imgur.com/sfTPsyb.png)

新增完畢後，在字型清單上找到`王宗漢特黑體`，點選「加入」，如下圖   
![JustFont Add Font](http://i.imgur.com/qvWqGqm.png)

加入後，點選右上角「管理專案」，如下圖   
![JustFont Manage Project](http://i.imgur.com/141i2PR.png)

在專案管理頁面，點選「匯出至 JS」按鈕，如下圖   
![JustFont Export Project](http://i.imgur.com/KbRwVMC.png)

此時會跳出「立即取得 Script」畫面，請將第一個文字方塊的內容全選→複製，如下圖：   
![JustFont Code Copy](http://i.imgur.com/XOU4MmV.png)

## 總結

剛才您已將 JustFont 的設定資訊複製到剪貼簿，接著請到 data/config.js 下，
把 `justfont_conf` 下面那一行 `<link` 開頭的文字全選，再貼上剛才複製的文字，如下圖    
![JustFont Conf](http://i.imgur.com/wTuja3q.png)
恭喜，您已完成了 justfont 的設定