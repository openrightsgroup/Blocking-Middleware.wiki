# API endpoints - probe

## POST /1.2/prepare/probe

For preparing to register a probe

Generates a new probeHMAC value, stores it in the DB and returns it to the user, only if they are active (e.g. status not pending, banned etc)

### POST Data
<table>
<tr><th>Field</th><th>Example Payload</th></tr>
<tr><td>email</td>      	<td>bob@example.com</td></tr>
<tr><td>date</td> 	<td>YYYY-MM-DD HH:mm:ss</td></tr>
<tr><td>signature</td>     	<td>User Private Key
`hex_hmac(sha512, email + ':' + date, $secret)`</td></tr>
</table>

### Response

```json

{

   "success":true,
   "probe_hmac":"abc1234"

}
```

## POST /1.2/register/probe

For registering a probe. The probe UUID is constructed via the follow pseudo code.

```
$probeSeed = $macAddress; //Or Android ID or something else unique

//probeHMAC is acquired from the /prepare/probe endpoint

$UUID = md5($probeSeed . "-" . $probeHMAC)
```

### POST Data

<table>
<tr><th>Field</th> 	<th>Example Payload</th></tr>
<tr><td>email</td>      	<td>bob@example.com</td></tr>
<tr><td>probe_seed</td>     	<td>e456ddb7ea1f4b7b66d0a06b44e5c850</td></tr>
<tr><td>probe_uuid</td>     	<td>30a5307cba6a493b2f6bf9d1d8b4ebd1</td></tr>
<tr><td>signature</td>     	<td>User Private Key

`hex_hmac(sha512, probeuuid, $secret)`</td.
</tr>
<tr><td>probe_type</td> 	<td>raspi / android / atlas / web</td></tr>
<tr><td>country_code</td> 	<td>ISO 3166-1-alpha-2 location of the probe</td></tr>
</table>

### Response

```json

{

   "success":true,
   "secret":"fcAhIPCtu02f4SHUrM5LZjEiLurZiDixPTOx"

} 
```

## GET /1.2/status/ip/{ip}

Returns ISP details for a given IP address.

If the {ip} argument is omitted, information is returned for the request's originating IP

### GET parameters

<table>
<tr><th>Field</th> 	<th>Example Payload</th></tr>
<tr><td>probe_uuid</td>      	<td>30a5307cba6a493b2f6bf9d1d8b4ebd1</td></tr>
<tr><td>date</td> 	<td>YYYY-MM-DD HH:mm:ss</td></tr>
<tr><td>signature</td>     	<td>Probe Private Key

`hex_hmac(sha512, date, $secret)`
</td>
</tr>
</table>

### Response

```json

{

   "success":true, 
   "ip":"1.2.3.4",
   "isp": "ABC Internet Ltd"

} 
```

## GET 1.2/config/{version}

To get the latest (or a specific) version of the ORG probe config


### GET Data

<table>
<tr><th>Field</th> 	<th>Example Payload</th></tr>
<tr><td>version</td> 	<td>"latest" or [version number]</td></tr>
<tr><td>Format</td> 	<td>"json" or "xml"</td></tr>
</table>


### Response

Config file, in json or XML format

See: [Censorship Monitoring Project API Block Rules Format](api_rules.md)