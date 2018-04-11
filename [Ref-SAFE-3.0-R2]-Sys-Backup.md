* Backup :: 
***
`System >> Backup/Restore >> Configuration >> Backup Storage`

| Store Device   | NFS connect              |
| ---            | ---                      |
| NFS            | 10.16.1.101:/mnt/nfsshare|

![https://github.com/benkungawscert1/webhook1/blob/master/safe3r2_backupStorage_nfs.png](https://github.com/benkungawscert1/webhook1/blob/master/safe3r2_backupStorage_nfs.png)

`System >> Backup/Restore >> Backup Policy` 
Click Execute button for testing 

| ---              | Backup System Configuration     | Backup Data                                        |
| ---              | ---                             | ---                                                |
|Action            | Execute                         | Execute                                            |
|Filename could be | safe3_config_20180411141250.des3| safe3_index_20180411152019-s20180410-e20180410.des3|

![https://github.com/benkungawscert1/webhook1/blob/master/safe3r2_backupPolicy_setting.png](https://github.com/benkungawscert1/webhook1/blob/master/safe3r2_backupPolicy_setting.png)

* Task Status :: 
***
`System >> Task Status` 

| Search   |
| ---      |
| NFS      |

![https://github.com/benkungawscert1/webhook1/blob/master/safe3r2_TaskStatus_nfs.png](https://github.com/benkungawscert1/webhook1/blob/master/safe3r2_TaskStatus_nfs.png)
