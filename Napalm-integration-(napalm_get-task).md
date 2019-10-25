## facts

This Nornir script uses Napalm to get facts from spines. It then parses the facts collected and print the os version running on the spines.     

### Get the facts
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
### print the facts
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
### analyse the task result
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
>>> ''
```
### parse the facts   
```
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
```
## [getters.py](https://github.com/ksator/junos_automation_with_nornir/blob/master/getters.py)  

This Nornir script uses Napalm to get facts and interfaces from a network device   
```
$ python ./getters.py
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
             'uptime': 279411,
             'vendor': 'Juniper'},
  'interfaces': { 'cbp0': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': '2C:6B:F5:E9:7D:11',
                            'mtu': 9192,
                            'speed': -1},
                  'demux0': { 'description': '',
                              'is_enabled': True,
                              'is_up': True,
                              'last_flapped': -1.0,
                              'mac_address': 'None',
                              'mtu': 9192,
                              'speed': -1},
                  'dsc': { 'description': '',
                           'is_enabled': True,
                           'is_up': True,
                           'last_flapped': -1.0,
                           'mac_address': 'None',
                           'mtu': 0,
                           'speed': -1},
                  'em1': { 'description': '',
                           'is_enabled': True,
                           'is_up': True,
                           'last_flapped': 279339.0,
                           'mac_address': '00:50:56:A2:66:66',
                           'mtu': 1514,
                           'speed': -1},
                  'em1.0': { 'description': '',
                             'is_enabled': True,
                             'is_up': True,
                             'last_flapped': 279340.0,
                             'mac_address': '00:50:56:A2:66:66',
                             'mtu': 1514,
                             'speed': -1},
                  'esi': { 'description': '',
                           'is_enabled': True,
                           'is_up': True,
                           'last_flapped': -1.0,
                           'mac_address': 'None',
                           'mtu': 0,
                           'speed': -1},
                  'fti0': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1},
                  'fti1': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1},
                  'fti2': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1},
                  'fti3': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1},
                  'fti4': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1},
                  'fti5': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1},
                  'fti6': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1},
                  'fti7': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1},
                  'fxp0': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': 279339.0,
                            'mac_address': '00:50:56:01:01:00',
                            'mtu': 1514,
                            'speed': -1},
                  'fxp0.0': { 'description': '',
                              'is_enabled': True,
                              'is_up': True,
                              'last_flapped': 279340.0,
                              'mac_address': '00:50:56:01:01:00',
                              'mtu': 1514,
                              'speed': -1},
                  'ge-0/0/0': { 'description': 'to leaf vMX4',
                                'is_enabled': True,
                                'is_up': True,
                                'last_flapped': 258096.0,
                                'mac_address': '00:50:56:A2:C2:51',
                                'mtu': 1514,
                                'speed': 1000},
                  'ge-0/0/0.0': { 'description': '',
                                  'is_enabled': True,
                                  'is_up': True,
                                  'last_flapped': 258096.0,
                                  'mac_address': '00:50:56:A2:C2:51',
                                  'mtu': 1514,
                                  'speed': 1000},
                  'ge-0/0/1': { 'description': 'to leaf vMX5',
                                'is_enabled': True,
                                'is_up': True,
                                'last_flapped': 279120.0,
                                'mac_address': '00:50:56:A2:D3:12',
                                'mtu': 1514,
                                'speed': 1000},
                  'ge-0/0/1.0': { 'description': '',
                                  'is_enabled': True,
                                  'is_up': True,
                                  'last_flapped': 279120.0,
                                  'mac_address': '00:50:56:A2:D3:12',
                                  'mtu': 1514,
                                  'speed': 1000},
                  'ge-0/0/2': { 'description': 'to leaf vMX6',
                                'is_enabled': True,
                                'is_up': True,
                                'last_flapped': 279105.0,
                                'mac_address': '00:50:56:A2:9C:12',
                                'mtu': 1514,
                                'speed': 1000},
                  'ge-0/0/2.0': { 'description': '',
                                  'is_enabled': True,
                                  'is_up': True,
                                  'last_flapped': 279106.0,
                                  'mac_address': '00:50:56:A2:9C:12',
                                  'mtu': 1514,
                                  'speed': 1000},
                  'ge-0/0/3': { 'description': 'to leaf vMX7',
                                'is_enabled': True,
                                'is_up': True,
                                'last_flapped': 279096.0,
                                'mac_address': '00:50:56:A2:11:88',
                                'mtu': 1514,
                                'speed': 1000},
                  'ge-0/0/3.0': { 'description': '',
                                  'is_enabled': True,
                                  'is_up': True,
                                  'last_flapped': 279097.0,
                                  'mac_address': '00:50:56:A2:11:88',
                                  'mtu': 1514,
                                  'speed': 1000},
                  'ge-0/0/4': { 'description': '',
                                'is_enabled': True,
                                'is_up': False,
                                'last_flapped': 279284.0,
                                'mac_address': '00:50:56:A2:3F:A2',
                                'mtu': 1514,
                                'speed': 1000},
                  'ge-0/0/5': { 'description': '',
                                'is_enabled': True,
                                'is_up': False,
                                'last_flapped': 279284.0,
                                'mac_address': '00:50:56:A2:07:2A',
                                'mtu': 1514,
                                'speed': 1000},
                  'ge-0/0/6': { 'description': '',
                                'is_enabled': True,
                                'is_up': False,
                                'last_flapped': 279284.0,
                                'mac_address': '00:50:56:A2:C5:06',
                                'mtu': 1514,
                                'speed': 1000},
                  'ge-0/0/7': { 'description': '',
                                'is_enabled': True,
                                'is_up': False,
                                'last_flapped': 279284.0,
                                'mac_address': '00:50:56:A2:BD:E7',
                                'mtu': 1514,
                                'speed': 1000},
                  'gre': { 'description': '',
                           'is_enabled': True,
                           'is_up': True,
                           'last_flapped': -1.0,
                           'mac_address': 'None',
                           'mtu': 0,
                           'speed': -1},
                  'ipip': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1},
                  'irb': { 'description': '',
                           'is_enabled': True,
                           'is_up': True,
                           'last_flapped': -1.0,
                           'mac_address': '2C:6B:F5:E9:84:F0',
                           'mtu': 1514,
                           'speed': -1},
                  'jsrv': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': '00:00:00:00:00:00',
                            'mtu': 1514,
                            'speed': -1},
                  'jsrv.1': { 'description': '',
                              'is_enabled': True,
                              'is_up': True,
                              'last_flapped': -1.0,
                              'mac_address': '00:00:00:00:00:00',
                              'mtu': 1514,
                              'speed': -1},
                  'lc-0/0/0': { 'description': '',
                                'is_enabled': True,
                                'is_up': True,
                                'last_flapped': -1.0,
                                'mac_address': 'None',
                                'mtu': 0,
                                'speed': 800},
                  'lc-0/0/0.32769': { 'description': '',
                                      'is_enabled': True,
                                      'is_up': True,
                                      'last_flapped': -1.0,
                                      'mac_address': 'None',
                                      'mtu': 0,
                                      'speed': 800},
                  'lo0': { 'description': '',
                           'is_enabled': True,
                           'is_up': True,
                           'last_flapped': -1.0,
                           'mac_address': 'None',
                           'mtu': 0,
                           'speed': -1},
                  'lo0.16384': { 'description': '',
                                 'is_enabled': True,
                                 'is_up': True,
                                 'last_flapped': -1.0,
                                 'mac_address': 'None',
                                 'mtu': 0,
                                 'speed': -1},
                  'lo0.16385': { 'description': '',
                                 'is_enabled': True,
                                 'is_up': True,
                                 'last_flapped': -1.0,
                                 'mac_address': 'None',
                                 'mtu': 0,
                                 'speed': -1},
                  'lsi': { 'description': '',
                           'is_enabled': True,
                           'is_up': True,
                           'last_flapped': -1.0,
                           'mac_address': 'None',
                           'mtu': 0,
                           'speed': -1},
                  'mtun': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1},
                  'pfe-0/0/0': { 'description': '',
                                 'is_enabled': True,
                                 'is_up': True,
                                 'last_flapped': -1.0,
                                 'mac_address': 'None',
                                 'mtu': 0,
                                 'speed': 800},
                  'pfe-0/0/0.16383': { 'description': '',
                                       'is_enabled': True,
                                       'is_up': True,
                                       'last_flapped': -1.0,
                                       'mac_address': 'None',
                                       'mtu': 0,
                                       'speed': 800},
                  'pfh-0/0/0': { 'description': '',
                                 'is_enabled': True,
                                 'is_up': True,
                                 'last_flapped': -1.0,
                                 'mac_address': 'None',
                                 'mtu': 0,
                                 'speed': 800},
                  'pfh-0/0/0.16383': { 'description': '',
                                       'is_enabled': True,
                                       'is_up': True,
                                       'last_flapped': -1.0,
                                       'mac_address': 'None',
                                       'mtu': 0,
                                       'speed': 800},
                  'pfh-0/0/0.16384': { 'description': '',
                                       'is_enabled': True,
                                       'is_up': True,
                                       'last_flapped': -1.0,
                                       'mac_address': 'None',
                                       'mtu': 0,
                                       'speed': 800},
                  'pimd': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1},
                  'pime': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1},
                  'pip0': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': '2C:6B:F5:E9:84:B0',
                            'mtu': 9192,
                            'speed': -1},
                  'pp0': { 'description': '',
                           'is_enabled': True,
                           'is_up': True,
                           'last_flapped': -1.0,
                           'mac_address': 'None',
                           'mtu': 1532,
                           'speed': -1},
                  'rbeb': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1},
                  'tap': { 'description': '',
                           'is_enabled': True,
                           'is_up': True,
                           'last_flapped': -1.0,
                           'mac_address': 'None',
                           'mtu': 0,
                           'speed': -1},
                  'vtep': { 'description': '',
                            'is_enabled': True,
                            'is_up': True,
                            'last_flapped': -1.0,
                            'mac_address': 'None',
                            'mtu': 0,
                            'speed': -1}}}
^^^^ END napalm_get ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```


## [validate_os_version.py](https://github.com/ksator/junos_automation_with_nornir/blob/master/validate_os_version.py)

This Nornir script uses Napalm to validate if the os running on the network devices is the expected one.    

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

## [collect_configuration.py](https://github.com/ksator/junos_automation_with_nornir/blob/master/collect_configuration.py)  

This Nornir script uses Napalm to collect on Junos devices the running configuration and the candidate configuration 

```
$ python ./collect_configuration.py
$ tree backup/
backup/
├── vMX1
│   ├── candidate_configuration.txt
│   └── running_configuration.txt
├── vMX2
│   ├── candidate_configuration.txt
│   └── running_configuration.txt
├── vMX3
│   ├── candidate_configuration.txt
│   └── running_configuration.txt
├── vMX4
│   ├── candidate_configuration.txt
│   └── running_configuration.txt
├── vMX5
│   ├── candidate_configuration.txt
│   └── running_configuration.txt
├── vMX6
│   ├── candidate_configuration.txt
│   └── running_configuration.txt
└── vMX7
    ├── candidate_configuration.txt
    └── running_configuration.txt

7 directories, 14 files
```

## [collect_cli.py](https://github.com/ksator/junos_automation_with_nornir/blob/master/collect_cli.py)  

This Nornir script uses Napalm to collect show commands on Junos devices

```
$ python ./collect_cli.py
$ tree cli
cli
├── vMX1
│   ├── show bgp summary
│   └── show interfaces terse
├── vMX2
│   ├── show bgp summary
│   └── show interfaces terse
├── vMX3
│   ├── show bgp summary
│   └── show interfaces terse
├── vMX4
│   ├── show bgp summary
│   └── show interfaces terse
├── vMX5
│   ├── show bgp summary
│   └── show interfaces terse
├── vMX6
│   ├── show bgp summary
│   └── show interfaces terse
└── vMX7
    ├── show bgp summary
    └── show interfaces terse

7 directories, 14 files
```
## [configuration_dry_run.py](https://github.com/ksator/junos_automation_with_nornir/blob/master/configuration_dry_run.py)  

This Nornir script generate a configuration file for a device, and test this configuration file on this device (load in dry_run, so the device configuration is not applied)   

```
$ python ./configuration_dry_run.py
**** Playbook to configure the network *****************************************
configuration*******************************************************************
* vMX1 ** changed : True *******************************************************
vvvv configuration ** changed : False vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv INFO
---- Generate configuration ** changed : False --------------------------------- INFO
interfaces {
    replace:
    ge-0/0/0 {
        description "to leaf vMX4";
        unit 0 {
            family inet {
                address 192.168.1.0/31;
            }
        }
    }
    replace:
    ge-0/0/1 {
        description "to leaf vMX5";
        unit 0 {
            family inet {
                address 192.168.1.2/31;
            }
        }
    }
    replace:
    ge-0/0/2 {
        description "to leaf vMX6";
        unit 0 {
            family inet {
                address 192.168.1.4/31;
            }
        }
    }
    replace:
    ge-0/0/3 {
        description "to leaf vMX7";
        unit 0 {
            family inet {
                address 192.168.1.6/31;
            }
        }
    }
}
protocols {
    replace:
    bgp {
        group underlay {
            import bgp-in;
            export bgp-out;
            type external;
            local-as 101;
            multipath multiple-as;
            neighbor 192.168.1.1 {
                peer-as 104;
            }
            neighbor 192.168.1.3 {
                peer-as 105;
            }
            neighbor 192.168.1.5 {
                peer-as 106;
            }
            neighbor 192.168.1.7 {
                peer-as 107;
            }
        }
    }
}
replace:
policy-options {
    policy-statement bgp-in {
        then accept;
    }
    policy-statement bgp-out {
        then accept;
    }
}
replace:
snmp {
    community public;
}
system {
    services {
        extension-service {
            request-response {
                grpc {
                    clear-text {
                        port 32768;
                    }
                    skip-authentication;
                }
            }
            notification {
                allow-clients {
                address 0.0.0.0/0;
                }
            }
        }
    }
}


---- Loading configuration on the device ** changed : True --------------------- INFO
[edit system services]
+    extension-service {
+        request-response {
+            grpc {
+                clear-text {
+                    port 32768;
+                }
+                skip-authentication;
+            }
+        }
+        notification {
+            allow-clients {
+                address 0.0.0.0/0;
+            }
+        }
+    }
[edit interfaces]
+   ge-0/0/0 {
+       description "to leaf vMX4";
+       unit 0 {
+           family inet {
+               address 192.168.1.0/31;
+           }
+       }
+   }
+   ge-0/0/1 {
+       description "to leaf vMX5";
+       unit 0 {
+           family inet {
+               address 192.168.1.2/31;
+           }
+       }
+   }
+   ge-0/0/2 {
+       description "to leaf vMX6";
+       unit 0 {
+           family inet {
+               address 192.168.1.4/31;
+           }
+       }
+   }
+   ge-0/0/3 {
+       description "to leaf vMX7";
+       unit 0 {
+           family inet {
+               address 192.168.1.6/31;
+           }
+       }
+   }
[edit]
+  snmp {
+      community public;
+  }
+  protocols {
+      bgp {
+          group underlay {
+              type external;
+              import bgp-in;
+              export bgp-out;
+              local-as 101;
+              multipath {
+                  multiple-as;
+              }
+              neighbor 192.168.1.1 {
+                  peer-as 104;
+              }
+              neighbor 192.168.1.3 {
+                  peer-as 105;
+              }
+              neighbor 192.168.1.5 {
+                  peer-as 106;
+              }
+              neighbor 192.168.1.7 {
+                  peer-as 107;
+              }
+          }
+      }
+  }
+  policy-options {
+      policy-statement bgp-in {
+          then accept;
+      }
+      policy-statement bgp-out {
+          then accept;
+      }
+  }
^^^^ END configuration ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```
```
$ ssh 100.123.1.0
Password:
Last login: Fri Oct 25 18:02:19 2019 from 100.123.35.0
--- JUNOS 18.2R1.9 Kernel 64-bit  JNPR-11.0-20180614.6c3f819_buil
jcluser@vMX-addr-0> show configuration protocols bgp

jcluser@vMX-addr-0> show bgp summary
BGP is not running

jcluser@vMX-addr-0> exit
```

## [configure_the_network.py](https://github.com/ksator/junos_automation_with_nornir/blob/master/configure_the_network.py)

```
$ python ./configure_the_network.py
**** Playbook to configure the network *****************************************
configuration*******************************************************************
* vMX1 ** changed : True *******************************************************
vvvv configuration ** changed : False vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv INFO
---- Generate configuration ** changed : False --------------------------------- INFO
interfaces {
    replace:
    ge-0/0/0 {
        description "to leaf vMX4";
        unit 0 {
            family inet {
                address 192.168.1.0/31;
            }
        }
    }
    replace:
    ge-0/0/1 {
        description "to leaf vMX5";
        unit 0 {
            family inet {
                address 192.168.1.2/31;
            }
        }
    }
    replace:
    ge-0/0/2 {
        description "to leaf vMX6";
        unit 0 {
            family inet {
                address 192.168.1.4/31;
            }
        }
    }
    replace:
    ge-0/0/3 {
        description "to leaf vMX7";
        unit 0 {
            family inet {
                address 192.168.1.6/31;
            }
        }
    }
}
protocols {
    replace:
    bgp {
        group underlay {
            import bgp-in;
            export bgp-out;
            type external;
            local-as 101;
            multipath multiple-as;
            neighbor 192.168.1.1 {
                peer-as 104;
            }
            neighbor 192.168.1.3 {
                peer-as 105;
            }
            neighbor 192.168.1.5 {
                peer-as 106;
            }
            neighbor 192.168.1.7 {
                peer-as 107;
            }
        }
    }
}
replace:
policy-options {
    policy-statement bgp-in {
        then accept;
    }
    policy-statement bgp-out {
        then accept;
    }
}
replace:
snmp {
    community public;
}
system {
    services {
        extension-service {
            request-response {
                grpc {
                    clear-text {
                        port 32768;
                    }
                    skip-authentication;
                }
            }
            notification {
                allow-clients {
                address 0.0.0.0/0;
                }
            }
        }
    }
}


---- Loading configuration on the device ** changed : True --------------------- INFO
[edit system services]
+    extension-service {
+        request-response {
+            grpc {
+                clear-text {
+                    port 32768;
+                }
+                skip-authentication;
+            }
+        }
+        notification {
+            allow-clients {
+                address 0.0.0.0/0;
+            }
+        }
+    }
[edit interfaces]
+   ge-0/0/0 {
+       description "to leaf vMX4";
+       unit 0 {
+           family inet {
+               address 192.168.1.0/31;
+           }
+       }
+   }
+   ge-0/0/1 {
+       description "to leaf vMX5";
+       unit 0 {
+           family inet {
+               address 192.168.1.2/31;
+           }
+       }
+   }
+   ge-0/0/2 {
+       description "to leaf vMX6";
+       unit 0 {
+           family inet {
+               address 192.168.1.4/31;
+           }
+       }
+   }
+   ge-0/0/3 {
+       description "to leaf vMX7";
+       unit 0 {
+           family inet {
+               address 192.168.1.6/31;
+           }
+       }
+   }
[edit]
+  snmp {
+      community public;
+  }
+  protocols {
+      bgp {
+          group underlay {
+              type external;
+              import bgp-in;
+              export bgp-out;
+              local-as 101;
+              multipath {
+                  multiple-as;
+              }
+              neighbor 192.168.1.1 {
+                  peer-as 104;
+              }
+              neighbor 192.168.1.3 {
+                  peer-as 105;
+              }
+              neighbor 192.168.1.5 {
+                  peer-as 106;
+              }
+              neighbor 192.168.1.7 {
+                  peer-as 107;
+              }
+          }
+      }
+  }
+  policy-options {
+      policy-statement bgp-in {
+          then accept;
+      }
+      policy-statement bgp-out {
+          then accept;
+      }
+  }
^^^^ END configuration ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
* vMX2 ** changed : False ******************************************************
vvvv configuration ** changed : False vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv INFO
---- Generate configuration ** changed : False --------------------------------- INFO
interfaces {
    replace:
    ge-0/0/0 {
        description "to leaf vMX4";
        unit 0 {
            family inet {
                address 192.168.2.0/31;
            }
        }
    }
    replace:
    ge-0/0/1 {
        description "to leaf vMX5";
        unit 0 {
            family inet {
                address 192.168.2.2/31;
            }
        }
    }
    replace:
    ge-0/0/2 {
        description "to leaf vMX6";
        unit 0 {
            family inet {
                address 192.168.2.4/31;
            }
        }
    }
    replace:
    ge-0/0/3 {
        description "to leaf vMX7";
        unit 0 {
            family inet {
                address 192.168.2.6/31;
            }
        }
    }
}
protocols {
    replace:
    bgp {
        group underlay {
            import bgp-in;
            export bgp-out;
            type external;
            local-as 102;
            multipath multiple-as;
            neighbor 192.168.2.1 {
                peer-as 104;
            }
            neighbor 192.168.2.3 {
                peer-as 105;
            }
            neighbor 192.168.2.5 {
                peer-as 106;
            }
            neighbor 192.168.2.7 {
                peer-as 107;
            }
        }
    }
}
replace:
policy-options {
    policy-statement bgp-in {
        then accept;
    }
    policy-statement bgp-out {
        then accept;
    }
}
replace:
snmp {
    community public;
}
system {
    services {
        extension-service {
            request-response {
                grpc {
                    clear-text {
                        port 32768;
                    }
                    skip-authentication;
                }
            }
            notification {
                allow-clients {
                address 0.0.0.0/0;
                }
            }
        }
    }
}


---- Loading configuration on the device ** changed : False -------------------- INFO
^^^^ END configuration ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
* vMX3 ** changed : False ******************************************************
vvvv configuration ** changed : False vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv INFO
---- Generate configuration ** changed : False --------------------------------- INFO
interfaces {
    replace:
    ge-0/0/0 {
        description "to leaf vMX4";
        unit 0 {
            family inet {
                address 192.168.3.0/31;
            }
        }
    }
    replace:
    ge-0/0/1 {
        description "to leaf vMX5";
        unit 0 {
            family inet {
                address 192.168.3.2/31;
            }
        }
    }
    replace:
    ge-0/0/2 {
        description "to leaf vMX6";
        unit 0 {
            family inet {
                address 192.168.3.4/31;
            }
        }
    }
    replace:
    ge-0/0/3 {
        description "to leaf vMX7";
        unit 0 {
            family inet {
                address 192.168.3.6/31;
            }
        }
    }
}
protocols {
    replace:
    bgp {
        group underlay {
            import bgp-in;
            export bgp-out;
            type external;
            local-as 103;
            multipath multiple-as;
            neighbor 192.168.3.1 {
                peer-as 104;
            }
            neighbor 192.168.3.3 {
                peer-as 105;
            }
            neighbor 192.168.3.5 {
                peer-as 106;
            }
            neighbor 192.168.3.7 {
                peer-as 107;
            }
        }
    }
}
replace:
policy-options {
    policy-statement bgp-in {
        then accept;
    }
    policy-statement bgp-out {
        then accept;
    }
}
replace:
snmp {
    community public;
}
system {
    services {
        extension-service {
            request-response {
                grpc {
                    clear-text {
                        port 32768;
                    }
                    skip-authentication;
                }
            }
            notification {
                allow-clients {
                address 0.0.0.0/0;
                }
            }
        }
    }
}


---- Loading configuration on the device ** changed : False -------------------- INFO
^^^^ END configuration ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
* vMX4 ** changed : False ******************************************************
vvvv configuration ** changed : False vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv INFO
---- Generate configuration ** changed : False --------------------------------- INFO
interfaces {
    replace:
    ge-0/0/0 {
        description "to spine vMX1";
        unit 0 {
            family inet {
                address 192.168.1.1/31;
            }
        }
    }
    replace:
    ge-0/0/1 {
        description "to spine vMX2";
        unit 0 {
            family inet {
                address 192.168.2.1/31;
            }
        }
    }
    replace:
    ge-0/0/2 {
        description "to spine vMX3";
        unit 0 {
            family inet {
                address 192.168.3.1/31;
            }
        }
    }
}
protocols {
    replace:
    bgp {
        group underlay {
            import bgp-in;
            export bgp-out;
            type external;
            local-as 104;
            multipath multiple-as;
            neighbor 192.168.1.0 {
                peer-as 101;
            }
            neighbor 192.168.2.0 {
                peer-as 102;
            }
            neighbor 192.168.3.0 {
                peer-as 103;
            }
        }
    }
}
replace:
policy-options {
    policy-statement bgp-in {
        then accept;
    }
    policy-statement bgp-out {
        then accept;
    }
}
replace:
snmp {
    community public;
}
system {
    services {
        extension-service {
            request-response {
                grpc {
                    clear-text {
                        port 32768;
                    }
                    skip-authentication;
                }
            }
            notification {
                allow-clients {
                address 0.0.0.0/0;
                }
            }
        }
    }
}


---- Loading configuration on the device ** changed : False -------------------- INFO
^^^^ END configuration ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
* vMX5 ** changed : False ******************************************************
vvvv configuration ** changed : False vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv INFO
---- Generate configuration ** changed : False --------------------------------- INFO
interfaces {
    replace:
    ge-0/0/0 {
        description "to spine vMX1";
        unit 0 {
            family inet {
                address 192.168.1.3/31;
            }
        }
    }
    replace:
    ge-0/0/1 {
        description "to spine vMX2";
        unit 0 {
            family inet {
                address 192.168.2.3/31;
            }
        }
    }
    replace:
    ge-0/0/2 {
        description "to spine vMX3";
        unit 0 {
            family inet {
                address 192.168.3.3/31;
            }
        }
    }
}
protocols {
    replace:
    bgp {
        group underlay {
            import bgp-in;
            export bgp-out;
            type external;
            local-as 105;
            multipath multiple-as;
            neighbor 192.168.1.2 {
                peer-as 101;
            }
            neighbor 192.168.2.2 {
                peer-as 102;
            }
            neighbor 192.168.3.2 {
                peer-as 103;
            }
        }
    }
}
replace:
policy-options {
    policy-statement bgp-in {
        then accept;
    }
    policy-statement bgp-out {
        then accept;
    }
}
replace:
snmp {
    community public;
}
system {
    services {
        extension-service {
            request-response {
                grpc {
                    clear-text {
                        port 32768;
                    }
                    skip-authentication;
                }
            }
            notification {
                allow-clients {
                address 0.0.0.0/0;
                }
            }
        }
    }
}


---- Loading configuration on the device ** changed : False -------------------- INFO
^^^^ END configuration ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
* vMX6 ** changed : False ******************************************************
vvvv configuration ** changed : False vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv INFO
---- Generate configuration ** changed : False --------------------------------- INFO
interfaces {
    replace:
    ge-0/0/0 {
        description "to spine vMX1";
        unit 0 {
            family inet {
                address 192.168.1.5/31;
            }
        }
    }
    replace:
    ge-0/0/1 {
        description "to spine vMX2";
        unit 0 {
            family inet {
                address 192.168.2.5/31;
            }
        }
    }
    replace:
    ge-0/0/2 {
        description "to spine vMX3";
        unit 0 {
            family inet {
                address 192.168.3.5/31;
            }
        }
    }
}
protocols {
    replace:
    bgp {
        group underlay {
            import bgp-in;
            export bgp-out;
            type external;
            local-as 106;
            multipath multiple-as;
            neighbor 192.168.1.4 {
                peer-as 101;
            }
            neighbor 192.168.2.4 {
                peer-as 102;
            }
            neighbor 192.168.3.4 {
                peer-as 103;
            }
        }
    }
}
replace:
policy-options {
    policy-statement bgp-in {
        then accept;
    }
    policy-statement bgp-out {
        then accept;
    }
}
replace:
snmp {
    community public;
}
system {
    services {
        extension-service {
            request-response {
                grpc {
                    clear-text {
                        port 32768;
                    }
                    skip-authentication;
                }
            }
            notification {
                allow-clients {
                address 0.0.0.0/0;
                }
            }
        }
    }
}


---- Loading configuration on the device ** changed : False -------------------- INFO
^^^^ END configuration ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
* vMX7 ** changed : False ******************************************************
vvvv configuration ** changed : False vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv INFO
---- Generate configuration ** changed : False --------------------------------- INFO
interfaces {
    replace:
    ge-0/0/0 {
        description "to spine vMX1";
        unit 0 {
            family inet {
                address 192.168.1.7/31;
            }
        }
    }
    replace:
    ge-0/0/1 {
        description "to spine vMX2";
        unit 0 {
            family inet {
                address 192.168.2.7/31;
            }
        }
    }
    replace:
    ge-0/0/2 {
        description "to spine vMX3";
        unit 0 {
            family inet {
                address 192.168.3.7/31;
            }
        }
    }
}
protocols {
    replace:
    bgp {
        group underlay {
            import bgp-in;
            export bgp-out;
            type external;
            local-as 107;
            multipath multiple-as;
            neighbor 192.168.1.6 {
                peer-as 101;
            }
            neighbor 192.168.2.6 {
                peer-as 102;
            }
            neighbor 192.168.3.6 {
                peer-as 103;
            }
        }
    }
}
replace:
policy-options {
    policy-statement bgp-in {
        then accept;
    }
    policy-statement bgp-out {
        then accept;
    }
}
replace:
snmp {
    community public;
}
system {
    services {
        extension-service {
            request-response {
                grpc {
                    clear-text {
                        port 32768;
                    }
                    skip-authentication;
                }
            }
            notification {
                allow-clients {
                address 0.0.0.0/0;
                }
            }
        }
    }
}


---- Loading configuration on the device ** changed : False -------------------- INFO
^^^^ END configuration ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

```
```
$ ssh 100.123.1.0
Password:
Last login: Fri Oct 25 18:47:40 2019 from 100.123.35.0
--- JUNOS 18.2R1.9 Kernel 64-bit  JNPR-11.0-20180614.6c3f819_buil
jcluser@vMX-addr-0> show system commit
0   2019-10-25 18:55:54 UTC by jcluser via netconf
1   2019-10-25 18:48:28 UTC by jcluser via cli

jcluser@vMX-addr-0> show bgp summary
Groups: 1 Peers: 4 Down peers: 0
Table          Tot Paths  Act Paths Suppressed    History Damp State    Pending
inet.0
                      44          8          0          0          0          0
Peer                     AS      InPkt     OutPkt    OutQ   Flaps Last Up/Dwn State|#Active/Received/Accepted/Damped...
192.168.1.1             104         31         32       0       0       12:12 2/11/11/0            0/0/0/0
192.168.1.3             105         35         35       0       0       12:08 2/11/11/0            0/0/0/0
192.168.1.5             106         35         34       0       0       12:04 2/11/11/0            0/0/0/0
192.168.1.7             107         35         34       0       0       12:00 2/11/11/0            0/0/0/0

jcluser@vMX-addr-0> show configuration protocols bgp | compare rollback 1
[edit protocols bgp]
+ group underlay {
+     type external;
+     import bgp-in;
+     export bgp-out;
+     local-as 101;
+     multipath {
+         multiple-as;
+     }
+     neighbor 192.168.1.1 {
+         peer-as 104;
+     }
+     neighbor 192.168.1.3 {
+         peer-as 105;
+     }
+     neighbor 192.168.1.5 {
+         peer-as 106;
+     }
+     neighbor 192.168.1.7 {
+         peer-as 107;
+     }
+ }

jcluser@vMX-addr-0> exit
```  