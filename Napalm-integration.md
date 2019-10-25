## Get facts, print the output, and parse the output  

### Get facts
```
$ python
Python 3.6.8 (default, Oct  9 2019, 14:04:01)
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from nornir import InitNornir
>>> from nornir.plugins.functions.text import print_result
>>> from nornir.plugins.tasks import networking
>>>
>>> nr = InitNornir(config_file="config.yaml")
>>> nr.inventory.hosts.keys()
dict_keys(['ubuntu1', 'ubuntu2', 'vMX1', 'vMX2', 'vMX3', 'vMX4', 'vMX5', 'vMX6', 'vMX7'])
>>>
>>> paris_spines = nr.filter(site="paris", role="spine")
>>> paris_spines.inventory.hosts.keys()
dict_keys(['vMX1', 'vMX2', 'vMX3'])
>>>
>>> result = paris_spines.run(task=networking.napalm_get, getters=["facts"])
```
### print the output
```
>>> print_result(result)
napalm_get**********************************************************************
* vMX1 ** changed : False ******************************************************
vvvv napalm_get ** changed : False vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv INFO
{ 'facts': { 'fqdn': 'vMX-addr-0',
             'hostname': 'vMX-addr-0',
             'interface_list': [ 'ge-0/0/0',
                                 'lc-0/0/0',
                                 'pfe-0/0/0',
                                 'pfh-0/0/0',
                                 'ge-0/0/1',
                                 'ge-0/0/2',
                                 'ge-0/0/3',
                                 'ge-0/0/4',
                                 'ge-0/0/5',
                                 'ge-0/0/6',
                                 'ge-0/0/7',
                                 'cbp0',
                                 'demux0',
                                 'dsc',
                                 'em1',
                                 'esi',
                                 'fti0',
                                 'fti1',
                                 'fti2',
                                 'fti3',
                                 'fti4',
                                 'fti5',
                                 'fti6',
                                 'fti7',
                                 'fxp0',
                                 'gre',
                                 'ipip',
                                 'irb',
                                 'jsrv',
                                 'lo0',
                                 'lsi',
                                 'mtun',
                                 'pimd',
                                 'pime',
                                 'pip0',
                                 'pp0',
                                 'rbeb',
                                 'tap',
                                 'vtep'],
             'model': 'VMX',
             'os_version': '18.2R1.9',
             'serial_number': 'VM5DAED141F9',
             'uptime': 273273,
             'vendor': 'Juniper'}}
^^^^ END napalm_get ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
* vMX2 ** changed : False ******************************************************
vvvv napalm_get ** changed : False vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv INFO
{ 'facts': { 'fqdn': 'vMX-addr-1',
             'hostname': 'vMX-addr-1',
             'interface_list': [ 'ge-0/0/0',
                                 'lc-0/0/0',
                                 'pfe-0/0/0',
                                 'pfh-0/0/0',
                                 'ge-0/0/1',
                                 'ge-0/0/2',
                                 'ge-0/0/3',
                                 'ge-0/0/4',
                                 'ge-0/0/5',
                                 'ge-0/0/6',
                                 'ge-0/0/7',
                                 'cbp0',
                                 'demux0',
                                 'dsc',
                                 'em1',
                                 'esi',
                                 'fti0',
                                 'fti1',
                                 'fti2',
                                 'fti3',
                                 'fti4',
                                 'fti5',
                                 'fti6',
                                 'fti7',
                                 'fxp0',
                                 'gre',
                                 'ipip',
                                 'irb',
                                 'jsrv',
                                 'lo0',
                                 'lsi',
                                 'mtun',
                                 'pimd',
                                 'pime',
                                 'pip0',
                                 'pp0',
                                 'rbeb',
                                 'tap',
                                 'vtep'],
             'model': 'VMX',
             'os_version': '18.2R1.9',
             'serial_number': 'VM5DAED10D1F',
             'uptime': 273323,
             'vendor': 'Juniper'}}
^^^^ END napalm_get ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
* vMX3 ** changed : False ******************************************************
vvvv napalm_get ** changed : False vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv INFO
{ 'facts': { 'fqdn': 'vMX-addr-2',
             'hostname': 'vMX-addr-2',
             'interface_list': [ 'ge-0/0/0',
                                 'lc-0/0/0',
                                 'pfe-0/0/0',
                                 'pfh-0/0/0',
                                 'ge-0/0/1',
                                 'ge-0/0/2',
                                 'ge-0/0/3',
                                 'ge-0/0/4',
                                 'ge-0/0/5',
                                 'ge-0/0/6',
                                 'ge-0/0/7',
                                 'cbp0',
                                 'demux0',
                                 'dsc',
                                 'em1',
                                 'esi',
                                 'fti0',
                                 'fti1',
                                 'fti2',
                                 'fti3',
                                 'fti4',
                                 'fti5',
                                 'fti6',
                                 'fti7',
                                 'fxp0',
                                 'gre',
                                 'ipip',
                                 'irb',
                                 'jsrv',
                                 'lo0',
                                 'lsi',
                                 'mtun',
                                 'pimd',
                                 'pime',
                                 'pip0',
                                 'pp0',
                                 'rbeb',
                                 'tap',
                                 'vtep'],
             'model': 'VMX',
             'os_version': '18.2R1.9',
             'serial_number': 'VM5DAED145EC',
             'uptime': 273270,
             'vendor': 'Juniper'}}
^^^^ END napalm_get ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
>>>
>>>
```
### parse the output  
```
>>>
>>> result.keys()
dict_keys(['vMX1', 'vMX2', 'vMX3'])
>>> result['vMX1']
MultiResult: [Result: "napalm_get"]
>>> result['vMX1'][0]
Result: "napalm_get"
>>> result['vMX1'][0].changed
False
>>> result['vMX1'][0].failed
False
>>> result['vMX1'][0].diff
''
>>> result['vMX1'][0].result.keys()
dict_keys(['facts'])
>>> result['vMX1'][0].result
{'facts': {'vendor': 'Juniper', 'model': 'VMX', 'serial_number': 'VM5DAED141F9', 'os_version': '18.2R1.9', 'hostname': 'vMX-addr-0', 'fqdn': 'vMX-addr-0', 'uptime': 273273, 'interface_list': ['ge-0/0/0', 'lc-0/0/0', 'pfe-0/0/0', 'pfh-0/0/0', 'ge-0/0/1', 'ge-0/0/2', 'ge-0/0/3', 'ge-0/0/4', 'ge-0/0/5', 'ge-0/0/6', 'ge-0/0/7', 'cbp0', 'demux0', 'dsc', 'em1', 'esi', 'fti0', 'fti1', 'fti2', 'fti3', 'fti4', 'fti5', 'fti6', 'fti7', 'fxp0', 'gre', 'ipip', 'irb', 'jsrv', 'lo0', 'lsi', 'mtun', 'pimd', 'pime', 'pip0', 'pp0', 'rbeb', 'tap', 'vtep']}}
>>> result['vMX1'][0].result["facts"]["os_version"]
'18.2R1.9'
>>>
>>> for item in result.keys():
...   print (result[item][0].result["facts"]["os_version"])
...
18.2R1.9
18.2R1.9
18.2R1.9
>>>
>>> for item in paris_spines.inventory.hosts.keys():
...   print (result[item][0].result["facts"]["os_version"])
...
18.2R1.9
18.2R1.9
18.2R1.9
>>>
>>> exit() 
$

```
## [validate_os_version.py](https://github.com/ksator/junos_automation_with_nornir/blob/master/validate_os_version.py)

```
$ python ./validate_os_version.py
********device vMX1 ********
expected version is 18.2R1.9
actual version is 18.2R1.9
the expected version is equal to the actual version
********device vMX2 ********
expected version is 18.2R1.9
actual version is 18.2R1.9
the expected version is equal to the actual version
********device vMX3 ********
expected version is 18.2R1.9
actual version is 18.2R1.9
the expected version is equal to the actual version
********device vMX4 ********
expected version is 18.2R1.9
actual version is 18.2R1.9
the expected version is equal to the actual version
********device vMX5 ********
expected version is 18.2R1.9
actual version is 18.2R1.9
the expected version is equal to the actual version
********device vMX6 ********
expected version is 18.2R1.9
actual version is 18.2R1.9
the expected version is equal to the actual version
********device vMX7 ********
expected version is 18.2R1.9
actual version is 18.2R1.9
the expected version is equal to the actual version
```