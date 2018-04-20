## **API Changelog**

<span style="color:red">some **January 04, 2018 - Lines API** text</span>

__Sr.No.__ | **Summary**
------------ | -------------
1|**Fix**: v1/odds/special - When contestant line is no longer offered, delta calls on API should return contestant lline with null price
2 | **Fix**: v1/line/special - API incorrectly returns successful response for offline events and when wager cutoff is in the past
3  | 	**Fix**: /v1/line/special returns {"status": "OFFLINE"} when a contestant line is not offered (price = null)
4  |	**Fix**: v1/fixtures/settled for Tennis sometimes returns negative value for team1ScoreSets and team2ScoreSets fields




**December 21, 2017 - Lines API**

__Sr.No.__ | **Summary**
------------ | -------------
1|**FIX:** /v1/fixtures/special - eventId filtering not working