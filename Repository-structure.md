This repo has Nornir content for Junos automation.   

Run these commands to clone this repository: 
```
$ git clone https://github.com/ksator/junos_automation_with_nornir.git
$ cd junos_automation_with_nornir
```

The Nornir configuration file is [config.yaml](https://github.com/ksator/junos_automation_with_nornir/blob/master/config.yaml)  

The Nornir inventory directory is [inventory](https://github.com/ksator/junos_automation_with_nornir/blob/master/inventory).  
It has three files: [hosts](https://github.com/ksator/junos_automation_with_nornir/blob/master/inventory/hosts.yaml), [groups](https://github.com/ksator/junos_automation_with_nornir/blob/master/inventory/groups.yaml), [defaults](https://github.com/ksator/junos_automation_with_nornir/blob/master/inventory/defaults.yaml)   

The template are in the [templates](https://github.com/ksator/junos_automation_with_nornir/blob/master/templates/) directory.  
The template to generate Junos configuration files is [config.j2](https://github.com/ksator/junos_automation_with_nornir/blob/master/templates/junos/config.j2)  

The python scripts using Nornir are *.py files at the root of the repository  

The files [.travis.yml](https://github.com/ksator/junos_automation_with_nornir/blob/master/.travis.yml) and [requirements.txt](https://github.com/ksator/junos_automation_with_nornir/blob/master/requirements.txt) are used by [Travis CI](https://travis-ci.org/ksator/junos_automation_with_nornir)  

