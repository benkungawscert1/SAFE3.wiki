<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">SAFE3 Home</a> | <a href="https://github.com/benkungawscert1/SAFE3/wiki/safe3r2_discovery"><img src="http://www.tunerchip.co.uk/return.png" align="top" height="18" width="18">Previous</a>

***
### rawlog 
```
{
  "query": {
    "match": {
      "rawlog": {
        "query": "<158>Jun 13 11:44:13 TW-SL-210 xapi: [debug|TW-SL-210|10246693 UNIX /var/xapi/xapi|VBD.create R:0a6847b56e36|audit] VBD.create: VM = '1156i52e-eq48-9852-6iop-w4ee8th592vcz (__gui__WEBUSE)';",
        "type": "phrase"
      }
    }
  }
}
```
### _source (parsed)
```
Success: local auth user Austin from HTTP request from Internet with User-Agent: CAARCServe RHA xmlrpc wrapper @timestamp:June 13th 2018, 11:45:30.017 @version:1 action:login_with_password deviceName:10.33.1.11 facility:local5 host:192.168.137.52 logTime:Jun 13 11:45:29 message:from HTTP request from Internet with User-Agent: CAARCServe RHA xmlrpc wrapper objName:session rawlog:<158>Jun 13 11:45:29 local5.debug 10.33.1.11 xapi: [debug|TW-sx-089|769035 INET 0.0.0.0:80|session.login_with_password D:364ed73ed288|xapi] Success: local auth, user Austin from HTTP request from Internet with User-Agent: CAARCServe RHA xmlrpc wrapper sessionId:769035 severity:debug srcProcess:xapi srcProcess2:xapi srcUser:Austin status:Success: syslog_facility:local3 syslog_facility_code:19 syslog_pri:158, 158 syslog_severity:informational syslog_severity_code:6 taskId:D:364ed73ed288 type:syslog _id:AWP3P5ewm_UsixI5LH5L _type:syslog _index:safe3r2-2018.06.13 _score: -
```
### selected (parsed)
```
srcUser 	deviceName 	action 	                logTime  
Emma	        172.30.149.56	login_with_password	Jun 13 11:46:38


hostName 	vmID 	vmUID 	                                action 	        logTime  
TW-SL-210	LOGTEST	sa5f84y-ec27-99fb-bx4e-6g5bbb8ud0eb	VBD.create	Jun 13 11:47:28
```

### discovery (Hypervisor-Xen-Account_login_eDC )
```
_exists_:srcProcess AND _exists_:srcUser AND action:login*
```
### discovery (Hypervisor-Xen-VM_Management_eDC )
```
_exists_:vmUID
```
