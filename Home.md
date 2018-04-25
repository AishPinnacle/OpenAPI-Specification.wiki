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




**Version 7.7** 



<table width="960" height="1041" align="left">
<tbody>
<tr>
<td><strong>Sr. No.</strong></td>
<td align="left"><strong>Summary</strong></td>
</tr>
<tr>
<td>1</td>
<td align="left"><strong>FIX:&nbsp;</strong><span>Appropriate HTTP STATUS CODE on error.</span><br><br>
<table width="904" height="456" align="left">
<tbody>
<tr align="left">
<td align="left"><strong>Endpoint</strong></td>
<td align="left"><strong>Scenario</strong></td>
<td align="left"><strong>Previous Response (HTTP_STATUS)</strong></td>
<td align="left"><strong>New response<strong>&nbsp;(HTTP_STATUS)</strong></strong></td>
</tr>
<tr align="left">
<td align="left"><span>v2/leagues</span></td>
<td align="left"><span>Request Invalid&nbsp;</span></td>
<td align="left"><span>[Error Msg]</span><span>&nbsp;<strong>(200)</strong></span></td>
<td align="left"><span>BAD_REQUEST</span><strong>&nbsp;(400)</strong></td>
</tr>
<tr align="left">
<td align="left">
<p><span>v1/currencies</span></p>
<p>v1/leagues</p>
<p><span>v1/sports</span></p>
<p>v2/leagues&nbsp;</p>
<p><span>v2/sports</span></p>
</td>
<td align="left"><span>Server encountered error during processing</span></td>
<td align="left"><span>Internal server error&nbsp;</span><span><strong>(200)</strong></span></td>
<td align="left"><span>INTERNAL_SERVER_ERROR&nbsp;</span><strong>(500)</strong></td>
</tr>
<tr>
<td>
<p>v1/bets/parlay</p>
<p>v1/fixtures</p>
<p>v1/line/parlay</p>
<p>v1/line/teaser</p>
<p>v1/odds</p>
<p>v1/odds/parlay</p>
<p>v1/odds/teaser</p>
<p>v1/periods</p>
<p>v1/fixtures/special</p>
<p>v1/fixtures/special/settled</p>
</td>
<td><span>Accept header set to application/xml</span></td>
<td><span>INVALID_REQUEST_DATA&nbsp;</span><strong><span>(400)</span></strong></td>
<td><span>ACCEPT_TYPE_NOT_SUPPORTED</span><strong>&nbsp;(406)</strong></td>
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td>2</td>
<td align="left"><strong>IMPROVEMENT:</strong><span> Invalid/missing base text for&nbsp;</span><span>'v1/translations'&nbsp;</span><span>now return <g class="gr_ gr_86 gr-alert gr_gramm gr_inline_cards gr_run_anim Grammar only-ins doubleReplace replaceWithoutSep" id="86" data-gr-id="86">appropriate</g> error message.</span></td>
</tr>
<tr>
<td>3</td>
<td align="left"><strong>FIX:&nbsp;</strong><span>Place Parlay Bet operation now returns '</span><span>LineNotAvailable' instead of '</span><span>OfflineEvent' message for a line that is no longer offered.</span></td>
</tr>
<tr>
<td>4</td>
<td align="left"><strong>FIX:</strong><span>&nbsp;For '/v1/odds/parlay?oddsFormat=Decimal', API now returns odds in requested format for 'Offline' events. It was earlier returning&nbsp;</span><span>odds in&nbsp;</span><span>American format for offline games.</span></td>
</tr>
<tr>
<td>5</td>
<td align="left"><strong><span><strong>IMPROVEMENT:</strong><span></span>&nbsp;</span></strong>For all&nbsp;500 error responses, where <g class="gr_ gr_87 gr-alert gr_gramm gr_inline_cards gr_run_anim Grammar only-ins replaceWithoutSep" id="87" data-gr-id="87">format</g> is <g class="gr_ gr_82 gr-alert gr_spell gr_inline_cards gr_run_anim ContextualSpelling ins-del multiReplace" id="82" data-gr-id="82">json</g>, 'ref' field is returned which contains unique GUID. When contacting Pinnacle support, please include&nbsp;<g class="gr_ gr_88 gr-alert gr_gramm gr_inline_cards gr_run_anim Grammar only-ins doubleReplace replaceWithoutSep" id="88" data-gr-id="88">value</g> for this&nbsp;ref field for <g class="gr_ gr_89 gr-alert gr_gramm gr_inline_cards gr_run_anim Grammar only-ins doubleReplace replaceWithoutSep" id="89" data-gr-id="89">quick</g> response.</td>
</tr>
<tr>
<td>6</td>
<td align="left"><span class="Apple-tab-span"> </span><strong>FIX:</strong> For '/v1/line' calls, handicap is now mandatory irrespective of the casing of the betType parameter value. This doesn't <g class="gr_ gr_90 gr-alert gr_gramm gr_inline_cards gr_run_anim Grammar replaceWithoutSep" id="90" data-gr-id="90"></g>apply for Moneyline.</td>
</tr>
<tr>
<td>7</td>
<td align="left">
<p></p>
<strong><span>FUTURE IMPROVEMENT (<span style="text-decoration: underline;">Planned for December <g class="gr_ gr_92 gr-alert gr_gramm gr_inline_cards gr_run_anim Punctuation only-ins replaceWithoutSep" id="92" data-gr-id="92">15th</g> 2016</span>)</span>:&nbsp;</strong>Output of betId for duplicate UniqueRequestId when placing all types of bets. BetId will be the Id for the previously Accepted bet. For straight and parlay be<g class="gr_ gr_85 gr-alert gr_spell gr_inline_cards gr_run_anim ContextualSpelling" id="85" data-gr-id="85">ts,</g> the response structure will change <g class="gr_ gr_93 gr-alert gr_gramm gr_inline_cards gr_run_anim Grammar multiReplace" id="93" data-gr-id="93">as follows</g>:
<p></p>
<br>
<p><strong>Old Response:</strong>&nbsp;Http Status Code 400</p>
<pre>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"code": "DUPLICATED_REQUEST",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "message": "Please use new uniqueRequestId."<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}</pre>
<br>&nbsp;<br><strong>New Response:</strong>&nbsp;Http Status Code 200&nbsp;<br>
<pre>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"status": "PROCESSED_WITH_ERROR",
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"errorCode": "DUPLICATED_REQUEST",<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"betId": 481392270,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; "uniqueRequestId": "dff9d834-87c4-46c7-8232-06a4dceff9dd"<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; }</pre>
&nbsp;
<p></p>
<p><span style="text-decoration: underline;"><strong>For API client developers:</strong></span> Please implement handling for both old and new formats so your code will correctly handle the transition period.</p>
</td>
</tr>
</tbody>
</table>





**Version 7.6**

**Sr.No.** | **Summary**
------------ | -------------
1 |	**BUG: **API returns XML on /odds and /fixtures when ContentType header value is XML and Accept header is not specified
2|**FEATURE:** Add eventId filter to Get Odds and Get Fixtures call
3|**IMPROVEMENT: **Get CANCELLED Bets performance improvement




**Version 7.5**  

<tbody>
    <TABLE>
<tr>
<td>Sr. No.</td>
<td>Summary</td>
</tr>
<tr>
<td>1</td>
<td align="left"><strong>IMPROVEMENT:</strong> Change on the Get Odds behavior.&nbsp;Events and periods will appear in the response as per the matrix:<br>&nbsp;

<table >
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






