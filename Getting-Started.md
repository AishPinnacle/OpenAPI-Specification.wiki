**Step 1 - Sign Up**

To get started, you would need to create an account.

Please note that in order to access Pinnacle API, the account must be funded.


**Step 2 - Get a List of Offered Sports and Leagues**

You would need to get the list of sports from Get Sports operation. If you are interested in particular leagues, you can get all sport leagues by calling Get Leagues operation.

**Step 3 - Place Bet**

To place a bet, please check the sections How to place a straight bet and How to place a parlay bet

**Step 4 - Get Bets**

To check the status of the placed bet, you need to call Get Bets operation. The recommended way is to use betId.
For bets on live events that are in PENDING_ACCEPTANCE state, you can call Get Bets every 5 sec to get the new status of the bet, if accepted or rejected.


**How to Place a Straight Bet**

**Step 1 - Call Get Fixtures operation**

This will return the list of events that are currently offered. To get updates, use delta requests (with since parameter)


**Step 2 - Call Get Odds operation**

This will return the list of odds that are currently offered. To get updates, use delta requests (with since parameter)


**Step 3 - Get Line (optional)**

Call Get Line operation if you need exact limits or if you are interested in a specific line. Please note that the limits in the Get Odds response are general limits.


**Step 4 - Place Bet**

To place a bet, you need to call Place Bet operation.



Table shows how to do mapping of Get Odds operation response to Place Bet and Get Line request.


<table width="100%">
<tbody>
<tr><th width="30%"><strong>Parameter</strong></th><th width="70%"><strong>Get Odds response parameter</strong></th></tr>
<tr>
<td>sportId</td>
<td>sportId</td>
</tr>
<tr>
<td>leagueId</td>
<td>League Type -&gt; id</td>
</tr>
<tr>
<td>eventId</td>
<td>Event Type -&gt; id</td>
</tr>
<tr>
<td>periodNumber</td>
<td>Period Type -&gt; number</td>
</tr>
<tr>
<td>team</td>
<td>
<p>Depends on selected odds from:<br><br>· Spread Type<br>· Moneyline Type<br>· Team Total Points<br><br>check the value in the corresponding Get Leagues Response -&gt; League Type -&gt; homeTeamType and set the appropriate value.</p>
<p><strong>Example 1:</strong><br><br>Given:<br>&nbsp;&nbsp; &nbsp;homeTeamType="Team1"<br>When:<br>&nbsp;&nbsp; &nbsp;Selected odds is Spread Type -&gt; away<br>Then:<br>&nbsp;&nbsp; &nbsp;team=Team2<br><br><strong>Example 2:</strong></p>
<p>When:<br>&nbsp;&nbsp; &nbsp;Selected odds is Moneyline Type -&gt; draw<br>Then:<br>&nbsp;&nbsp; &nbsp;team=Draw<br><br><strong>Example 3:</strong><br><br>Given:<br>&nbsp;&nbsp; &nbsp;homeTeamType="Team2"<br>When:<br>&nbsp;&nbsp; &nbsp;Selected odds is Team Total Points Type -&gt; away<br>Then:<br>&nbsp;&nbsp; &nbsp;team=Team1</p>
</td>
</tr>
<tr>
<td>handicap</td>
<td>Spread Type -&gt; hdp<br>Total Points Type -&gt; points<br>Team Total Points Type -&gt; Total Points Type -&gt; points</td>
</tr>
<tr>
<td>lineId</td>
<td>Period Type -&gt; lineId</td>
</tr>
<tr>
<td>altLineId</td>
<td>Spread Type -&gt;altLineId<br>Total Points Type -&gt; altLineId <br><br></td>
</tr>
</tbody>
</table>
