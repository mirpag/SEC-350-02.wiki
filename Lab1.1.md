# Lab 1.1 - Routing and DMZ
![image](https://user-images.githubusercontent.com/70721251/151045965-c77e4afd-45bb-4ce0-8d54-202a5acff687.png)

_Example Architecture_

## Network address assignments
**fw01-miranda**
1. WAN/24
    1. 10.0.17.138
1. DMZ/29
    1. 172.16.50.2
1. LAN/24
    1. 172.16.150.2

**web01-miranda**
1. DMZ/29
    1. 172.16.50.3	

**log01-miranda**
1. DMZ/29
    1. 172.16.50.5

**rw01-miranda**
1. WAN/24
    1. 10.0.17.38

### Things to keep in mind
1. When using `nmtui`, make sure to change the configuration from "automatic" to "manual" before finishing up the configuration.
1. No root creds? Use `sudo` in front of the commands!! Don't forget that!!