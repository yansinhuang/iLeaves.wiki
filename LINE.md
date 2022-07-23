# Create a LINE Developers Account
Since this project is closely connected with LINE, you need to first register a business account at [LINE Developers](https://developers.line.biz/en/).

# Create a New Channel
Apply for a **LINE Login Channel**. If you're only use it for testing, you only need the free plan.

# LIFF
## Create LIFF
At **LINE Developers**, go to **LIFF** and click **Add** to create a new LIFF app. For the back-end of this project, we will need 3 LIFF apps. Please create them and put `{YOUR_HOSTING_URL}/signIn/`, `{YOUR_HOSTING_URL}/reject_sub/` and `{YOUR_HOSTING_URL}/reject_super/` at **EndPoint URL** respectively. Once completed, go to `src/config/index.js` and copy your **LIFF URL** to `config.liff.signInPage`, `config.liff.reject_sub` and `config.liff.reject_super`.

![LIFF URL](https://github.com/yansinhuang/iLeaves/blob/master/pictures/wiki/LIFF.png)

# Rich Menu
For this project, we will need for Rich Menus, which are `MAIN`, `SIGNIN`, `SETTING` and `PUNCHIN`.

## Create Rich Menu
1. Before we start to create them, please first replace the `{YOUR_LIFF_URL}` in the files at this [folder](https://github.com/yansinhuang/iLeaves/tree/master/richmenu) with your front-end web URLs.
2. Create Rich Menus through the API call `https://api.line.me/v2/bot/richmenu` and replace `body` with the files you just updated in Step 1.
3. Once completed, you will obtain 4 Rich Menu IDs. Keep them properly for later use.

## Upload Rich Menu Image
Upload images for your Rich Menus through the API call `https://api.line.me/v2/bot/richmenu/{RICHMENU_ID}/content`. Replace `RICHMENU_ID` with the Rich Menu IDs you have obtained in the [last step](#Create-Rich-Menu). Replace `body` with the images in this [folder](https://github.com/yansinhuang/iLeaves/tree/master/pictures/richmenu).

## Set the Default Rich Menu
Set the default Rich Menu through the API call `https://api.line.me/v2/bot/user/all/richmenu/{RICHMENU_ID}`. Replace `RICHMENU_ID` with the `SIGNIN` Rich Menu ID you have obtained in the [previous step](#Create-Rich-Menu).

# Configuration
Please execute steps 1-4 at **LINE Developers**:
1. Go to **Basic Settings** and find `Channel ID`. Go to `src/config/index.js` and copy `Channel ID` to `config.line.id`
2. Go to **Basic Settings** and find `Channel secret`. Go to `src/config/index.js` and copy `Channel secret` to `config.line.secret`.
3. Go to **Messaging API>Channel access token>Channel access token (long-lived)**. Click **issue** to generate a **Channel access token**. Go to `src/config/index.js` and copy the token generated to `config.line.accessToken`.
4. Go to **Messaging API>Webhook settings>Webhook URL**. Put `{YOUR_API_URL}/message/linewebhook` into that column and click **Verify**. You can find `YOUR_API_URL` at **Functions>Main** at **Firebase Console**, which you have used in this [step](https://github.com/yansinhuang/iLeaves/wiki/Firebase).

![YOUR_API_URL](https://github.com/yansinhuang/iLeaves/blob/master/pictures/wiki/webhook.png)

5. Go to `src/config/index.js`. Copy the 4 Rich Menu IDs, which you have obtained in this [step](#Create-Rich-Menu) to `config.richmenu.MAIN`, `config.richmenu.SIGNIN`, `config.richmenu.SETTING` and `config.richmenu.PUNCHIN`.