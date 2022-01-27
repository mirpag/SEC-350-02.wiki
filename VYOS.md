# VYOS - Week 1

### Setting the Hostname
```
configure
set system host-name fw1-miranda
commit
save
exit
```

To ensure that the hostname has been set, repeat exit until you get to a login prompt.

### Interface Assignment
**Setting descriptions**
```
configure
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description MIRANDA-DMZ
set interfaces ethernet eth1 description MIRANDA-LAN
commit
save
exit
```

**Setting addresses**

Example: `set interfaces ethernet ethX address IPADDRESS/MASK`

```
configure
set interfaces ethernet eth0 address '10.0.17.138/24'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 address '172.16.150.2/29'
commit
save
exit
```
*You can show the interfaces by using the `show interfaces` command

**Gateway and DNS**
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
```

### Configuring fw01 for NAT and DNS Forwarding on fw01
```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```

*You can see the rule with the command `show nat source rule 10`

# VYOS - Week 2
### Changing the default password
```
configure
set system login user [username] authentication plaintext-password [password]
commit
save
```