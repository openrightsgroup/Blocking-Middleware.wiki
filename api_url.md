# API Endpoints - url

## POST /1.2/submit/url

To add a new URL to the database for testing.

The additional_data parameter contains an additional set of key-value pairs that the API can store against the URL on behalf of the frontend website, for retrieval later.

TODO: The serialization format of the key-value pairs requires further refinement. Embedding JSON inside x-www-form-urlencoded data looks pretty ugly (although it's still quite straightforward to do for most HTTP clients). Other options are multipart/form-data (trickier) or having the API endpoints accept POSTed json documents as well as the form-urlencoded data (with the appropriate content-type headers). Signing this stuff could also be problematic.


### POST Data
<table>
<tr><th>Field</th> 	<th>Example Payload</th></tr>
<tr><td>email</td> 	<td>bob@example.com</td></tr>
<tr><td>url</td> 	<td>http://test.com</td></tr>
<tr><td>additional_data</td> 	<td>
{submitter_email: "joe@example.com", category: "incorrectly_blocked"}
</td></tr>
<tr><td>signature</td>     	<td>User Private Key

`hex_hmac(sha512, url, $secret)`
</td>
</tr>
</table>

### Response

```json

{

   "success":true,
   "uuid": 123456,
   "queued": true

} 
```

## GET /1.2/status/url

Retrieves the probe results history for a given URL

In case of a URL being refused by the system, the url-status element can have a value of "disallowed-content-length", "disallowed-content-type" or "disallowed-by-robots-txt".
### GET Parameters

<table>
<tr><th>Field</th> 	<th>Value</th></tr>
<tr><td>email</td> 	<td>user account</td></tr>
<tr><td>signature</td> 	<td>User Private Key

`hex_hmac(sha512, url, $secret)`</td></tr>
<tr><td>url</td> 	<td>url to look up</td></tr>
</table>

Returns the latest probe results for a given URL

Response

```json

{

 "success": true,
 "url": "http://example.com",
 "results": [
   {
     "network_name": "T-Mobile",      
     "status": "ok",
     "status_timestamp": "2014-01-01 00:00:00",
     "last_blocked_timestamp": null
   },
   {
     "network_name": "TalkTalk",      
     "status": "blocked",
     "status_timestamp": "2014-01-01 00:00:00",
     "last_blocked_timestamp": "2014-01-01 00:00:00",
     "first_blocked_timestamp": "2013-12-01 00:00:00",
     "category": "violence"
   }
 ], 
 "url-status": "ok",
 "categories": [
   "Business",
   "Education"
 ]

} 
```
