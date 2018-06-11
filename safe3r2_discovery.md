<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">SAFE3 Home</a>
## Index
### metricbeat-*
``` shell
_exists_:metricset.name
_exists_:system.cpu.user.pct
```


### safe3r2-*
``` shell
rawlog : "safe3r2_eps=yes" AND -rawlog : "eps=0"
rawlog : "safe3r2_eps=yes" AND -rawlog : "eps=0"
rawlog: "safe3r2_alert"
<40> safe3r2:time=2018/05/09 15:30:14,msg=SAFE3.0R2-redis service is not running,level=error,safe3r2_alert=yes

-rawlog:"TippingPoint" AND -rawlog:"Microsoft-Windows-Security-Auditing"
rawlog:"TippingPoint=*"
-rawlog: "TippingPoint"
rawlog:eps_safe3
```
### safe3r2-* TippingPoint
``` shell 
device_vendor:TippingPoint
```



## <img src="https://github.com/benkungawscert1/webhook1/blob/master/elastic_icon.jpg" align="top" height="18" width="18">Reference</a>
 

### [Query String Query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#query-string-syntax)