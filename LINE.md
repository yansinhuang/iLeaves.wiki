# Create a LINE Developers Account
Since this project is closely connected with LINE, you need to first register a business account at [LINE Developers](https://developers.line.biz/en/).

# Create a New Channel
Apply for a **LINE Login Channel**. If you're only use it for testing, you only need the free plan.

# LIFF
## Create LIFF
At **LINE Developers**, go to **LIFF** and click **Add** to create a new LIFF app. For the back-end of this project, we will need 3 LIFF apps. Please create them and put `{YOUR_HOSTING_URL}/signIn/`, `{YOUR_HOSTING_URL}/reject_sub/` and `{YOUR_HOSTING_URL}/reject_super/` at **EndPoint URL** respectively. Once completed, go to `src/config/index.js` and copy your **LIFF URL** to `config.liff.signInPage`, `config.liff.reject_sub` and `config.liff.reject_super`.

![LIFF URL](https://github.com/yansinhuang/iLeaves/blob/master/pictures/wiki/LIFF.png)

# Rich Menu
這裡我們需要創建4個Rich Menus，分別是`MAIN`、`SIGNIN`、`SETTING`、`PUNCHIN`。
## Create Rich Menu
1. 在創建前，請先將[此頁](https://github.com/yansinhuang/iLeaves/tree/master/richmenu)檔案內的`{YOUR_LIFF_URL}`替換為你的前端頁面網址
2. 使用`https://api.line.me/v2/bot/richmenu`創建Rich Menu，並在`body`帶入剛剛修改好的檔案
3. 創建成功後，你會取得4組Rich Menu ID

## Upload Rich Menu Image
使用`https://api.line.me/v2/bot/richmenu/{RICHMENU_ID}/content`為你的Rich Menus上傳圖片，並在`RICHMENU_ID`帶入[上一步](#Create-Rich-Menu)獲得的Rich Menu ID、在`body`帶入[此頁](https://github.com/yansinhuang/iLeaves/tree/master/pictures/richmenu)的圖片。

## Set the Default Rich Menu
使用`https://api.line.me/v2/bot/user/all/richmenu/{RICHMENU_ID}`設定預設的Rich Menu，並在`RICHMENU_ID`帶入[上一布](#Create-Rich-Menu)獲得的`SIGNIN`Rich Menu ID。

# Set Configuration
請在**LINE Developers**中執行以下1-4步驟：
1. 打開**Basic Settings**，將**Channel ID**複製到`src/config/index.js`內的`config.line.id`中。
2. 打開**Basic Settings**，將**Channel secret**複製到`src/config/index.js`內的`config.line.secret`中。
3. 打開**Messaging API>Channel access token>Channel access token (long-lived)**，點選**issue**以產生**Channel access token**，並將產生的token複製到`src/config/index.js`內的`config.line.accessToken`中。
4. 打開**Messaging API>Webhook settings>Webhook URL**，將`{YOUR_API_URL}/message/linewebhook`填入該欄位，並點選**Verify**。`YOUR_API_URL`可以在[此步驟](https://github.com/yansinhuang/iLeaves/wiki/Firebase)使用的Firebase Console中的**Functions>資訊主頁**中找到。

![YOUR_API_URL](https://github.com/yansinhuang/iLeaves/blob/master/pictures/wiki/webhook.png)
5. 將[此步驟](#Create-Rich-Menu)獲得的4組Rich Menu ID分別複製到`src/config/index.js`內的`config.richmenu.MAIN`、`config.richmenu.SIGNIN`、`config.richmenu.SETTING`、`config.richmenu.PUNCHIN`中。