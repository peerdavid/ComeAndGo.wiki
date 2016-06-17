# HowTo install from dockerhub

```Bash
docker run -i -t -p 9000:9000 comeandgo/comeandgo:1.0
```

# HowTo access Come & Go inside the container
First of all get the ip address of your container (172.17.0.1 in this example)
```Bash
david@david-ubuntu:~$ ifconfig
docker0   Link encap:Ethernet  HWaddr 02:42:ce:6a:db:e1  
          inet addr:172.17.0.1  Bcast:0.0.0.0  Mask:255.255.0.0
          inet6 addr: fe80::42:ceff:fe6a:dbe1/64 Scope:Link
          UP BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:9 errors:0 dropped:0 overruns:0 frame:0
          TX packets:27 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:612 (612.0 B)  TX bytes:3426 (3.4 KB)
```

Now enter http://172.17.0.1:9000 in your browser and Come & Go should be visible 