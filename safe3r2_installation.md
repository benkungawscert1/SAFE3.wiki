<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">SAFE3 Home</a>
### SAF3 R2 disk partition
![https://github.com/benkungawscert1/webhook1/blob/master/safe_r2_diskPartition.png](https://github.com/benkungawscert1/webhook1/blob/master/safe_r2_diskPartition.png)
### Support Installation metheods
#### *  [VirtualBox with Host-Only Network](https://github.com/benkungawscert1/SAFE3/wiki/VirtualBox-with-Host-Only-Network)
#### *  [Hyper-v with Internal Network](https://github.com/benkungawscert1/SAFE3/wiki/HyperV-with-internal-Network)
#### *  AWS
#### *  GCP

### * [Support Storages](https://github.com/benkungawscert1/SAFE3/wiki/safe3r2_suport_storages)
### * Cluster 
``` 
safe-host@ubuntu2:~$ sudo su - safe-menu
---------------------------------------------------------------------------
| Security:                          | Update:                            |
|   [1] change console password      |   [u] update os                    |
| Network:                           | Service:                           |
|   [2] setup your IP Address        |   [e] restart service              |
| Cluster:                           | Firewall                           |
|   [c] setting cluster              |   [f] firewall policy              |
| Tcpdump:                           |                                    |
|   [t] Tcpdump                      |                                    |
---------------------------------------------------------------------------
[x]Exit Shell     [r]Reboot SAFE3.0R2     [s]Shutdown SAFE3.0R2

> c
set host cluster node name (unique): node-m
set host ip address: 10.16.1.122
set minmum master node (master_eligible_nodes / 2) + 1: 1
set cluster host ip address(use , split multiple ipaddress): 10.16.1.122,10.16.1.102
set node master [y/n]: y
set number of shards: 1
set number of replicas: 1
safe3-engine restart

```