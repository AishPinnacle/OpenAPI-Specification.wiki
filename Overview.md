<img _ngcontent-c2="" src="https://avatars2.githubusercontent.com/u/31601407?s=70&amp;u=f3c6e1cfc8a26665e4a4df6d8da4a7ee527aeceb&amp;v=4" style="background-color: transparent;"> 


Pinnacle API is a RESTful service for straight, special, parlays and teasers betting on all sports. 



Please note that in order to access Pinnacle API, you must have a funded account.

**Data Formats**

Pinnacle API supports only JSON format.

HTTP Request must have:
    Accept: application/json

POST HTTP Request must have JSON body content and:
    Content-Type: application/json

**Compression**

Pinnacle API supports HTTP compression. We strongly recommend using compression as it would give the best performance.

Please make sure to set the User Agent http header or compression might not work.

**Date Time Format**

All dates and times are in GMT time zone, ISO 8601 format

**Deduplication**

When a client issues a network request, it is always possible for the request to timeout or return an error status code indicating that the bet may not have been accepted. This opens up the possibility of the same request being sent more than once, which could create duplicate bets. Deduplication is a technique to avoid creating these duplicates when retrying a create request. We do the deduplication automatically for you.  

If the bet is accepted, we store the uniqueRequestId in the system for 30 min. If you try again within that time range to place a bet with the same uniqueRequestId, you will get the appropriate error.

All place bet requests support deduplication.