# API Endpoints - stats

## GET /1.2/status/stats

Returns some headline statistics from the API database

### GET Parameters:
<table>
<tr><th>Field</th> 	<th>Example Payload</th></tr>
<tr><td>email</td> 	<td>API user's email account</td></tr>
<tr><td>date</td> 	<td>Date of request (YYYY-MM-DD HH24:MI:SS)</td></tr>
<tr><td>signature</td> 	<td>User Private Key 

`hex_hmac(date, $secret)`
</td></tr>
</table>

Returns some headline statistics from the API database

`blocked_sites_detected_default_filter` was added 20140704, to provide a count of 
unique sites (URLs) that were blocked on networks set to their default filter strength. 
`blocked_sites_detected` provides a count of blocked URLs across all networks at all strengths.

### Response

```json

{
 "success": true,
 "stats": {
   "urls_reported": 9999,
   "urls_tested": 999,
   "blocked_sites_detected": 99,
   "blocked_sites_detected_default_filter": 79
  }
}
```

}
## GET /1.2/status/isp-stats

Returns URL status totals broken down by ISP/Filter level
### GET Parameters:

<table>
<tr><th>Field</th> 	<th>Example Payload</th></tr>
<tr><td>email</td> 	<td>API user's email account</td></tr>
<tr><td>date</td> 	<td>Date of request (YYYY-MM-DD HH24:MI:SS)</td></tr>
<tr><td>signature</td> 	<td>User Private Key 

`hex_hmac(date, $secret)`
</td></tr>
</table>

Useful for showing a league table of ISP blocking.

### Response

```json
{
 "success": true,
 "isps": {
   "ISP1": {"ok":99,"blocked":10,"error":15,"timeout":0,"total":124},
   "ISP2": {"ok":79,"blocked":10,"error":15,"timeout":0,"total":104}
 }
}
```

## GET /1.2/status/daily-stats

Retrieves time-series statistics, updated daily

## GET parameters
<table>
<tr><th>Field</th> 	<th>Example Payload</th></tr>
<tr><td>email</td> 	<td>API user's email account</td></tr>
<tr><td>date</td> 	<td>Date of request (YYYY-MM-DD HH24:MI:SS)</td></tr>
<tr><td>days</td> 	<td>(optional) number of days data to return, ending with the current date. Default is 84 days.</td></tr>
<tr><td>signature</td> 	<td>User Private Key 

`hex_hmac(date, $secret)`
</td></tr>
</table>

### Response

A series of dates with a stats stanza corresponding to each day.

**blocked**: the number of blocked sites from the reference set (the alexa 100k, as with /status/stats)



More entries to be added as required.

```json

{
  "success":true,
  "stats":{
    "2015-06-02":{"blocked":36},
    "2015-06-03":{"blocked":31},
    "2015-06-04":{"blocked":29},
    "2015-06-05":{"blocked":34}
  }
}
```

