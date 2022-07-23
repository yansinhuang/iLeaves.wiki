iLeaves's server and database are deployed on Firebase. To clone this project, you first need to create a project on Firebase.

# Create a Firebase Project
Create a Firebase Project at [Firebase console](https://console.firebase.google.com/u/0/).

# Initialize the SDK
Follow the following steps to create a **Private Key** for your Firebase Project. Refer this [document](https://firebase.google.com/docs/admin/setup?authuser=0#initialize-sdk) for more details.
```
1. In the Firebase console, open Settings > Service Accounts.

2. Click Generate New Private Key, then confirm by clicking Generate Key.
```
![](https://github.com/yansinhuang/iLeaves/blob/master/pistures/databaseURL.png) <br/>
完成後，請將此步驟所產生的JSON file中的內容，複製到`src/config/index.js`內的`config.credential`中，並將顯示於畫面中的`databaseURL`複製到`src/config/index.js`內的`config.firebase.databaseUrl`中。

![databaseURL](https://github.com/yansinhuang/iLeaves/blob/master/pictures/wiki/databaseURL.png)

# Set API Key
請將**一般設定**中的**網路API金鑰**複製到`src/config/index.js`內的`config.firebase.apiKey`中。

# Deploy
最後，請執行以下代碼，將專案部署至Firebase:
> yarn build <br/>
> firebase deploy --only functions