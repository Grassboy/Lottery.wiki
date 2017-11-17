Lottery 抽獎程式
================

## Firebase 設定方式

連線至 https://firebase.google.com/    
登入 google 帳號 (沒有 google 帳號 or 不想用自己 google 帳號的，請自行申請新的帳號)      
![登入 Google 帳號](http://i.imgur.com/kOX5euv.png)

按下 "Get Start"    
![Get Start](https://i.imgur.com/ft289C7.png)

選擇 "新增專案"    
![新增專案](https://i.imgur.com/mpumOPv.png)

輸入專案資訊    
![輸入專案資訊](http://i.imgur.com/eXiWAJb.png)

一個 Firebase 專案就降子建立完畢了…點進該專案    
![專案建好了](http://i.imgur.com/ZIwY0mG.png)

點選 DEVELOP -> Authentication    
![Authentication](https://i.imgur.com/DLng2wD.png)

選擇 "設定登入方式"    
![設定登入方式](http://i.imgur.com/ollfZf6.png)

在"電子郵件/密碼"項目按下編輯圖示(一支筆)   
然後啟用→儲存，如下圖：    
![啟用 email 認證](http://i.imgur.com/bpgsvIx.png)

OAuth 重新導向網域設定…   
按下新增網域→加入 grassboy.github.io → 新增，如下圖：    
![OAuth 設定](http://i.imgur.com/rNwLhQb.png)

點選"使用者"分頁   
新增使用者→指定要登入 firebase 的 email 和 密碼 → 按下"新增使用者"    
![新增使用者](http://i.imgur.com/Zig9wyW.png)

這時候你已完成了 Firebase 端的設定，接下來要把設定值丟給尾牙抽獎程式…

## 設定抽獎程式

請先在 Firebase 後台開啟 "Project Overview" 那頁    
![project overview](https://i.imgur.com/o1hzyt6.png)

點選"將 Firebase 加入您的網路應用程式"    
![Firebase Web](https://i.imgur.com/Tfr0AqN.png)

會跳出一個對話方塊，中間有要貼到抽獎程式的設定：    
![Firebase 設定](https://i.imgur.com/vevagxm.png)

打開抽獎程式→進行系統設定    
![系統設定](http://i.imgur.com/7osIQo5.png)

捲到「Firebase 設定部分」，把 Firebase 的設定填入    
![設定 Firebase](http://i.imgur.com/kPDUht3.png)   
注意：上方 email 的部分是先前新增給 Firebase project 的 email

按下「匯出設定檔」→ 下載 config.js→蓋掉原本的 lottery/javascript/config.js 即可套用新的設定

套用新的設定之後，按下「啟動系統」，第一次他可能會問該 email 的密碼，輸入完密碼後，   
如果他沒有提示「目前位於 demo 模式下...」，而直接回「登入成功」   
恭喜您，您已完成 Firebase 備援機制的設定   