you can run commands on remote devices using napalm_cli  

## [collect_cli.py](https://github.com/ksator/junos_automation_with_nornir/blob/master/collect_cli.py)  

This Nornir script uses Napalm to collect show commands on Junos devices

```
$ python ./collect_cli.py
```
```
$ tree cli
cli
├── vMX1
│   ├── show bgp summary
│   └── show interfaces terse
├── vMX2
│   ├── show bgp summary
│   └── show interfaces terse
├── vMX3
│   ├── show bgp summary
│   └── show interfaces terse
├── vMX4
│   ├── show bgp summary
│   └── show interfaces terse
├── vMX5
│   ├── show bgp summary
│   └── show interfaces terse
├── vMX6
│   ├── show bgp summary
│   └── show interfaces terse
└── vMX7
    ├── show bgp summary
    └── show interfaces terse

7 directories, 14 files
```
```
$ more cli/vMX1/show\ bgp\ summary

Groups: 1 Peers: 4 Down peers: 0
Table          Tot Paths  Act Paths Suppressed    History Damp State    Pending
inet.0
                      44          8          0          0          0          0
Peer                     AS      InPkt     OutPkt    OutQ   Flaps Last Up/Dwn State|#Active/Received/Accepted/Damped...
192.168.1.1             104       2419       2409       0       2    18:11:25 2/11/11/0            0/0/0/0
192.168.1.3             105       6776       6757       0       0  2d 3:07:25 2/11/11/0            0/0/0/0
192.168.1.5             106       6776       6760       0       0  2d 3:07:22 2/11/11/0            0/0/0/0
192.168.1.7             107       6776       6760       0       0  2d 3:07:19 2/11/11/0            0/0/0/0
```