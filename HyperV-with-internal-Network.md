
### Topology

```
    Internet
     |
+----+-------------------------------------------------------+
| IPv4:10.16.1.112 Ethernet                                  |
| IPv4:192.168.1.1 vEthernet (internal1)                     | 
|    mask:255.255.255.0                                      |
|    gw:192.168.1.254                                        |  
|       	    Host-Plateform                           |
+--------+-----------------------------------------------+---+
         |                                               |
         |                                               | 
   +-----+-------------------------------------+      +--+----------------------------------------+          
   |vEthernet_safe3_r2_1.0.4_05_server1(c1)    |      |safe3_r2_1.0.4_05_server2(c2)              |        
   |IPv4:192.168.1.2                           |      |IPv4:192.168.1.3                           |     
   |           Guest-Plateform                 |      |           Guest-Plateform                 |      
   +-------------------------------------------+      +-------------------------------------------+ 
```


### safe3r2 version
| safe3r2_iso              | Status      |
| ---                      | ---         |
| safe3_r2_1.0.4_05.iso    | OK          |


### safe3r2 cluster setting
#### Master Cluster
```
safe-host@c1:~$ sudo su - safe-menu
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

> c
set host cluster node name (unique): c1
set host ip address: 192.168.1.2
set minmum master node (master_eligible_nodes / 2) + 1: 1
set cluster host ip address(use , split multiple ipaddress): 192.168.1.2
set node master [y/n]: y
set number of shards: 1
set number of replicas: 1
safe3-engine restart
```

#### Slave Cluster
```
safe-host@c2:~$ sudo su - safe-menu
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

> ei

safe-host@c2:~$ sudo su - safe-menu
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

> c
set host cluster node name (unique): c22
set host ip address: 192.168.1.3
set minmum master node (master_eligible_nodes / 2) + 1: 2
set cluster host ip address(use , split multiple ipaddress): 192.168.1.2
set node master [y/n]: y
set number of shards: 1
set number of replicas: 1
safe3-engine restart

```
####  Cluster node check
```
safe-host@c1:~$ curl -XGET 'http://safe3r2:safe3r2pw@192.168.250.10:9200/_cat/nodes?v'
ip          heap.percent ram.percent cpu load_1m load_5m load_15m node.role master name
192.168.1.3            4          97  99    5.17    2.79     1.69 mdi       -      c22
192.168.1.2            6          96  41    1.59    2.35     1.79 mdi       *      c1
```

