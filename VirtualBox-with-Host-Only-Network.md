<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">SAFE3 Home</a> | <a href="https://github.com/benkungawscert1/SAFE3/wiki/safe3r2_installation"><img src="http://www.tunerchip.co.uk/return.png" align="top" height="18" width="18">Previous</a>

***

### [https://192.168.137.2/](https://192.168.137.2/)
### Topology
```
    Internet
     |
+----+-------------------------------------------------------+
| IPv4:10.16.1.50(wireless:edc-wifi)                         |
| IPv4:192.168.137.1(VirtualBox Host-Only Ethernet Adapter)  |
| 		Host-Plateform                               |
+--------+---------------------------------------------------+
         |
         |
   +-----+--------------------------+
   |safe3_r2_1.0.4_05_win7_vm2      |
   |IPv4:192.168.137.2              |
   |           Guest-Plateform      | 
   +--------------------------------+
```
### check local network ip-address

```dos
C:\Users\1008045>ipconfig
無線區域網路介面卡 無線網路連線:

   連線特定 DNS 尾碼 . . . . . . . . : aceredc.com
   連結-本機 IPv6 位址 . . . . . . . : fe80::bd5e:4977:649e:1b41%14
   IPv4 位址 . . . . . . . . . . . . : 10.16.1.50
   子網路遮罩 . . . . . . . . . . . .: 255.255.255.0
   預設閘道 . . . . . . . . . . . . .: 10.16.1.254

乙太網路卡 VirtualBox Host-Only Network:

   連線特定 DNS 尾碼 . . . . . . . . :
   連結-本機 IPv6 位址 . . . . . . . : fe80::9d64:4821:eed6:b740%24
   IPv4 位址 . . . . . . . . . . . . : 192.168.137.1
   子網路遮罩 . . . . . . . . . . . .: 255.255.255.0
   預設閘道 . . . . . . . . . . . . .:
```
### check safe-menu ip-address
```
---------------------------------------------------------------------------
| Security:                          | Update:                            |
|   [1] change console password      |   [u] update os                    |
| Network:                           | Service:                           |
|   [2] setup your IP Address        |   [e] restart service              |
| Cluster:                           | Firewall                           |
|   [c] setting cluster              |   [f] firewall policy              |
| Tcpdump:                           | Hostname:                          |
|   [t] Tcpdump                      |   [h] Hostname change              |
|                                    | Empty index:                       |
|                                    |   [ei] Empty Index                 |
---------------------------------------------------------------------------
[x]Exit Shell     [r]Reboot SAFE3.0R2     [s]Shutdown SAFE3.0R2

> 2
eth0 Network setting is:
        allow-hotplug eth0
        iface eth0 inet static
                address 192.168.137.2
                netmask 255.255.255.0
                gateway 192.168.137.1

```

[https://blogs.oracle.com/scoter/networking-in-virtualbox-v2](https://blogs.oracle.com/scoter/networking-in-virtualbox-v2)