# HR Management Interface
As this [page](https://github.com/yansinhuang/iLeaves/wiki/HR) mentioned, currently we have make manual API call to manage employees' data. In order to facilitate this process, it's necessary to create user interface for the background management system.

# Social Login
目前的模式是由HR建立員工資料後提供登入資訊給員工，若能串接第三方登入，將能減少HR與員工之間的溝通成本，員工也不需要額外記憶新的帳號密碼。

# 打卡優化
- 目前的打卡規則為一天中僅能簽到及簽退各1次，較不符合外勤需求。未來可新增外勤打卡功能，僅記錄打卡位置、時間，不限打卡次數。
- 目前可於任何地點打卡，HR需額外校對打卡位置是否正確，未來可考慮限制可打卡範圍（例如：超出公司位置方圓100公尺不得打卡）。

# 員工資訊優化
- 針對年資相關資訊，目前僅記錄員工到職日期，若未來希望走向更完整的人資系統，可考慮新增年資計算功能。