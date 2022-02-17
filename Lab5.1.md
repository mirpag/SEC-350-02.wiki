# Lab 5.1 - Logging Firewall Traffic

## Accessing fw01 from MGMT
Tweak your firewall listening addresses for ssh
```
delete service ssh listen-address 0.0.0.0
set service ssh listen-address 172.16.150.2
set service log level verbose
```

You should now be able to ssh into fw01 from mgmt now. 

## Accessing fw-mgmt from MGMT
Tweak your firewall listening addresses for ssh
```
delete service ssh listen-address 0.0.0.0
set service ssh listen-address 172.16.200.10
set service log level verbose
```

You should now be able to ssh into fw-mgmt from mgmt now. 

## fw01

The following syslog configuration shows the addition of another facility and level to the syslog configuration on fw01.  VYOS logs  denied traffic using the kern facility at debug level.  Add this facility to your syslog configuration on both fw01 and fw-mgmt in order to send these logs to log01.  Make sure to add the format shown below.  Informal testing also indicates that vyos sometimes needs to have syslog restarted (yes, the same way as on web01!) when you make these changes.   **Apply these changes to fw01 and fw-mgmt.**

![image](https://user-images.githubusercontent.com/70721251/154515485-f9320917-f7ea-4779-ad21-feba55535bae.png)

```
config
set system syslog host 172.16.200.10 facility kern level debug
set system syslog host 172.16.200.10 format octet-counted
set system syslog host 172.16.200.10 port 1514
commit
save
sudo systemctl restart rsyslog
```

# Allowing MGMT traffic
Allow ssh from your mgmt box to the web server. Enter the following commands in fw01:
```
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 description "allow ssh from mgmt01 to web01"
set firewall name LAN-to-DMZ rule 20 destination port 22
set firewall name LAN-to-DMZ rule 20 protocol tcp
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.3
set firewall name LAN-to-DMZ rule 20 source address 172.16.200.11
commit
save
```

You'll be able to ssh into web01 from mgmt now!

## Allowing Network Time Protocol
💡As we immerse ourselves into network denied traffic we will quickly realized that web01 really wants to know what time it is.  We have very restrictive firewall rules from WAN-TO-DMZ but they need to be relaxed for some classes of traffic such as NTP.

Create rule 10 for DMZ-to-WAN
```
set firewall name DMZ-to-WAN rule 10 action accept
set firewall name DMZ-to-WAN rule 10 description "allow web01 to connect to 123/udp"
set firewall name DMZ-to-WAN rule 10 protocol udp
set firewall name DMZ-to-WAN rule 10 destination port 123
set firewall name DMZ-to-WAN rule 10 source address 172.16.50.3
commit
save
```

Create rule 20 for WAN-to-DMZ
```
set firewall name WAN-to-DMZ rule 20 action accept
set firewall name WAN-to-DMZ rule 20 description "allow established connections through"
set firewall name WAN-to-DMZ rule 20 state established enable
commit
save
```

On web01, check to make sure ntp is working
```
systemctl restart chronyc
sudo chronyc sources
```

Your output should look similar to this:

![image](https://user-images.githubusercontent.com/70721251/154540205-8e7e1fee-a472-4819-b692-16e31e9930cf.png)


## Difficulties 
* fw-mgmt logs would not show in graylog - I did not apply the firewall rules on mgmt 

To fix, run the following commands

```
set zone zone LAN from MGMT firewall name MGMT-to-LAN
set zone zone MGMT from LAN firewall name LAN-to-MGMT
commit
save
```

