
``` shell
root@localhost:~# netstat -ntlp | grep LISTEN

tcp        0      0 0.0.0.0:9000            0.0.0.0:*               LISTEN      1026/python
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      826/sshd
tcp6       0      0 :::9300                 :::*                    LISTEN      8630/docker-proxy
tcp6       0      0 :::22                   :::*                    LISTEN      826/sshd
tcp6       0      0 :::10080                :::*                    LISTEN      1140/docker-proxy
tcp6       0      0 :::514                  :::*                    LISTEN      8641/docker-proxy
```