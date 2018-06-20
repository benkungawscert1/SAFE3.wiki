<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">SAFE3 Home</a> | <a href="https://github.com/benkungawscert1/SAFE3/wiki/safe3r2_installation"><img src="http://www.tunerchip.co.uk/return.png" align="top" height="18" width="18">Previous</a>

***
### Login safe2r2-on-gcp1
```
login as: safe2r2-on-gcp1
Authenticating with public key "safe2r2-on-gcp1"
Welcome to Ubuntu 16.04.4 LTS (GNU/Linux 4.13.0-1015-gcp x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

19 packages can be updated.
1 update is a security update.


*** System restart required ***

The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

safe2r2-on-gcp1@safe2r2-on-gcp1:~$

```

### su to safe-menu
```

safe2r2-on-gcp1@safe2r2-on-gcp1:~$ sudo su - safe-menu
---------------------------------------------------------------------------
| Security:                          | Update:                            |
|   [1] change console password      |   [u] update os                    |
| Network:                           | Service:                           |
|   [2] setup your IP Address        |   [e] restart service              |
| Cluster:                           | Firewall                           |
|   [c] setting cluster              |   [f] firewall policy              |
| Tcpdump:                           | Hostname:                          |
|   [t] Tcpdump                      |   [h] Hostname change              |
| AWS:                               | GCP:                               |
|   [a] AWS Storage Settings         |  [cp] Create New Partition         |
|                                    | GCP:                               |
|                                    |  [mt] Mount GCP new storage        |
---------------------------------------------------------------------------
[x]Exit Shell     [r]Reboot SAFE3.0R2     [s]Shutdown SAFE3.0R2

>


```


[Google Compute Engine ( GCE ) 使用 PuTTY SSH 登入實例](https://www.techcoke.com/2017/01/google-compute-engine-putty-ssh-instances.html)