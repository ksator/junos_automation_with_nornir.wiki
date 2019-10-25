## Hello world demo  
```
$ python
Python 3.6.8 (default, Oct  9 2019, 14:04:01)
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from nornir import InitNornir
>>> nr = InitNornir(config_file="config.yaml")
>>> 
>>> def get_inventory(task):
...     print(f"{task.host.name} is a {task.host['type']} in the site {task.host['site']}")
...
>>> 
>>> nr.run(task=get_inventory)
ubuntu1 is a server in the site paris
ubuntu2 is a server in the site paris
vMX1 is a network_device in the site paris
vMX2 is a network_device in the site paris
vMX3 is a network_device in the site paris
vMX4 is a network_device in the site paris
vMX5 is a network_device in the site paris
vMX6 is a network_device in the site paris
vMX7 is a network_device in the site paris
AggregatedResult (get_inventory): {'ubuntu1': MultiResult: [Result: "get_inventory"], 'ubuntu2': MultiResult: [Result: "get_inventory"], 'vMX1': MultiResult: [Result: "get_inventory"], 'vMX2': MultiResult: [Result: "get_inventory"], 'vMX3': MultiResult: [Result: "get_inventory"], 'vMX4': MultiResult: [Result: "get_inventory"], 'vMX5': MultiResult: [Result: "get_inventory"], 'vMX6': MultiResult: [Result: "get_inventory"], 'vMX7': MultiResult: [Result: "get_inventory"]}
>>>
>>> exit()
$
```
