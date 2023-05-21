
# Probe rules configuration

Current version: 0.2.3

Probe rules configuration is shipped as a JSON file from the `config/latest` API endpoint.

## Rules 

```shell
{
  "org-block-rules": "0.2.3",
  "version": "2023051802",
  "rules": [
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
  ],
  "self-test": {
    "must-allow": [
      ...
    ],
    "must-block" : [
      ...
    ]
  }
}
```

Rulesets are identified by ISP name.  Test cases are matched against each of the rules; a match against any of the 
rules records a positive _blocked_ result.

The rule match mechanism is identified by the prefix on the rule: 

## Org-block-rules

Specifies the version of the config rules format

## Version

Datecode for the latest revision.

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

## Self-test

The rules format describes a must-allow and must-block list.  During startup, the probe ensures that all of the URLs 
in the must-allow list are reachable, and all of the URLs in the must-block list must return a _blocked_ result.
