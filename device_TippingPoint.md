<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">SAFE3 Home</a> | <a href="https://github.com/benkungawscert1/SAFE3/wiki/safe3r2_discovery"><img src="http://www.tunerchip.co.uk/return.png" align="top" height="18" width="18">Previous</a>

***
### rawlog 
```
{
  "query": {
    "match": {
      "rawlog": {
        "query": "<158>CEF:0|TippingPoint|UnityOne|1.0.0.17|12970|12970: DNS: ISC BIND UDP DNS Number of Answers Buffer Overflow Vulnerability|4|app=UDP cnt=16 dst=10.34.2.155 dpt=13203 act=Permit cn1=0 cn1Label=VLAN ID cn2=16844796 cn2Label=Taxonomy cn3=0 cn3Label=Packet Trace cs1=eDC-4AA01-CS4948E-101(6A) cs1Label=Profile Name cs2=4eda211a-c6cd-468a-af28-3ad068f82ddf cs2Label=Policy UUID cs3=00000001-0001-0001-0001-000000012970 cs3Label=Signature UUID cs4=6A 6B cs4Label=ZoneNames cs5=sms-server cs5Label=SMS Name dvchost=TP1400N cs6=  cs6Label=Filter Message Parms src=10.33.1.11 spt=53 externalId=18068678 rt=1496907446069 cat=Vulnerabilities proto=UDP deviceInboundInterface=11 c6a2= c6a2Label=Source IPv6 c6a3= c6a3Label=Destination IPv6 request= requestMethod= dhost= sourceTranslatedAddress=10.34.8.158 c6a1= c6a1Label=Client IPv6 suser= sntdom= duser= dntdom=",
        "type": "phrase"
      }
    }
  }
}
```
### _source (parsed)
```
@timestamp:June 12th 2018, 11:06:28.511 @version:1 act:Permit app:HTTP c6a1Label:Client IPv6 c6a2Label:Source IPv6 c6a3Label:Destination IPv6 cat:Security Policy cn1:0 cn1Label:VLAN ID cn2:83823613 cn2Label:Taxonomy cn3:0 cn3Label:Packet Trace cnt:2 cs1:eDC-4AA01-CS4948E-101(6A) cs1Label:Profile Name cs2:bb8e6eb5-ebc4-4442-86c6-8bdf7532ec68 cs2Label:Policy UUID cs3:00000001-0001-0001-0001-000000011652 cs3Label:Signature UUID cs4:6B 6A cs4Label:ZoneNames cs5:sms-server cs5Label:SMS Name cs6Label:Filter Message Parms deviceInboundInterface:11 deviceReceiptTime:June 8th 2017, 15:36:03.058 device_product:UnityOne device_vendor:TippingPoint device_version:1.0.0.17 dhost:172.30.149.24 dpt:80 dst:10.252.4.51 dvchost:TP1400N externalId:18068657 host:172.20.10.4 name:11652: HTTP: Server 404 Error parser_status:0 proto:HTTP rawlog:<158>CEF:0|TippingPoint|UnityOne|1.0.0.17|11652|11652: HTTP: Server 404 Error|1|app=HTTP cnt=2 dst=10.252.4.51 dpt=80 act=Permit cn1=0 cn1Label=VLAN ID cn2=83823613 cn2Label=Taxonomy cn3=0 cn3Label=Packet Trace cs1=eDC-4AA01-CS4948E-101(6A) cs1Label=Profile Name cs2=bb8e6eb5-ebc4-4442-86c6-8bdf7532ec68 cs2Label=Policy UUID cs3=00000001-0001-0001-0001-000000011652 cs3Label=Signature UUID cs4=6B 6A cs4Label=ZoneNames cs5=sms-server cs5Label=SMS Name dvchost=TP1400N cs6= cs6Label=Filter Message Parms src=172.30.149.56 spt=5796 externalId=18068657 rt=1496907363058 cat=Security Policy proto=HTTP deviceInboundInterface=11 c6a2= c6a2Label=Source IPv6 c6a3= c6a3Label=Destination IPv6 request=/script/loadbar.js requestMethod=GET dhost=172.30.149.24 sourceTranslatedAddress=172.30.149.56 c6a1= c6a1Label=Client IPv6 suser= sntdom= duser= dntdom= request:/script/loadbar.js requestMethod:GET rt:1496907363058 severity:1 signature_id:11652 sourceTranslatedAddress:172.30.149.56 spt:5796 src:172.30.149.56 syslog_facility:local3 syslog_facility_code:19 syslog_pri:158 syslog_severity:informational syslog_severity_code:6 tags: type:syslog version:0 _id:AWPx9YEnLXjr_Yb-Iy2I _type:syslog _index:safe3r2-2018.06.12 _score: -
```
###  selected (parsed) -IPS-Tipping_point-Invasion_Prevention_Mechanism_eDC
```
src  	        spt  	dst  	        dpt  	name  	                        cnt  	deviceReceiptTime 
72.30.149.24	52986	10.33.1.11	80	11652: HTTP: Server 404 Error	1	June 8th 2017, 15:37:24.019
```
###  selected (parsed) -cn*
```
cn1  	cn1Label  	cn2  	        cs2Label  	cn3  	cn3Label  

0	VLAN ID	        83823361	Policy UUID     0	Packet Trace
```
###  selected (parsed) -cs1
```
cs1  	                        cs1Label  
eDC-4AA01-CS4948E-101(6A)	Profile Name
```
###  selected (parsed) -cs2
```
cs2  	                                cs2Label  
4eda211a-c6cd-468a-af28-3ad068f82ddf	Policy UUID
```
###  selected (parsed) -cs3
```
cn3  	cs3Label  

0	Signature UUID
```

###  selected (parsed) -cs4~cs6
```
cs4  	cs4Label  	cs5  	        cs5Label  	cs6Label  
6A 6B	ZoneNames	sms-server	SMS Name	Filter Message Parms
```

###  selected (parsed) -c6a*
```
c6a1Label  	c6a3Label  	        c6a2Label  
Client IPv6	Destination IPv6	Source IPv6
### discovery
```

```
device_vendor:TippingPoint
```
