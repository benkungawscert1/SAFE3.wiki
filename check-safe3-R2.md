
``` shell
root@localhost:/eDC/other-script# docker ps
CONTAINER ID        IMAGE                               COMMAND                  CREATED             STATUS              PORTS                                                                                           NAMES
94e3dbb20491        devops.edcove.com/safe3-ui:1.0.3    "/entrypoint.sh su..."   9 hours ago         Up 22 hours         0.0.0.0:10080->8000/t               cp                                                          safe3-ui
9338c384ad39        devops.edcove.com/safe3-elk:1.0.3   "/entrypoint.sh su..."   9 hours ago         Up 4 hours          9200/tcp, 0.0.0.0:930               0->9300/tcp, 0.0.0.0:514->8514/tcp, 0.0.0.0:514->8514/udp   safe3-elk


root@localhost:~# netstat -ntlp | grep LISTEN

tcp        0      0 0.0.0.0:9000            0.0.0.0:*               LISTEN      1026/python
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      826/sshd
tcp6       0      0 :::9300                 :::*                    LISTEN      8630/docker-proxy
tcp6       0      0 :::22                   :::*                    LISTEN      826/sshd
tcp6       0      0 :::10080                :::*                    LISTEN      1140/docker-proxy
tcp6       0      0 :::514                  :::*                    LISTEN      8641/docker-proxy
```
* Validate in ElasticSearch  [ELK: Installing MetricBeat for collecting system and application metrics](https://fabianlee.org/2017/04/16/elk-installing-metricbeat-for-collecting-system-and-application-metrics/)
``` shell
root@localhost:~# curl -u safe3r2:safe3r2pw -XGET 'http://192.168.250.10:9200'
{
  "name" : "a",
  "cluster_name" : "safe3",
  "cluster_uuid" : "wLy7_WCNRmOOEKV-e7UCyQ",
  "version" : {
    "number" : "5.4.1",
    "build_hash" : "2cfe0df",
    "build_date" : "2017-05-29T16:05:51.443Z",
    "build_snapshot" : false,
    "lucene_version" : "6.5.1"
  },
  "tagline" : "You Know, for Search"
}
#asking for a total count
root@localhost:/etc/metricbeat# curl -u safe3r2:safe3r2pw -XGET 'http://192.168.250.10:9200/metricbeat-*/_count'
{"count":70605,"_shards":{"total":10,"successful":10,"failed":0}}

#verify that the ‘metricbeat-YYYY.MM.DD’ index is being populated 
root@localhost:~# curl -u safe3r2:safe3r2pw -XGET 'http://10.16.1.96:514/metricbeat-*/_search?pretty=true&q=*:*&size=2'
{
  "took" : 24,
  "timed_out" : false,
  "_shards" : {
    "total" : 10,
    "successful" : 10,
    "failed" : 0
  },
  "hits" : {
    "total" : 68855,
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "metricbeat-2018.04.11",
        "_type" : "metricsets",
        "_id" : "AWK2_QNl2Ho5YPkD3BKv",
        "_score" : 1.0,
        "_source" : {
          "@timestamp" : "2018-04-11T07:07:49.293Z",
          "beat" : {
            "hostname" : "localhost",
            "name" : "localhost",
            "version" : "5.4.3"
          },
          "metricset" : {
            "module" : "system",
            "name" : "cpu",
            "rtt" : 875
          },
          "system" : {
            "cpu" : {
              "cores" : 1,
              "idle" : {
                "pct" : 0.8196
              },
              "iowait" : {
                "pct" : 0.0105
              },
              "irq" : {
                "pct" : 0.0
              },
              "nice" : {
                "pct" : 0.0
              },
              "softirq" : {
                "pct" : 0.0017
              },
              "steal" : {
                "pct" : 0.0
              },
              "system" : {
                "pct" : 0.0289
              },
              "user" : {
                "pct" : 0.1393
              }
            }
          },
          "type" : "metricsets"
        }
      },
      {
        "_index" : "metricbeat-2018.04.11",
        "_type" : "metricsets",
        "_id" : "AWK2_QNl2Ho5YPkD3BKy",
        "_score" : 1.0,
        "_source" : {
          "@timestamp" : "2018-04-11T07:07:49.326Z",
          "beat" : {
            "hostname" : "localhost",
            "name" : "localhost",
            "version" : "5.4.3"
          },
          "metricset" : {
            "module" : "system",
            "name" : "network",
            "rtt" : 448
          },
          "system" : {
            "network" : {
              "in" : {
                "bytes" : 0,
                "dropped" : 0,
                "errors" : 0,
                "packets" : 0
              },
              "name" : "vetha150cc7",
              "out" : {
                "bytes" : 830,
                "dropped" : 0,
                "errors" : 0,
                "packets" : 11
              }
            }
          },
          "type" : "metricsets"
        }
      }
    ]
  }
}

```