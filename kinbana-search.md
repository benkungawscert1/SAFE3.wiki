Ruckus

* See related references
***
* * [https://www.elastic.co/guide/en/elasticsearch/reference/6.2/query-dsl-query-string-query.html#_field_names](https://www.elastic.co/guide/en/elasticsearch/reference/6.2/query-dsl-query-string-query.html#_field_names)
* * [https://enterprise.arcgis.com/en/inspire/latest/inspire-services/using-lucene-search-text-queries.htm](https://enterprise.arcgis.com/en/inspire/latest/inspire-services/using-lucene-search-text-queries.htm)
***

* _field_names:field contains the exact phrase

|Syntax          | field: "text"                    | -field: "text" |
| -------------  | -------------                    | -------------  |
|Description     | field contains the exact phrase  | to exclude different text  |
|Query string      | action: "repeatedly fails authentication when joining"  | -action: "repeatedly fails authentication when joining"  |


* _field_names:field contains text1 or text2 

|Syntax          | field: "text"                    | -field: "text" |
| -------------  | -------------                    | -------------  |
|Description     | with the OR operator             | omit the OR operator  |
|Query string    | action: ("rejoins" OR  "leave")  | action: ("rejoins"   "leave")  |

* Wildcard Regular expression

|Syntax          | field: /.*text/                    | -field: "text" |
| -------------  | -------------                    | -------------  |
|Description     |allow_leading_wildcard             | omit the OR operator  |
|Query string    | APName: /.*135/  | action: ("rejoins"   "leave")  |


* Grouping

|Syntax          | text1 AND text2              | tbd            |
| -------------  | -------------                | -------------  |
|Description     | Grouping                     | tbd            |
|Query string    | "User\[70" AND  disconnects  | tbd            |`

