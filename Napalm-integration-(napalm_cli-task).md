you can run commands on remote devices using napalm_cli  

## [collect_cli.py](https://github.com/ksator/junos_automation_with_nornir/blob/master/collect_cli.py)  

This Nornir script uses Napalm to collect show commands on Junos devices

```
$ python ./collect_cli.py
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
