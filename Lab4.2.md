# Lab 4.2 Network Firewalls 1
In this lab we are going to shut down and then manage traffic between the LAN, DMZ,WAN and MGMT Networks.  The initial configuration of fw01 will be illustrated in detail, but you will need to use that information to configure fw-mgmt.

**Prerequisites**
Make sure you can do the following before progressing in the lab (this step is extremely important for the success of your lab).
* rw01 can ping web01, rw01 can browse to web01
* web01 can ping wks01 (you will likely need to create a windows firewall rule to allow in ICMP)
* web01 can ping log01
* log01 can ping wks01 and web01

## Updating Vyos
Both of the vyos machines are running firmware that has issues, so both were updated with the following commands
```
system add image https://s3.amazonaws.com/s3-us.vyos.io/rolling/current/vyos-1.4-rolling-202202030910-amd64.iso
reboot
```

## Creating firewall zones
On fw01:
```
set zone-policy WAN interface eth0
set zone-policy DMZ interface eth1
set zone-policy LAN interface eth2
```

On fw-mgmt:
```
set zone-policy zone LAN interface eth0
set zone-policy zone MGMT interface eth1
```

## WAN and DMZ
Observe and repeat the following commands.  In the illustration below, we have created firewalls for WAN to DMZ and DMZ to WAN, we are going to lock them down with a default drop directive, and we will log violations of the firewall rules.  We have also assigned firewalls to the respective direction of communication between zones.

```
set firewall name WAN-to-DMZ default-action drop
set firewall name WAN-to-DMZ enable-default-log
set firewall name DMZ-to-WAN default-action drop
set firewall name DMZ-to-WAN enable-default-log
```

**Zone policy**

```
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
commit
save
```

*A curl on rw01 to web01 should fail at this point*

**Monitor your logs on your vyos machines with the following command:**
`tail /var/log/messages | grep WAN`

**Allow http traffic from WAN to DMZ based on web01**
```
configure
set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp
set firewall name WAN-to-DMZ rule 10 description "Allow WAN Access to Web01 HTTP"
commit
save
```

## DMZ to WAN
allowing established connections back out again
```
configure
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state established enable 
commit
save
```

## DMZ and LAN Traffic
We are going to continue our firewalling by creating default firewalls for LAN and DMZ and link them to zone policies
```
set firewall name LAN-TO-DMZ default-action drop
set firewall name LAN-TO-DMZ enable-default-log
set firewall name DMZ-TO-LAN default-action drop
set firewall name DMZ-TO-LAN enable-default-log

set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
commit
save
```

Allowing established connections from DMZ to LAN
```
configure
set firewall name DMZ-TO-LAN rule 1 action accept
set firewall name DMZ-TO-LAN rule 1 state established enable 
commit
save
```

Logging from DMZ to LAN
```
configure
set firewall name DMZ-TO-LAN rule 10 action accept
set firewall name DMZ-TO-LAN rule 10 destination port 1514
set firewall name DMZ-TO-LAN rule 10 protocol udp
set firewall name DMZ-TO-LAN rule 10 description "Allow LAN Access to DMZ"
commit
save
```

LAN to DMZ http
```
configure
set firewall name LAN-TO-DMZ rule 10 action accept
set firewall name LAN-TO-DMZ rule 10 destination address 172.16.50.3
set firewall name LAN-TO-DMZ rule 10 destination port 80
set firewall name LAN-TO-DMZ rule 10 protocol tcp
set firewall name LAN-TO-DMZ rule 10 source address 172.16.150.0/24
set firewall name LAN-TO-DMZ rule 10 description "Allow LAN access to web01"
commit
save
```

## LAN to WAN
let everything from lan to wan through
```
configure
set zone-policy zone WAN from LAN firewall name LAN-TO-WAN
set firewall name LAN-TO-WAN rule 1 action accept
commit
save
```

WAN to LAN
```
configure
set zone-policy zone LAN from WAN firewall name WAN-TO-LAN
commit
save
```
allow all traffic from wan to lan
```
set firewall name WAN-TO-LAN rule 1 action accept
commit
save
```

## FW-MGMT
LAN-TO-MGMT
Allow any established connections through
```
set firewall name LAN-TO-MGMT rule 1 action accept
set firewall name LAN-TO-MGMT rule 1 state established enable
set firewall name LAN-TO-MGMT rule 1 description "allow established connections through"
commit 
save
```
Allow logs from LAN to log01
```
set firewall name LAN-TO-MGMT rule 15 action accept
set firewall name LAN-TO-MGMT rule 15 destination address 172.16.200.10
set firewall name LAN-TO-MGMT rule 15 protocol udp
set firewall name LAN-TO-MGMT rule 15 destination port 1514
commit
save
```
Allow ICMP to log01 from LAN
```
set firewall name LAN-TO-MGMT rule 20 action accept
set firewall name LAN-TO-MGMT rule 20 destination address 172.16.200.10
set firewall name LAN-TO-MGMT rule 20 protocol icmp
commit
save
```
MGMT-TO-LAN
This allows mgmt to initiate any connection
```
set firewall name MGMT-TO-LAN rule 1 action accept
commit
save
```

## Debugging Firewall Rules
For debugging the firewall it is important that logging is enabled. Below is the general syntax to turn logging on for a given firewall rule

`set firewall name [firewall-name-goes-here] enable-default-log`

important information needed are the protocol used, destination port, and destination address. This information is used for created the firewall rule to allow the traffic.

## Exporting vyos configuration
For fw01 the following commands were used
```
show configuration > fw01.txt
scp fw01.txt miranda@10.0.17.38
```
Then for fw-mgmt the following commands were used
```
show configuration > fw-mgmt.txt
scp fw-mgmt.txt emily-crawford@10.0.17.13
```

Then, the files were uploaded via firefox on github