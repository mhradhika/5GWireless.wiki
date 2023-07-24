# Open5GS/UERANSIM

## Ping test

To test the 5g core network setup, ping google.com using

`ping -I uesimtun0 8.8.8.8`

The terminal screenshot of the successful ping is shown below

![Screenshot from 2023-07-07 11-50-18](https://github.com/mhradhika/5GTrial/assets/112763290/51b77e1c-1598-462d-9b1b-bf17676cc0d5)

## File transfer

Transferred a text file from the UE to an external device.

![file_transfer](https://github.com/mhradhika/5GTrial/assets/107171044/22ff3879-7e06-4c55-85ff-f0f8090e3dd9)

# OpenAirInterface

## Ping test

Check internet connectivity through ue.

`$ docker exec -it rfsim5g-oai-nr-ue /bin/bash`
```
root@c9ae80ea604e:/opt/oai-nr-ue# ping -I oaitun_ue1 -c 10 www.google.com
PING www.google.com (142.250.77.100) from 12.1.1.2 oaitun_ue1: 56(84) bytes of data.
64 bytes from maa05s15-in-f4.1e100.net (142.250.77.100): icmp_seq=1 ttl=56 time=13.9 ms
64 bytes from maa05s15-in-f4.1e100.net (142.250.77.100): icmp_seq=2 ttl=56 time=13.6 ms
64 bytes from maa05s15-in-f4.1e100.net (142.250.77.100): icmp_seq=3 ttl=56 time=13.8 ms
64 bytes from maa05s15-in-f4.1e100.net (142.250.77.100): icmp_seq=4 ttl=56 time=12.7 ms
64 bytes from maa05s15-in-f4.1e100.net (142.250.77.100): icmp_seq=5 ttl=56 time=13.4 ms
64 bytes from maa05s15-in-f4.1e100.net (142.250.77.100): icmp_seq=6 ttl=56 time=12.7 ms
64 bytes from maa05s15-in-f4.1e100.net (142.250.77.100): icmp_seq=7 ttl=56 time=16.1 ms
64 bytes from maa05s15-in-f4.1e100.net (142.250.77.100): icmp_seq=8 ttl=56 time=14.4 ms
64 bytes from maa05s15-in-f4.1e100.net (142.250.77.100): icmp_seq=9 ttl=56 time=15.7 ms
64 bytes from maa05s15-in-f4.1e100.net (142.250.77.100): icmp_seq=10 ttl=56 time=13.6 ms

--- www.google.com ping statistics ---
10 packets transmitted, 10 received, 0% packet loss, time 9014ms
rtt min/avg/max/mdev = 12.692/13.986/16.077/1.062 ms
```
If the above ping test does not work, modify DNS values in the docker-compose file.

Pinging the `ext-dn` from ue

`$ docker exec -it rfsim5g-oai-nr-ue /bin/bash`

```
root@c9ae80ea604e:/opt/oai-nr-ue# ping -I oaitun_ue1 -c 2 192.168.72.135
PING 192.168.72.135 (192.168.72.135) from 12.1.1.3 oaitun_ue1: 56(84) bytes of data.
64 bytes from 192.168.72.135: icmp_seq=1 ttl=63 time=9.82 ms
64 bytes from 192.168.72.135: icmp_seq=2 ttl=63 time=8.13 ms

--- 192.168.72.135 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 8.127/8.973/9.820/0.846 ms
```
