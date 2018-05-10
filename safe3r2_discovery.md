<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">SAFE3 Home</a>
## Index
### metricbeat-*
``` shell
_exists_:metricset.name
```


### safe3r2-*
``` shell
rawlog : "safe3r2_eps=yes" AND -rawlog : "eps=0"
-rawlog:"TippingPoint" AND -rawlog:"Microsoft-Windows-Security-Auditing"
rawlog:"TippingPoint=*"
rawlog: "safe3r2_alert"
```

## <img src="https://github.com/benkungawscert1/webhook1/blob/master/elastic_icon.jpg" align="top" height="18" width="18">Reference</a>
 

### [Query String Query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#query-string-syntax)