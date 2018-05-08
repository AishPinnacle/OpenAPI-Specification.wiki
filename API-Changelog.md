<img _ngcontent-c2="" src="https://avatars2.githubusercontent.com/u/31601407?s=70&amp;u=f3c6e1cfc8a26665e4a4df6d8da4a7ee527aeceb&amp;v=4" style="background-color: transparent;"> 

                   
 ##  **API Changelog**


**April 23, 2018 - Lines API**

<table class="wrapped relative-table confluenceTable tablesorter tablesorter-default stickyTableHeaders" style="width: 85.6829%; padding: 0px;" role="grid"><colgroup><col style="width: 4.22806%;"><col style="width: 51.3133%;"><col style="width: 24.6637%;"></colgroup><thead class="tableFloatingHeaderOriginal" style="position: static; margin-top: 0px; left: 325px; z-index: 3; width: 952px;"></thead><thead class="tableFloatingHeader" style="display: none;"><tr role="row" class="tablesorter-headerRow"><th class="confluenceTh tablesorter-header sortableHeader tablesorter-headerUnSorted" data-column="0" tabindex="0" scope="col" role="columnheader" aria-disabled="false" unselectable="on" aria-sort="none" aria-label="Sr. No.: No sort applied, activate to apply an ascending sort" style="user-select: none;"><div class="tablesorter-header-inner">Sr. No.</div></th><th class="confluenceTh tablesorter-header sortableHeader tablesorter-headerUnSorted" data-column="1" tabindex="0" scope="col" role="columnheader" aria-disabled="false" unselectable="on" aria-sort="none" aria-label="Summary: No sort applied, activate to apply an ascending sort" style="user-select: none;"><div class="tablesorter-header-inner">Summary</div></th><th colspan="1" class="confluenceTh tablesorter-header sortableHeader tablesorter-headerUnSorted" data-column="2" tabindex="0" scope="col" role="columnheader" aria-disabled="false" unselectable="on" aria-sort="none" aria-label="Comments: No sort applied, activate to apply an ascending sort" style="user-select: none;"><div class="tablesorter-header-inner">Comments</div></th></tr></thead><tbody aria-live="polite" aria-relevant="all"><tr role="row"><td colspan="1" class="confluenceTd">1</td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><p><strong>Feature:</strong></p><p>To determine if an event is open for betting , previously clients were supposed to check the event status&nbsp; in /fixtures response.</p><p>New version eliminates a need for that, when event goes offline , delta /odds call will return empty period, like this:</p>

```
{
               "id": 484668876,
               "periods": [
                   {
                       "lineId": 217892091,
                       "number": 0,
                       "cutoff": "2018-05-10T15:19:00Z"
                   }
               ]
           }
```


<div><div id="highlighter_502646" class="syntaxhighlighter sh-midnight nogutter  js"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help"></a></span></div><table border="0" cellpadding="0" cellspacing="0"><tbody><tr>
</div></div><p> as soon as the event goes online again,&nbsp; delta /odds will return updated period</p>

```
{
                  "id": 484668876,
                  "periods": [
                      {
                          "lineId": 217892121,
                          "number": 0,
                          "cutoff": "2018-05-10T15:19:00Z",
                          "maxSpread": 375,
                          "spreads": [
                              {
                                  "hdp": -1,
                                  "home": -109,
                                  "away": -108
                              }
                          ]
                      }
                  ]
              }

```
<div><div id="highlighter_371782" class="syntaxhighlighter sh-midnight nogutter  js"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help"></a></span></div><table border="0" cellpadding="0" cellspacing="0"><tbody><tr></tr></tbody></table></div></div>
</div></div><p>&nbsp;&nbsp;</p><p>This would allow clients to speed up the decision process as there is now more need to frequently check the /fixtures, as a consequence, clients can reduce the frequency of /fixtures call.</p></div></td><td colspan="1" class="confluenceTd"><br></td></tr></tbody></table>



**April 09, 2018** **- Lines API**

<table class="wrapped relative-table confluenceTable tablesorter tablesorter-default stickyTableHeaders" style="width: 85.6829%; padding: 0px;" role="grid"><colgroup><col style="width: 4.22806%;"><col style="width: 51.3133%;"></colgroup><thead class="tableFloatingHeader" style="display: none;"><tr role="row" class="tablesorter-headerRow"><th class="confluenceTh tablesorter-header sortableHeader tablesorter-headerUnSorted" data-column="0" tabindex="0" scope="col" role="columnheader" aria-disabled="false" unselectable="on" aria-sort="none" aria-label="Sr. No.: No sort applied, activate to apply an ascending sort" style="user-select: none;"><div class="tablesorter-header-inner">Sr. No.</div></th><th class="confluenceTh tablesorter-header sortableHeader tablesorter-headerUnSorted" data-column="1" tabindex="0" scope="col" role="columnheader" aria-disabled="false" unselectable="on" aria-sort="none" aria-label="Summary: No sort applied, activate to apply an ascending sort" style="user-select: none;"><div class="tablesorter-header-inner">Summary</div></th></tr></thead><tbody aria-live="polite" aria-relevant="all"><tr role="row"><td colspan="1" class="confluenceTd">3</td><td colspan="1" class="confluenceTd"><p><strong>Feature: I</strong>ntroduced toCurrencyCode query parameter in <span>/odds</span>. We now <span>support returning limits in different currencies. </span></p><p><span><span>For more details please check </span></span><a href="https://pinnacleapi.github.io/linesapi#operation/Odds_Straight_V1_Get" class="external-link" rel="nofollow">https://pinnacleapi.github.io/linesapi#operation/Odds_Straight_V1_Get</a></p></td></tr><tr role="row"><td colspan="1" class="confluenceTd">2</td><td colspan="1" class="confluenceTd"><p><strong>Feature: </strong>N<span>ew property altTeaser in the /fixtures. Specifies</span> whether an event is offer with alterantive teaser points. Events with alternative teaser points may vary from the teaser definition in /teaser/groups</p><p><span>For more details please check</span><span> </span><a href="https://pinnacleapi.github.io/linesapi#operation/Fixtures_V1_Get" class="external-link" rel="nofollow">https://pinnacleapi.github.io/linesapi#operation/Fixtures_V1_Get</a></p></td></tr><tr role="row"><td colspan="1" class="confluenceTd">1</td><td colspan="1" class="confluenceTd"><div class="content-wrapper"><p><strong>New Feature: </strong>New property parentId in the /fixtures</p><p><span>ParentId can be used to group associated events to the "parent" pre-game event, like in the example below:</span></p><p><span><br></span></p><div class="code panel pdl conf-macro output-block" style="border-width: 1px;" data-hasbody="true" data-macro-name="code"><div class="codeContent panelContent pdl">

```
{
    "sportId": 29,
    "last": 148671597,
    "league": [
        {
            "id": 2331,
            "name": "Norway - 1st Division",
            "events": [
                {
                    "id": 837721686,
                    "starts": "2018-04-10T17:00:00Z",
                    "home": "Viking Fk",
                    "away": "Mjondalen",
                    "rotNum": "6751",
                    "liveStatus": 1,
                    "status": "O",
                    "parlayRestriction": 2,
                    "parentId": 834342247,
                    "altTeaser": false
                },
                {
                    "id": 834342247,
                    "starts": "2018-04-10T17:00:00Z",
                    "home": "Viking Fk",
                    "away": "Mjondalen",
                    "rotNum": "6751",
                    "liveStatus": 2,
                    "status": "I",
                    "parlayRestriction": 2,
                    "altTeaser": false
                }
            ]
        },
        {
            "id": 6816,
            "name": "Norway - 1st Division Corners",
            "events": [
                {
                    "id": 837721684,
                    "starts": "2018-04-10T17:00:00Z",
                    "home": "Viking Fk (Corners)",
                    "away": "Mjondalen (Corners)",
                    "rotNum": "6751",
                    "liveStatus": 1,
                    "status": "O",
                    "parlayRestriction": 1,
                    "parentId": 834342247,
                    "altTeaser": false
                },
                {
                    "id": 837721615,
                    "starts": "2018-04-10T17:00:00Z",
                    "home": "Viking Fk (Corners)",
                    "away": "Mjondalen (Corners)",
                    "rotNum": "6751",
                    "liveStatus": 2,
                    "status": "I",
                    "parlayRestriction": 1,
                    "parentId": 834342247,
                    "altTeaser": false
                }
            ]
        }
    ]
}
```
</div></div><p>There is a pre-game parent event id 834342247, that has associated live event id 837721686, but also 2 corner events in different league, one for live betting (</p><pre>837721684), while the other one for pre-game (837721615)</pre><p>Introduction of parentid eliminates a need for rotation numbers. Please note that in the next version of /fixtures, rotNum property will be decomissioned.</p><p><span>For more details please check </span><a href="https://pinnacleapi.github.io/linesapi#operation/Fixtures_V1_Get" class="external-link" rel="nofollow">https://pinnacleapi.github.io/linesapi#operation/Fixtures_V1_Get</a></p></div></td></tr></tbody></table>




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
