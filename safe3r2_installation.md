<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">SAFE3 Home</a>
### SAF3 R2 disk partition
![https://github.com/benkungawscert1/webhook1/blob/master/safe_r2_diskPartition.png](https://github.com/benkungawscert1/webhook1/blob/master/safe_r2_diskPartition.png)

### SAFE3 BACKUP/Restore
#### NFS
| Store Device   | NFS connect              |
| ---            | ---                      |
| NFS            | 10.16.1.101:/mnt/nfsshare|
#### CIFS
| Host           | Path             |Account     | Password|
| ---            | ---              |---         | ---     |
| 10.16.1.100    | /bckp_storage      |samba_user1 | samba_user1|
#### Reference 
* For CIFS [samba-set-up-cifs-server-on-centos-7](https://codingbee.net/tutorials/rhce/samba-set-up-cifs-server-on-centos-7)
#### FTP
| Host           | Path             |Account     | Password|
| ---            | ---              |---         | ---     |
| ftp.drivehq.com    | /wwwhome      |safeftp01| safeftp01|


