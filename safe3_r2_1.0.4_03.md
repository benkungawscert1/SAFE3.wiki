<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">SAFE3 Home</a> 


``` shell
safe-host@ubuntu:~/log_generator$ python /home/safe-host/log_generator/log_generator.py 10.16.1.122
---------------------------------------------------------------------------
| [T] Tipping Point                  | [W] Windows                        |
| [F] Fortinet                       | [R] Ruckus                         |
| [C] Cisco                          | [X] XEN                            |
| [U] Ubuntu                         | [I] Windows-IIS                    |
| [E] Exchange                       |                                    |
---------------------------------------------------------------------------
```
#### Search Tipping Point 
``` shell
@timestamp:May 7th 2018, 11:17:11.391 @version:1 host:10.16.1.122 parser_status:0 rawlog:<158>CEF:0|TippingPoint|UnityOne|1.0.0.17|12970|12970: DNS: ISC BIND UDP DNS Number of Answers Buffer Overflow Vulnerability|4|app=UDP cnt=1 dst=172.30.149.24 dpt=80 act=Permit cn1=0 cn1Label=VLAN ID cn2=16844796 cn2Label=Taxonomy cn3=0 cn3Label=Packet Trace cs1=eDC-4AA01-CS4948E-101(6A) 
```
#### Search Fortinet
![safe3_r2_1.0.4_01_search_Fortinet.png](https://github.com/benkungawscert1/webhook1/blob/master/safe3_r2_1.0.4_01_search_Fortinet.png)
``` shell
<158>logTime="2018-05-07 13:00:25" devname="T-LT1A110-FG1000C-238" logid="0104032002" type="event" subtype="admin" pri="information" vd="root" user="Cindy" ui="ha_daemon" action="Login" status="failed" reason="authentication_failure" msg="Administrator Cindy loggin failed from ha_daemon because of authentication failure"
```




