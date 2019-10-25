The Nornir configuration file is [config.yaml](https://github.com/ksator/junos_automation_with_nornir/blob/master/config.yaml)  
  
Let's test it:   
```
$ python
Python 3.6.8 (default, Oct  9 2019, 14:04:01)
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from nornir import InitNornir
>>> nr = InitNornir(config_file="config.yaml")
>>> nr.config.core.num_workers
100
>>> nr.config.inventory.options
{'host_file': 'inventory/hosts.yaml', 'group_file': 'inventory/groups.yaml', 'defaults_file': 'inventory/defaults.yaml'}
>>> exit()
```
