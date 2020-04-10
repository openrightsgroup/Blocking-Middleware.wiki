# API Endpoints - user

## POST /1.2/register/user

Register a new set of API credentials.

### POST payload

<table>
<tr>
<th>Field</th><th>Value</th>
</tr>
<tr>
<td>email</td><td>A contact email address for the account</td>
</tr>
<tr>
<td>password</td><td>A password to use for the account</td>
</tr>
</table> 

The password supplied can be used for account recovery and resetting the
secret key.  

### Response

```json
{

   "status":"pending",
   "success":true,
   "secret":"mlpWUvM5ml9VXgII8T8vnHDIKKDQbUgxgFua"
} 
```

The returned `secret` value should be safely stored client-side, and should
be  used to sign API requests or supplied as an HTTP basic auth password
to authenticate requests.

## GET /1.2/status/user

Check on user registration status

### GET parameters

<table>
<tr>
<th>Field</th><th>Value</th>
</tr>
<tr>
<td>email</td><td>A contact email address for the account</td>
</tr>
<tr>
<td>date</td><td>The current time 

`(YYYY-MM-DD HH24:MI:SS)`</td>
</tr>
<tr>
<td>signature</td><td>User Private Key
   
`hex_hmac(sha512, email + ':' + date, $secret)`
</td>
</tr>
</table> 

### Response

```json
{

   "success":true, 
   "status":"pending|failed|ok"

} 
```

## POST /1.2/verify/email

Send a verification token to the API (received from a user clicking an email link to opt-in to email reports. The API receives the token and activates the corresponding subscription. The same token mechanism can to be used to validate multiple subscription types (URL alert, monthly summary, etc).

### POST data

<table>
<tr><td>Field</td><td>	Example Payload</td></tr>
<tr><td>email</td><td> 	API user's email account (not the end user's)</td></tr> 	
<tr><td>date</td><td> 	Message Timestamp</td></tr>
<tr><td>token</td><td> 	(something hex-ish, probably sha or md5 based)</td></tr>
<tr><td>signature</td><td> 	User Private Key 
`hex_hmac($token + ':' + $date, $secret)`
</td></tr></table>

### Response

```json
{

   "success": true,
   "verified": true

} 
```
