## **API Changelog**

**January 04, 2018 - Lines API** 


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


**October 11, 2017 - Bets API**

__Sr.No.__ | **Summary**
------------ | -------------
1|**FEATURE**: New operation /v2/bets/straight New feature (fillType), give more flexibility to the client when specifying stake amount.   When betting on events with live delay, bet id is not in the response. Client has to use uniqueRequestId to check if the bet was accepted or not, by calling v2/bets?uniqueRequestIds={,}. For danger zone live betting, we still return betId in the response.In case of successful place bet call, we return bet object now.Status NOT_ACCEPTED is introduced as a replacement of REJECTED.  For more details see https://pinnacleapi.github.io/betsapi#operation/Bets_StraightV2
2 | **FEATURE:** New operation /v2/bets/straight Query bets by uniqueRequestId is now supported in /v2/bets only. For more details see https://pinnacleapi.github.io/betsapi#tag/Get-Bets 
3  | 	**BUGFIX:** Place bet operations return proper error in case of zero stake
4  | **DECOMMISSIONING:** /v1/bets/place will be decommissioned January 15th 2018 , please migrate to /v2/bets/straight 
5  |    **DECOMMISSIONING:** /v1/bets will be decommissioned January 15th 2018 , please migrate to /v2/bets


### **Archive - API Release Notes**
**Date** | **Version**
------------ | -------------
20-Sep-2017|7.12
27-Jul-2017 | 7.11
19-Jul-2017 | 7.10
03-May-2017|7.9
13-Dec-2016|7.8
10-Nov-2016 | 7.7
30-Aug-2016 | 7.6
21-Jul-2016|7.5


**Version 7.12**

**Sr.No.** | **Summary**
------------ | -------------
1|**FEATURE:** fixtures/settled now returns Team1ScoreSets and Team2ScoreSets for Tennis
2 |**FIX:** Odds and Fixtures now filters using the EventIds when the LeagueIds are not provided
3|**FIX:** Translations should now properly handle "+" character from the querystring
4|**FIX:** v2/leagues now returns "400 - Bad Request" when provided with invalid sportId
5|**FIX:** Specials: Incorrect contestant prices in '/v1/odds/special'. '/v1/line/special' returns correct price.

**Version 7.11**


##### **Lines API and Bets API**

**Sr.No.** | **Summary**
------------ | -------------
1|**FEATURE:** fixtures/settled now returns Team1ScoreSets and Team2ScoreSets for Tennis




**Version 7.10**


**Lines API**

**Sr.No.** | **Summary**
------------ | -------------
1|**FIX:** 500 Internal Error on Get Parlay Line
2 |**FIX:** Incorrect Limits for certain customers on Get Line
3|**FIX:** Add league name to the Get Fixtures response


**Bets API**

**Sr.No.** | **Summary**
------------ | -------------
1|**FEATURE**: New operation Get Betting Status
2 |**FEATURE**: isMaxStakeBet, new property in the Place Bet request 
3|**FEATURE**: updateSequence, new property in the Get Bets response for all bet types.


**Version 7.9**


**Sr.No.** | **Summary**
------------ | -------------
1|**IMPROVEMENT**: Performance optimizations when querying lines
2 |**FIX**: Parlay odds returning incorrect values
3|**FEATURE**:FEATURE: New Contest Limits calculation



**Version 7.8**


**Sr.No.** | **Summary**
------------ | -------------
1|**FEATURE:** NEW OPERATION ['/v1/cancellationReasons'] - Get cancellation reasons API call
2 |**FEATURE:** 'cancellationReason' field added to response for 'v1/bets', 'v1/fixures/settled' and 'v1/fixtures/special/settled' operations




**Version 7.7** INCOMPLETE

**FIX:** Appropriate HTTP STATUS CODE on error.

**Endpoint** | **Scenario**|**Previous Response (HTTP_STATUS)** | **New response (HTTP_STATUS)**
------------ | -------------|------------ | -------------
v2/leagues | Request Invalid |[Error Msg] (200) |	BAD_REQUEST (400)
v1/currencies,v1/leagues,v1/sports,v2/leagues,v2/sports| Server encountered error during processing |Internal server error (200) |INTERNAL_SERVER_ERROR (500)                                                                                                                                                                           
v1/bets/parlay,v1/fixtures,v1/line/parlay,v1/line/teaser,v1/odds, v1/odds/parlay,v1/odds/teaser,v1/periods,v1/fixtures/special,v1/fixtures/special/settled| Accept header set to application/xml |INVALID_REQUEST_DATA (400)|ACCEPT_TYPE_NOT_SUPPORTED (406)





**Version 7.6**

**Sr.No.** | **Summary**
------------ | -------------
1 |	**BUG: **API returns XML on /odds and /fixtures when ContentType header value is XML and Accept header is not specified
2|**FEATURE:** Add eventId filter to Get Odds and Get Fixtures call
3|**IMPROVEMENT: **Get CANCELLED Bets performance improvement




**Version 7.5**  INCOMPLETE

**Sr.No.** | **Summary**
------------ | -------------
1|**IMPROVEMENT:** Change on the Get Odds behavior. Events and periods will appear in the response as per the matrix:         
2|**IMPROVEMENT:** HTTP status/Response codes adjusted
3|**FEATURE:** Added eventCount to Get Leagues and Get Sports response
4|**FEATURE:** Added new operation Get Periods, to return all sport periods                                          GET /v1/periods?sportid={sportid}
5|IMPROVEMENT: PlaceBet (straight) operation returns accepted price (only for ACCEPTED bets)
6|FEATURE: Added more currencies to the Get Currencies response




<tbody>
    <TABLE>
<tr>
<td>Sr. No.</td>
<td>Summary</td>
</tr>
<tr>
<td>1</td>
<td align="left"><strong>IMPROVEMENT:</strong> Change on the Get Odds behavior.&nbsp;Events and periods will appear in the response as per the matrix:<br>&nbsp;

<table class="confluenceTable" width="881" height="78">
<tbody>
<tr><td> </td><th colspan="2" class="confluenceTh">Event with&nbsp;<span>all</span>&nbsp;periods in the past</th><th colspan="2" class="confluenceTh">Event with&nbsp;<span>at least one&nbsp;</span>period in the future</th></tr>
<tr><th colspan="1" class="confluenceTh"><strong>Operation/API Version</strong></th>
<td colspan="1" class="confluenceTd"><strong>v7.5</strong></td>
<td colspan="1" class="confluenceTd"><strong>v7.4</strong></td>
<td colspan="1" class="confluenceTd"><strong>v7.5</strong></td>
<td colspan="1" class="confluenceTd"><strong>v7.4</strong></td>
</tr>
<tr><th class="confluenceTh">Get Odds Snapshot</th>
<td colspan="1" class="confluenceTd">No</td>
<td colspan="1" class="confluenceTd">Yes</td>
<td colspan="1" class="confluenceTd">Yes</td>
<td colspan="1" class="confluenceTd">Yes</td>
</tr>
<tr><th colspan="1" class="confluenceTh">Get Odds Delta</th>
<td colspan="1" class="confluenceTd">Yes<strong>*</strong></td>
<td colspan="1" class="confluenceTd">Yes</td>
<td colspan="1" class="confluenceTd">Yes<strong>*</strong></td>
<td colspan="1" class="confluenceTd">Yes</td>
</tr>
</tbody>
</table>

<p><strong>*&nbsp;GetOdds will return empty period if the cutoff time is in the past, similar to following:</strong></p>
<p>{"periods": [{</p>
<p>&nbsp; &nbsp; "lineId": 314110088,<br>&nbsp; &nbsp; "number": 0,<br>&nbsp; &nbsp; "cutoff": "2016-06-22T21:00:00Z"<br>}]}</p>
</td>
</tr>

<tr>
<td>2</td>
<td align="left"><strong>IMPROVEMENT:</strong> HTTP status/Response codes adjusted</td>
</tr>
<tr>
<td>3</td>
<td align="left"><strong>FEATURE:</strong> Added eventCount to Get Leagues and Get Sports&nbsp;response</td>
</tr>
<tr>
<td>4</td>
<td align="left">
<p><strong>FEATURE:</strong> Added new operation Get Periods, to return all sport periods</p>
<p>GET&nbsp;/v1/periods?sportid={sportid}</p>
</td>
</tr>
<tr>
<td>5</td>
<td align="left"><strong>IMPROVEMENT:</strong> PlaceBet (straight) operation returns accepted price (only for ACCEPTED bets)</td>
</tr>
<tr>
<td>6</td>
<td align="left"><strong>FEATURE:</strong> Added more currencies to the Get Currencies response</td>
</tr>
    </TABLE>

</tbody>