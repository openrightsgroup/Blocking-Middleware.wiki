
# Probe rules configuration

Current version: 0.2.3

Probe rules configuration is shipped as a JSON file from the `config/latest` API endpoint.

## Rules 

```shell
{
  'rules': [
    {
      "isp": "T-Mobile",
      "match": [
        "re:url:^http://www\\.t-mobile\\.co\\.uk/service/wnw-mig/entry/"     
      ],
      "blocktype": [
        'PARENTAL'
      ],
      "category": "querystring:list"
    }
  ]
}
```

Rulesets are identified by ISP name.  Test cases are matched against each of the rules; a match against any of the 
rules records a positive _blocked_ result.

The rule match mechanism is identified by the prefix on the rule: 

## Match types

`<type>:<field>:<rule>`

`re:` is the regular expression match.  The second field identified the field to match against.

`re:url`: match response URL against regular expression.

`re:body:`: match result body against regular expression.

## Category match (optional)

* `querystring:<field>:<transformation>` \
    Extract a field value from the query string.  Optional transformations are applied to the value for storage.

## Blocktype

Assigns a block type based on the position of the rule in the list.

Available blocktypes:
* PARENTAL
* COPYRIGHT
* SUSPENSION

