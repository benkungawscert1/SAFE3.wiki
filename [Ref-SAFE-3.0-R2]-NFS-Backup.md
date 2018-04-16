### My SAFE3 R2 wiki!
***
|<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18"> Generic</a>  | Search&Dashboard |Report&Alert |Conf |System   |
|:---            |:---             |:---      |:---               |:---                 |
|Login<br>  ==Web==<br>  [Web Login](https://github.com/benkungawscert1/SAFE3/wiki/%5BRef-SAFE-3.0-R2%5D-Web-Login) ==Menu==<br>  [Linux Menu](https://github.com/benkungawscert1/SAFE3/wiki/%5BRef.-SAFE3.0-R2%5D-Linux-Menu-login)<br> Installation<br>   ==Partition==<br>[DiskPartition](https://github.com/benkungawscert1/SAFE3/wiki/%5BRef-SAFE-3.0-R2%5D-Partition-settings)| ==Search==<br> [Gen&nbsp;Ruckus](https://github.com/benkungawscert1/SAFE3/wiki/%5BRef.-SAFE3.0-R2%5D-Search-Ruckus)|==Report==<br> [Send&nbsp;a&nbsp;report](https://github.com/benkungawscert1/SAFE3/wiki/%5BRef.-SAFE3.0-R2%5D-Send-Report)<br>  ==Alert==<br> [Send&nbsp;an&nbsp;alert](https://github.com/benkungawscert1/SAFE3/wiki/%5BRef.-SAFE3.0-R2%5D-Send-Alert) |Configuration<br>|System<br>  [License&nbsp;Update](https://github.com/benkungawscert1/SAFE3/wiki/%5BRef-SAFE-3.0-R2%5D-Sys-License)<br> ==System.Env==<br>[Report&nbsp;Logo](https://github.com/benkungawscert1/SAFE3/wiki/%5BRef-SAFE-3.0-R2%5D-Report-Advance)<br> [Mail&nbsp;Setting](https://github.com/benkungawscert1/SAFE3/wiki/%5BRef.-SAFE3.0-R2%5D-Email-Settings)<br>  ==System.Bak==<br> [Backup&nbsp;NFS](https://github.com/benkungawscert1/SAFE3/wiki/%5BRef-SAFE-3.0-R2%5D-NFS-Backup) <br> [Restore&nbsp;NFS](https://github.com/benkungawscert1/SAFE3/wiki/%5BRef-SAFE-3.0-R2%5D-NFS-Restore)| 
### 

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
