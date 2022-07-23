由於目前後臺尚未建置完畢，以下操作皆會以手動呼叫API，詳細可參考此份[API文件](https://ezbot2.docs.apiary.io/#)。

## 申請企業帳號
請填寫[此份表單](https://docs.google.com/forms/d/e/1FAIpQLSfu9wVBvJsymmLp9niJKw-TEO00D2g0dxOFjwCPFElA9Dwwpw/viewform?usp=sf_link)，將有專人與您聯繫。

## 創建部門
- 使用`/department/create`創建部門
- 在尚未創建員工前你只需要輸入`ubn`及`name`，[之後](#設定部門主管)再進行`supervisor`的設定

## 創建員工帳號
- 使用`/staff/create`創建員工帳號
- 你需要輸入員工的基本資訊，並為其設定一組預設密碼

## 設定部門主管
使用`/department/update`設定部門主管。