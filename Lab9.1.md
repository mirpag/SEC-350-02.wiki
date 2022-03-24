# Lab 9.1 - Remote Access 
> 💡We've hired a remote systems administrator.  This administrator will have access to our most sensitive systems via MGMT01 on the MGMT Segment.  We need to ensure that the access method is secure, encrypted and features multiple authentication steps.  In this case the authentication will be "what they have" in the form of a private key as well as the domain issued credentials for the remote server, mgmt01.  During week 10, we will add a GrayLog dashboard that shows when this account is accessed.

## Install the Windows Wireguard Client on traveler
[https://www.wireguard.com/install](https://www.wireguard.com/install)

### Create a new Wireguard Tunnel called mgmt-vpn:
1. Click on the arrow next to 'Add Tunnel'
1. Add empty tunnel
1. Enter a name
1. Save

## Configure wg0 on edge01
```
set interfaces wireguard wg0 address '10.0.99.1/24'
set interfaces wireguard wg0 peer traveler-miranda allowed-ips '10.0.99.100/32'
set interfaces wireguard wg0 peer traveler-miranda public-key traveler-key-goes-here-type-this-out
set interfaces wireguard wg0 port '51820'
run generate pki wireguard key-pair install interface wg0
commit
save
```

## Complete the wireguard configuration on traveler
Edit the mgmt-vpn tunnel to do so. 

![image](https://user-images.githubusercontent.com/70721251/159947928-9558c681-fd0e-4766-bd3f-0c61ea3b9688.png)

### Activate and ping 
![image](https://user-images.githubusercontent.com/70721251/159946930-ecb45e1b-5f21-4511-9389-a37a201f24dc.png)

> 💡At this stage, we have a virtual IP address on edge01, but we really can't do much else.  Our current zone definitions and firewalls do not account for the new interface wg0.  We need to fix that.

## Firewalls 
Create the following firewall definitions

### VPN-to-LAN
```
set firewall name VPN-to-LAN default-action drop
set firewall name VPN-to-LAN enable-default-log
set firewall name VPN-to-LAN rule 10 action accept
set firewall name VPN-to-LAN rule 10 destination address 172.16.200.11
set firewall name VPN-to-LAN rule 10 destination port 3389
set firewall name VPN-to-LAN rule 10 protocol tcp
set firewall name VPN-to-LAN rule 10 source address 10.0.99.100
commit
save
```

### LAN-to-VPN
```
set firewall name VPN-to-LAN default-action drop
set firewall name VPN-to-LAN enable-default-log
set firewall name VPN-to-LAN rule 1 action accept
set firewall name VPN-to-LAN rule 1 state established enable
commit
save
```

### VPN zone
```
set zone-policy zone LAN from VPN firewall name VPN-to-LAN
set zone-policy zone VPN from LAN firewall name LAN-to-VPN
set zone-policy zone VPN interface wg0
```

### FW-MGMT LAN-to-MGMT
```
set firewall name LAN-to-MGMT rule 40 action accept
set firewall name LAN-to-MGMT rule 40 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 40 destination port 338
set firewall name LAN-to-MGMT rule 40 protocol tcp 
set firewall name LAN-to-MGMT rule 40 source address 10.0.99.100
commit
save
```

## RDP
1. In your local server in Server Manager, go to the Remote Desktop property. This will currently say "Disabled". Click on this.
1. In the System Properties window, in the Remote Desktop section, click "Allow remote connections to this computer"
1. Click "Select Users" and add your desired administrative user. Click "OK"
1. Click "Apply" and "OK".
1. Refresh Server Manager. Remote Desktop should be enabled now. 

### RDP to mgmt01 from traveler
![image](https://user-images.githubusercontent.com/70721251/159946737-8a80d99e-65ac-40cd-8521-2e6f121e7cc2.png)
