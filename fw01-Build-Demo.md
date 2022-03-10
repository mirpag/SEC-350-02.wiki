# fw01 build demo
## Interface commands
```
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'MIRANDA-LAN'

set service ssh listen-address '172.16.150.2'

set interfaces ethernet eth0 address '10.0.17.138/24'
set interfaces ethernet eth0 description 'SEC350-WAN'

set service ssh listen-address '10.0.17.138'

set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'MIRANDA-DMZ'
```

## system commands
```
set system host-name "edge01-miranda'
set system name-server '10.0.17.2'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
```

## service commands
```
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding system
```

## nat source commands
```
set nat source rule 10 description 'NAT FROM DMZ to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'

set nat source rule 15 description 'NAT FROM LAN TO WAN'
set nat source rule 15 outbound-interface 'eth0'
set nat source rule 15 source address '172.16.150.0/24'
set nat source rule 15 translation address 'masquerade'

set nat source rule 20 description 'NAT FROM MGMT to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '172.16.200.0/28'
set nat source rule 20 translation address 'masquerade'
```

## protocols commands
```
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
```

## nat destination
```
set nat destination rule 10 description 'HTTP->WEB01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'
set nat destination rule 20 description 'SSH->jump'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'
```

## zone policy 1
```
set zone-policy zone WAN interface 'eth0'
set zone-policy zone DMZ interface 'eth1'
set zone-policy zone LAN interface 'eth2'
```

## syslog commands
```
set system syslog global facility all level 'info'
set system syslog global facility protocols level 'debug'
set system syslog host 172.16.200.10 facility kern level 'debug'
set system syslog host 172.16.200.10 format octet-counted
set system syslog host 172.16.200.10 port '1514'
```

# Setting up the firewalls
## WAN TO DMZ
```
set firewall name WAN-to-DMZ default-action 'drop'
set firewall name WAN-to-DMZ enable-default-log

set firewall name WAN-to-DMZ rule 10 action 'accept'
set firewall name WAN-to-DMZ rule 10 description 'Allow WAN Access to nginx HTTP'
set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.5'
set firewall name WAN-to-DMZ rule 10 destination port '80'
set firewall name WAN-to-DMZ rule 10 protocol 'tcp'

set firewall name WAN-to-DMZ rule 20 action 'accept'
set firewall name WAN-to-DMZ rule 20 description 'allow established connections through'
set firewall name WAN-to-DMZ rule 20 state established 'enable'

set firewall name WAN-to-DMZ rule 30 action 'accept'
set firewall name WAN-to-DMZ rule 30 description 'Allow ssh into jump'
set firewall name WAN-to-DMZ rule 30 destination port '22'
set firewall name WAN-to-DMZ rule 30 protocol 'tcp'
```

## DMZ TO WAN
```
set firewall name DMZ-to-WAN default-action 'drop'
set firewall name DMZ-to-WAN enable-default-log
set firewall name DMZ-to-WAN rule 1 action 'accept'
set firewall name DMZ-to-WAN rule 1 state established 'enable'
set firewall name DMZ-to-WAN rule 10 action 'accept'
set firewall name DMZ-to-WAN rule 10 description 'allow web01 to connect to 123/udp'
set firewall name DMZ-to-WAN rule 10 destination port '123'
set firewall name DMZ-to-WAN rule 10 protocol 'udp'
set firewall name DMZ-to-WAN rule 10 source address '172.16.50.3'
set firewall name DMZ-to-WAN rule 20 action accept
set firewall name DMZ-to-WAN rule 20 description "allow nginx01 to connect to the web"
set firewall name DMZ-to-WAN rule 20 source address 172.16.50.5
```

## DMZ-TO-LAN
```
set firewall name DMZ-to-LAN default-action 'drop'
set firewall name DMZ-to-LAN enable-default-log
set firewall name DMZ-to-LAN rule 1 action 'accept'
set firewall name DMZ-to-LAN rule 1 state established 'enable'

set firewall name DMZ-to-LAN rule 10 action 'accept'
set firewall name DMZ-to-LAN rule 10 description 'Allow LAN access to DMZ'
set firewall name DMZ-to-LAN rule 10 destination port '1514'
set firewall name DMZ-to-LAN rule 10 protocol 'udp'
```

## LAN-TO-DMZ
```
set firewall name LAN-to-DMZ default-action 'drop'
set firewall name LAN-to-DMZ enable-default-log
set firewall name LAN-to-DMZ rule 10 action 'accept'
set firewall name LAN-to-DMZ rule 10 description 'Allow LAN access to nginx'
set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall name LAN-to-DMZ rule 10 destination port '80'
set firewall name LAN-to-DMZ rule 10 protocol 'tcp'
set firewall name LAN-to-DMZ rule 20 action 'accept'
set firewall name LAN-to-DMZ rule 20 description 'allow mgmt01 access to dmz'
set firewall name LAN-to-DMZ rule 20 destination port '22'
set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
set firewall name LAN-to-DMZ rule 20 source address '172.16.200.11'
```

## LAN-TO-WAN
```
set firewall name LAN-to-WAN default-action 'drop'
set firewall name LAN-to-WAN enable-default-log
set firewall name LAN-to-WAN rule 1 action 'accept'
```

## WAN TO LAN
```
set firewall name WAN-to-LAN default-action 'drop'
set firewall name WAN-to-LAN enable-default-log
set firewall name WAN-to-LAN rule 1 action 'accept'
```

## zone policy - firewall
```
set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'
set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'

set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'
set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'

set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'
set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'
```