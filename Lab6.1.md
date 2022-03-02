# Lab 6.1 Port Forwarding and Jump Boxes
💣rw01 has a bit too much information about our internal DMZ network.  Specifically, rw01 knows the internal routing for our DMZ and used this information to create a static route from SEC350-WAN to the DMZ.  A better alternative is to mask the presence of the DMZ altogether with NAT destination rules.

## Remove static route from rw01
![image](https://user-images.githubusercontent.com/70721251/155555683-7fa56ed2-dd3c-4ef7-8b58-4628e6557fd9.png)

## Port forwarding
Set nat destination rule 10 on fw01 using the following commands. This will let any port 80 traffic coming to our firewalls WAN/eth0 interface to be forwarded onto web01
```
set nat destination rule 10 description HTTP->WEB01
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
```

now, curl to fw01's eth0 int IP address

![image](https://user-images.githubusercontent.com/70721251/155556896-fbb14e3d-098e-455c-87da-bc8a4aa44ad3.png)

## The Jump Box
> 💡A Jump Box is a system, normally exposing SSH, RDP or a VPN port to a less secure network.  It is typically located within a DMZ and is used as an initial access point for remote administration.  Once authenticated to the Jump Box, you can leverage its position in the network to pivot to internal systems.  It is regularly used in industry when someone needs network access.  The JumpBox needs to be resistant to Bruteforce password attacks and be watched like a hawk. It's access to internal networks should be restricted to what it needs and no more. We are going to deploy one of these to the DMZ for our external web admin to use when administering the web server.

First, set jump's net adapter to DMZ

![image](https://user-images.githubusercontent.com/70721251/155557199-48d889a9-9f16-4358-9969-a45fe0a4b3ad.png)

Using netplan, configure the network. This was also done in a previous [SYS265 lab](https://github.com/mirpag/Tech_Journal/wiki/Docker)

`sudo vi /etc/netplan/*.yaml`

![image](https://user-images.githubusercontent.com/70721251/155559212-674a69c9-31ca-4f1c-b9f7-7875b8f712a2.png)

:wq to save, then apply the configuration

`sudo netplan apply`

The last thing will be to change champuser's default password. Do this with the command `sudo passwd champuser` 

![image](https://user-images.githubusercontent.com/70721251/155560243-86aaf38a-571b-4ccc-bde1-4e3e0f029dc0.png)

## Firewalls and SSH
Adjust the firewall rules from MGMT-TO-LAN and LAN-TO-DMZ  such that mgmt01 can ssh into any server on the DMZ.

I only had to modify the LAN-to-DMZ rules, since MGMT-to-LAN was all set

```
set firewall name LAN-to-DMZ rule 30 action accept
set firewall name LAN-to-DMZ rule 30 description "Allow LAN access to web01"
set firewall name LAN-to-DMZ rule 30 destination address 172.16.50.1-172.16.50.6
set firewall name LAN-to-DMZ rule 30 port 22
set firewall name LAN-to-DMZ rule 30 protocol 30
set firewall name LAN-to-DMZ rule 30 source address 172.16.200.11
commit
save
```

I also realized that I could have just updated rule 20 to reflect this change, but instead I just deleted it since it wasn't needed anymore
```
delete firewall name LAN-to-DMZ rule 20
commit
save
```

Now, you should be able to ssh to web01 and jump from mgmt

![image](https://user-images.githubusercontent.com/70721251/155566605-1daf50cc-e0d7-4f54-9014-9e4aadf967ab.png)

### Passwordless account
![image](https://user-images.githubusercontent.com/70721251/155572216-dbcdbb0d-2835-404f-bbe2-5fdc2518ce45.png)

When moving over the public key from rw01 to jump, I needed to open putty sessions on mgmt for both boxes. Then, copy and paste over. 

## Port Forward TCP/22 -> Jump
```
set nat destination rule 20 description SSH-> jump
set nat destination rule 20 port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
```
Make sure to also add a WAN-to-DMZ rule to allow ssh to jump

![image](https://user-images.githubusercontent.com/70721251/156438140-3ee85ce0-8123-4dd4-ae6b-9829b9f2bb5e.png)

To allow ssh from rw01, you need to get rid of the known_hosts file. After doing so, ssh will work
![image](https://user-images.githubusercontent.com/70721251/156437849-dc0aad18-0654-482a-b7e3-3b240cf0c71a.png)

## Sending authentication events to Graylog
On jump, add the following file to /etc/rsyslog.d:

![image](https://user-images.githubusercontent.com/70721251/156443541-64014fc2-08f3-42fc-b83b-5c4194664804.png)

Make sure you don't have any extra spaces or characters.

Now, ssh into a fake account. This will fail and generate a log. Then, ssh into your passwordless account. 

![image](https://user-images.githubusercontent.com/70721251/156441420-6800d822-e169-40a2-9165-4dcd1a2e6125.png)

![image](https://user-images.githubusercontent.com/70721251/156443449-56108fd3-6ed5-4f0a-a7a3-b0fbb95d38ba.png)

# Difficulties
Creating a passwordless account where the public key is the only form of authentication was the biggest issue. I had trouble figuring out how to send my public key over to jump. I ended up opening up putty sessions on mgmt for rw01 and jump, and copy & pasting the public key over.