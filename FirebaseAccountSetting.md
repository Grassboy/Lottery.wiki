Lottery 抽獎程式
================

## Firebase 設定方式

連線至 http://firebase.com

註冊一個 Firebase 帳號(免費帳號即可)   
註冊完畢後，會出現下圖介面，點選 Manage App   
![Firebase 設定](http://i.imgur.com/QG3X8z9.png)

點選 Security & Rules 進行權限設定   
![Firebase 權限設定](http://i.imgur.com/qFzddTu.png)


將原本預設的規則全選刪除   
![Firebase Rule Setting](http://i.imgur.com/Dxr2jTE.png)

改貼下面這段  
``` javascript
{
  "rules": {
    "auth": {
      "$uid": {
        ".read": "auth != null",
        ".write": "auth != null"
      }
    }
  }
}
```

貼完後按 SAVE RULES，如下圖：   
![Firebase Rule Save](http://i.imgur.com/9udLBYK.png)

點選介面左方的 Login & Auth，如下圖：   
![Firebase Rule Save](http://i.imgur.com/2KFR1PO.png)

進去後，先勾選 `Enable Email & Password Authentication`
![Firebase Auth Setting](http://i.imgur.com/hs33wKe.png)

勾選之後，多出一大堆表格，別嚇到，直接捲到下面的  Registered Users，並選擇 Add User，如下圖：
![Firebase Add User](http://i.imgur.com/RlVkphV.png)

點下去後，輸入 Email 和密碼，並且按 Add User 送出，如下圖：
![Firebase Add User Form](http://i.imgur.com/S7HPWBS.png)

如此一來 Firebase 就設定完畢了！
整個抽獎系統到時就會拿這組 email 和密碼作為系統的權限控管喲~

## 總結：
經過了一連串的設定，您將得到三個重要資訊
 * email: 登入 Firebase 的 email 帳號
 * 密碼: 對應到該帳號的密碼
 * Firebase 主機資訊: 到時抽獎系統要連上的 firebase server 位置，可在 Firebase 頁面點選 Data，瀏覽器顯示的網址即為主機資訊(以下圖而言，`https://new-server-1234.firebaseio.com` 即為我們要的 server 位置)
![Firebase Server Information](http://i.imgur.com/BRuZUQB.png)

接著請將 email 與 Firebase 主機資訊 貼到 `data/config.js` 下，如下圖：   
![Firebase Conf](http://i.imgur.com/XiPKwmv.png)   
您就完成了 Firebase 的設定了