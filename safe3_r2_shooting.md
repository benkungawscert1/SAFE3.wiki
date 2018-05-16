<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">SAFE3 Home</a>

### [issue] restore from other index 
![https://github.com/benkungawscert1/webhook1/blob/master/safe3_r2_1.0.4_03_issue0515003_kibana_status_page_breakdown.png](https://github.com/benkungawscert1/webhook1/blob/master/safe3_r2_1.0.4_03_issue0515003_kibana_status_page_breakdown.png)

``` shooting command
safe-host@ubuntu2:~$ curl safe3r2:safe3r2pw@192.168.250.10:9200/_cat/indices
 close metricbeat-2018.05.16 fJVyNeMtSKioUNlRDFzv0g
 close safe3r2-2018.05.09    G6dsTUz3Styaxzan-rf_YA
 close metricbeat-2018.05.09 JxePrma6QISWlt7HzzlRbQ
 close .ui                   h7ZGO0W1TIeD0eu8lovbCg
 close safe3r2-2018.05.16    h09GfDVFSLiy0RhGeGiglw
 close safe3r2-2018.04.02    cATr8qnNQGeZ8lgzznDp6A



curl -XPOST safe3r2:safe3r2pw@192.168.250.10:9200/safe3r2-2018.05.15/_open
curl -XPOST safe3r2:safe3r2pw@192.168.250.10:9200/.ui/_open
https://elasticsearch.cn/question/2158


$ curl safe3r2:safe3r2pw@192.168.250.10:9200/_cat/indices
yellow open safe3r2-2018.05.09          G6dsTUz3Styaxzan-rf_YA 1 1    1 0   8.8kb   8.8kb
yellow open .ui                         h7ZGO0W1TIeD0eu8lovbCg 1 1   71 4 284.9kb 284.9kb
yellow open restored-safe3r2-2018.05.14 oCd31JFmTHyksulA7ZgewA 1 1 3494 0  14.5mb  14.5mb
yellow open safe3r2-2018.04.02          cATr8qnNQGeZ8lgzznDp6A 1 1    4 0  11.8kb  11.8kb
yellow open metricbeat-2018.05.09       JxePrma6QISWlt7HzzlRbQ 5 1 1023 0 502.4kb 502.4kb
yellow open metricbeat-2018.05.15       fKSG3nE6Qqm9Nyl0F1Xg6g 5 1 2565 0   1.7mb   1.7mb
yellow open restored-safe3r2-2018.05.13 hitSm5PYQtCcbp9Ocf0JBQ 1 1 3388 0  14.1mb  14.1mb
yellow open safe3r2-2018.05.15          x7NEVVySSsKIBnMQV2xwJg 1 1  127 0 736.5kb 736.5kb
```