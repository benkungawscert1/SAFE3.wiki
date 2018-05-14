<a href="https://github.com/benkungawscert1/SAFE3/wiki"><img src="https://github.com/benkungawscert1/webhook1/blob/master/home.png" align="top" height="18" width="18">SAFE3 Home</a> 
### [safe3_r2_1.0.4_03](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03)
***
#### > [Log Generator](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_logGenerator) 
#### > [Home](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_navigation_home)
#### > [Search](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_navigation_search)
##### &nbsp; &nbsp; &nbsp;[ [metricbeat-*](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_kibanaVisualizeMetricbeat) | [safe3r2-*](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_kibanaVisualizeSafe3r2)|[restored-safe3r2-*](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_kibanaVisualizeRestored-safe3r2) ]
#### > [Dashboard>>Visualize](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_navigation_Dashboard_Visualize)
##### &nbsp; &nbsp; &nbsp;[ [Data table](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_kibanaVisualizeMetricbeat-datatable)|[Metrics](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_kibanaVisualizeMetricbeat-metrics)|[Pie](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_kibanaVisualizeMetricbeat-pie) |[Bar](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_kibanaVisualizesafe3r2-bar-nxlog)]
#### > [Alert](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_navigation_Alert)
##### &nbsp; &nbsp; &nbsp;[ [Management](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_navigation_AlertManagement)<img src="https://www.shareicon.net/download/2015/08/04/80048_left.svg" align="top" height="18" width="18"></a>|[Event](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_navigation_AlertEvent) ]
#### > [System>>Task Status](https://github.com/benkungawscert1/SAFE3/wiki/safe3_r2_1.0.4_03_navigation_SystemTaskStatus)


***


### Alert Management Configuration
#### Filter Condition -->search_Windows_EventType_AUDIT_FAILURE
![https://github.com/benkungawscert1/webhook1/blob/master/safe3_r2_1.0.4_01_safe3r2_alertManagement.png](https://github.com/benkungawscert1/webhook1/blob/master/safe3_r2_1.0.4_01_safe3r2_alertManagement.png)
### Save a search form "Search >> Keyword" 
* name --> search_Windows_EventType_AUDIT_FAILURE
* query string --> rawlog:"EventType=AUDIT_FAILURE"

``` shell
<11>May 15 06:30:15 WIN-6O3OGA1LI48 Microsoft-Windows-Security-Auditing[512]: EventTime=2018-05-15 06:30:15 RecordNumber=20095 EventID=4724 Channel=Security Task=13824 Category=User Account Management EventType=AUDIT_FAILURE Severity=ERROR Domain= AccountName= AccountType= UserID= Keywords=-9218868437227405312 SeverityValue=4 ProviderGuid={54849625-5478-4994-A5BA-3E3B0328C30D} Version=0 OpcodeValue=0 Opcode=Info ActivityID= RelatedActivityID= ThreadID=4000 SubjectUserSid=S-1-5-21-51111624-2524394396-1894834015-500 SubjectUserName=Administrator SubjectDomainName=WIN-6O3OGA1LI48 SubjectLogonId=0x2b3747 TargetUserSid= TargetUserName= TargetDomainName=WIN-6O3OGA1LI48 TargetLogonId= LogonType= IpAddress= IpPort= SubStatus= Message=An attempt was made to reset an account's password.    Subject:  ,Security ID:,,S-1-5-21-51111624-2524394396-1894834015-500  ,Account Name:,,Administrator  ,Account Domain:,,WIN-6O3OGA1LI48  ,Logon ID:,,0x2b3747    Target Account:  ,Security ID:,,S-1-5-21-51111624-2524394396-1894834015-1003  ,Account Name:,,  ,Account Domain:,,WIN-6O3OGA1LI48
```
![https://github.com/benkungawscert1/webhook1/blob/master/safe3_r2_1.0.4_03_safe3r2_saveSearch_for_alertManagement.png](https://github.com/benkungawscert1/webhook1/blob/master/safe3_r2_1.0.4_03_safe3r2_saveSearch_for_alertManagement.png)