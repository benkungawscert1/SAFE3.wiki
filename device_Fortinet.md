<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">SAFE3 Home</a> | <a href="https://github.com/benkungawscert1/SAFE3/wiki/safe3r2_imageTesting"><img src="http://www.tunerchip.co.uk/return.png" align="top" height="18" width="18">Previous</a>

***
### rawlog 
```
<158>logTime="2018-06-12 09:23:51" devname="T-LT1A110-FG1000C-238" logid="0109044547" type="event" subtype="system" level="information" vd="root" user="Jerry" ui="ssh(10.252.2.154)" action="Edit" cfgtid="2555986" cfgpath="system.admin" cfgobj="473" msg="Edit firewall.policy 473"
```
### _source (parsed)
```
@timestamp:June 12th 2018, 09:49:47.787 @version:1 action:Edit cfgobj:Ted cfgpath:system.admin cfgtid:2555986 devname:T-LT1A110-FG1000C-238 host:172.20.10.4 level:information logTime:2018-06-12 09:49:46 logid:0100044547 msg:Edit system.admin Ted rawlog:<158>logTime="2018-06-12 09:49:46" devname="T-LT1A110-FG1000C-238" logid="0100044547" type="event" subtype="system" level="information" vd="root" user="Emma" ui="https(10.252.3.97)" action="Edit" cfgtid="2555986" cfgpath="system.admin" cfgobj="Ted" msg="Edit system.admin Ted" subtype:system syslog_facility:local3 syslog_facility_code:19 syslog_pri:158 syslog_severity:informational syslog_severity_code:6 tags: type:event ui:https(10.252.3.97) user:Emma vd:root _id:AWPxr02TLXjr_Yb-IxYT _type:event _index:safe3r2-2018.06.12 _score: -
```
### selected (parsed)
```
logTime  	devname 	ui 	user 	msg 
```

### discovery
```
_exists_:devname AND logid:*44547 AND msg: "add system.admin"
_exists_:devname AND logid:*44545 AND msg:*delete*
_exists_:devname AND logid: *44547 AND msg:system.admin
_exists_:devname AND logid :[0104032001 TO 0104032002]
_exists_:devname AND logid :0109044547 AND msg:*policy*
```

