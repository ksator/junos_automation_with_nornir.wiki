You have differents ways to filter the Nornir inventory  

## example 1
  
```
$ python
Python 3.6.8 (default, Oct  9 2019, 14:04:01)
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from nornir import InitNornir
>>> nr = InitNornir(config_file="config.yaml")
```
```
>>> nr.inventory.hosts.keys()
dict_keys(['ubuntu1', 'ubuntu2', 'vMX1', 'vMX2', 'vMX3', 'vMX4', 'vMX5', 'vMX6', 'vMX7'])
>>> 
```
```
>>> nr.filter(name="vMX1").inventory.hosts.keys()
>>> dict_keys(['vMX1'])
```
```
>>> nr.filter(local_asn=102).inventory.hosts.keys()
dict_keys(['vMX2'])
```
```
>>> nr.filter(site="paris").inventory.hosts.keys()
dict_keys(['ubuntu1', 'ubuntu2', 'vMX1', 'vMX2', 'vMX3', 'vMX4', 'vMX5', 'vMX6', 'vMX7'])
>>>
```
```
>>> nr.filter(site="paris", role="spine").inventory.hosts.keys()
dict_keys(['vMX1', 'vMX2', 'vMX3'])
```
```
>>> nr.filter(site="paris").filter(role="leaf").inventory.hosts.keys()
dict_keys(['vMX4', 'vMX5', 'vMX6', 'vMX7'])
>>>
```
```
>>> nr.inventory.children_of_group("spine")
{Host: vMX3, Host: vMX2, Host: vMX1}
>>>
```
```
>>> exit() 
```
## example 2
```
$ python
Python 3.6.8 (default, Oct  9 2019, 14:04:01)
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from nornir import InitNornir
>>> nr = InitNornir(config_file="config.yaml")
>>> from nornir.core.filter import F
>>>
```
```
>>> spines = nr.filter(F(groups__contains="spine"))
>>> spines.inventory.hosts.keys()
dict_keys(['vMX1', 'vMX2', 'vMX3'])
>>>
```
```
>>> Junos_devices = nr.filter(F(platform="junos"))
>>> print(Junos_devices.inventory.hosts.keys())
dict_keys(['vMX1', 'vMX2', 'vMX3', 'vMX4', 'vMX5', 'vMX6', 'vMX7'])
>>>
```
```
>>> Junos_spines = nr.filter(F(platform="junos")&F(groups__contains="spine"))
>>> print(Junos_spines.inventory.hosts.keys())
dict_keys(['vMX1', 'vMX2', 'vMX3'])
>>>
```
```
>>> Junos_non_spines = nr.filter(F(platform="junos") & ~F(groups__contains="spine"))
>>> print(Junos_non_spines.inventory.hosts.keys())
dict_keys(['vMX4', 'vMX5', 'vMX6', 'vMX7'])
>>>
```
```
>>> network_devices = nr.filter(F(groups__contains="leaf")|F(groups__contains="spine"))
>>> print(network_devices.inventory.hosts.keys())
dict_keys(['vMX1', 'vMX2', 'vMX3', 'vMX4', 'vMX5', 'vMX6', 'vMX7'])
>>>
```
```
>>> some_devices = nr.filter(F(name_servers__contains="8.8.8.8"))
>>> print(some_devices.inventory.hosts.keys())
dict_keys(['vMX1', 'vMX2', 'vMX3', 'vMX4', 'vMX5', 'vMX6', 'vMX7'])
>>>
```
```
>>> exit() 
```
