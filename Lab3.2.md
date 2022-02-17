# Lab 3.2: Segmentation

## fw01
To allow wks01 to have outside connectivity, the following commands are needed:
```
configure 
set nat source rule 15 description "NAT FROM LAN TO WAN"
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 172.16.150.0/24
set nat source rule 15 translation address masquerade
commit
save
```

Then, add the corresponsing LAN IPs for dns forwarding:
``
configure
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
commit
save
``

Now, you can ping champlain.edu from wks01

## fw-mgmt

**Configure the network adapters**

Within the virtual hardware settings of the virtual machine, set the network adapters as the following:
1. SEC350-01-LAN-first.last
1. SEC350-01-MGMT-first.last

**Setup the system hostname**

``
configure
set system hostname fw-mgmt-miranda
commit
save
``

**Setup interfaces**

``
configure
delete interfaces ethernet eth0 address dhcp
delete interfaces ethernet eth1 address dhcp
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth1 address 172.16.200.2/28

set interfaces ethernet eth0 description "MIRANDA-LAN"
set interfaces ethernet eth1 description "MIRANDA-MGMT"
``

Then, set the static route

``
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
``

**Set the name server to fw1**

``
set system name-server 172.16.150.2
``

# Moving log01
Right now, log01 is located in the DMZ, but this is not the best place for it. This will be moved to the management network.

**Connect log01 to the mgmt network on vsphere **

this means changing network adapter 1 on vcenter to SEC350-01-MGMT-first.last

**Change the ip of log01**
Use `nmtui` to do this. These were the configurations:
```
addresses 172.16.200.10/28
gateway 172.16.200.2
dns servers 172.16.200.2
```

Now restart the network with `sudo systemctl restart network` and confirm the address change with `ifconfig`

## fw-mgmt NAT and DNS setup
Now log01 has been moved, but it doesn't have any outside connectivity and can't ping any other addresses. To fix this NAT ad DNS are setup on fw-mgmt.

Below are the commands run on fw-mgmt for setting up NAT
```
configure
set nat source rule 10 description "NAT MGMT to LAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.200.0/28
set nat source rule 10 translation address masquerade
commit 
save
show-name-server
```

Below are the commands run on fw-mgmt for setting up DNS
```
configure
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
commit
save
dns-forwarding
```
Now log01 has outside connectivity

## Static route to log01
log01 has outside connectivity, but other machine's such as web01 won't be able to ping it because it is part of the mgmt network but the machines don't know how to get there. So on fw01 another static route was added using the following commands
```
config
set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
fw-static-route
```

This will allow web01 to ping log01 with its new IP

## Logging
With a successful ping, this means logging should be in order. When you log onto wks01 in graylog, the message should show

## mgmt01 setup
* First mgmt01 was connected to the MGMT interface
* A local administrator account was created with lusrmgr.msc
* Then the IP addresses were set
* The hostname was changed
