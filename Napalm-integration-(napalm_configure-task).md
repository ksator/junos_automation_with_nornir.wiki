Loads configuration into a network devices using napalm_configure  

## [configuration_dry_run.py](https://github.com/ksator/junos_automation_with_nornir/blob/master/configuration_dry_run.py)  

This Nornir script generates a configuration file for a device, and tests this configuration file against this device (it loads the file in dry_run, so the device configuration is not applied)   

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

This Nornir script generates a configuration file for each devices, and loads the configuration file on the devices.    
In the below output: 
- the device vMX1 was not already configured with its desired configuration before I ran this script. So the script changed its configuration.    
- the devices vMX2 to vMX6 were already configured with their desired configuration before I ran this script. So the script did not change their configuration  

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