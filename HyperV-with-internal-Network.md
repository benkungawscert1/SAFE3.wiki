<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">SAFE3 Home</a> | <a href="https://github.com/benkungawscert1/SAFE3/wiki/safe3r2_installation"><img src="http://www.tunerchip.co.uk/return.png" align="top" height="18" width="18">Previous</a>

***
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
####  Cluster index check
```
safe-host@c1:~$ curl -XGET 'http://safe3r2:safe3r2pw@192.168.250.10:9200/_cat/indices?v'
health status index                 uuid                   pri rep docs.count docs.deleted store.size pri.store.size
green  open   .ui                   h7ZGO0W1TIeD0eu8lovbCg   1   1         59            2      313kb        156.5kb
green  open   metricbeat-2018.05.30 wglu9d0FS_a9NzGbvGXk4g   5   1      59187            0     28.3mb         14.1mb
green  open   safe3r2-2018.04.02    cATr8qnNQGeZ8lgzznDp6A   1   1          4            0     23.7kb         11.8kb
green  open   metricbeat-2018.06.01 JJ7qWJVQRQS20EhDdg15WQ   5   1     106699            0     56.3mb         28.1mb
green  open   metricbeat-2018.06.02 qSkOTujVSJmJoifWErEMwQ   5   1       8150            0      4.3mb          2.1mb
green  open   safe3r2-2018.06.01    K9VdrKCnSKW6x4EpOwgWUQ   1   1      37247            0    136.7mb         68.3mb
green  open   safe3r2-2018.05.29    _y3ruuKATvWd4QN-7xa12g   1   1          1            0     17.3kb          8.6kb
green  open   metricbeat-2018.05.31 xOCRDzRmQdaETbIPj20RCQ   5   1      72000            0     34.4mb         17.2mb

safe-host@c2:~$ curl -XGET 'http://safe3r2:safe3r2pw@192.168.250.10:9200/_cat/indices?v'
health status index                 uuid                   pri rep docs.count docs.deleted store.size pri.store.size
green  open   .ui                   h7ZGO0W1TIeD0eu8lovbCg   1   1         59            2      313kb        156.5kb
green  open   safe3r2-2018.04.02    cATr8qnNQGeZ8lgzznDp6A   1   1          4            0     23.7kb         11.8kb
green  open   metricbeat-2018.05.30 wglu9d0FS_a9NzGbvGXk4g   5   1      59187            0     28.3mb         14.1mb
green  open   metricbeat-2018.06.01 JJ7qWJVQRQS20EhDdg15WQ   5   1     106699            0     56.3mb         28.1mb
green  open   safe3r2-2018.06.01    K9VdrKCnSKW6x4EpOwgWUQ   1   1      37270            0    136.8mb         68.4mb
green  open   metricbeat-2018.06.02 qSkOTujVSJmJoifWErEMwQ   5   1       8200            0      4.4mb          2.2mb
green  open   safe3r2-2018.05.29    _y3ruuKATvWd4QN-7xa12g   1   1          1            0     17.3kb          8.6kb
green  open   metricbeat-2018.05.31 xOCRDzRmQdaETbIPj20RCQ   5   1      72000            0     34.4mb         17.2mb

```

#### check elasticsearch.yml
```
safe-host@c1:/opt/safe3-elk/elasticsearch_config$ cat elasticsearch.yml
cluster.name: safe3
node.name: c1
bootstrap.memory_lock: true
network.host: 127.0.0.1
http.port: 9200
transport.bind_host: 0.0.0.0
transport.publish_host: 192.168.1.2
transport.tcp.port: 9300
node.master: true
node.data: true
path.repo: /opt/safe3_back
discovery.zen.ping.unicast.hosts: [192.168.1.2]
discovery.zen.minimum_master_nodes: 1


safe-host@c2:/opt/safe3-elk/elasticsearch_config$ cat elasticsearch.yml
cluster.name: safe3
node.name: c22
bootstrap.memory_lock: true
network.host: 127.0.0.1
http.port: 9200
transport.bind_host: 0.0.0.0
transport.publish_host: 192.168.1.3
transport.tcp.port: 9300
node.master: true
node.data: true
path.repo: /opt/safe3_back
discovery.zen.ping.unicast.hosts: [192.168.1.2]
discovery.zen.minimum_master_nodes: 2

```