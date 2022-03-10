# Assessment Prep Assignment
Several systems in your current environment will be removed the day before the assessment, first thing in the morning.  These include:
* rw01
* fw01
* web01

> 💣 This means that all outstanding labs/homework that depends on your existing environment must be completed the day before the assessment.

Between now and then you should rehearse, backup any relevant configurations you might need and organize your notes (perhaps build a playbook), and labs that will assist you during the assessment.

## Assessment Description
For the assessment, you will be given a 3 zone network to configure that consists of:
1. traveler.  A WAN based road warrior user running Windows 10. (this replaces the linux rw01)
1. edge01.  A vyOS Firewall with three interfaces (WAN, DMZ, LAN).  You will need to add an interface using vCenter. (this replaces fw01)
1. nginx01.  A DMZ based nginx web server running Ubuntu (this replaces web01 and apache)
1. dhcp01.  A LAN based dhcp server running Ubuntu

## Requirements
* All systems should have an accurate hostname.
* All Linux systems should have a named sudo or administrator user.
* The two new ubuntu systems do not have a firewall enabled, this is ok (for now)
* wks1, mgmt01 should be able to surf the internet.
* wks1, mgmt1 should be able to navigate to nginx01
* mgmt01 should be able to ssh to nginx01
* nginx01 should be able to ping log01
* nginx01 and dhcp01 should log auth and auth/priv events and user events to log01/graylog.
* nginx01 should have a custom web page (practice this on jump)
* traveler should be able to get to nginx01's custom test page by navigating to edge01's WAN IP address.
* dhcp must log dhcp events to graylog.  This will require research before the assessment.  You did a dhcp server in SYS255.  Here is a great document for installing it on ubuntu.
* traveler should be able to perform ssh keybased authentication with jump.  Traveler is a Windows box, but ssh on powershell is nearly exactly the same as linux to include key generation.
* dhcp01 should serve a pool of dhcp addresses to the LAN from .100 to .150.
* WKS1 should use dhcp addressing
* edge01 should log kernel events (the firewall deny messages to graylog)

## Hints
* You do not need to work serially through this assessment, it is the end result that matters. If you are waiting for a reboot on traveler, then start configuring your other servers.
* Work on things that are worth more points first!
* Get all communications working BEFORE creating zones and locking down the firewalls.  It's terribly difficult to debug both services and network firewalls at the same time.
* Make sure to link your firewalls to the appropriate From and To zones.
* Make sure you have the correct netmask on all Linux systems.
* --permanent flag on centos firewall configurations, reload after change.
* Restart any service if you touch a configuration file (network, nginx, rsyslog, etc…). `systemctl restart [service]`
* Make sure you include the appropriate vsphere label on all deliverables where your name is not obvious in the console.
* Check every VM's network settings to make sure they are on the correct segment.
* Don't forget to look at /var/log/messages to debug firewall issues.
* Do not try to use the default gateway address 10.0.17.2 as your WAN interface IP address as this will cause problems for other students and might be embarrassing.

## Rebuild firewall
[FW01 Build Demo](https://github.com/mirpag/SEC-350-02/wiki/fw01-Build-Demo)

## Nginx Web Server
*Practiced on jump*

**Step 0 - make sure jump can actually connect to the web**
```
set firewall name DMZ-to-WAN rule 20 action accept
set firewall name DMZ-to-WAN rule 20 description "allow nginx01 to connect to the web"
set firewall name DMZ-to-WAN rule 20 source address 172.16.50.5
```

**Step 0.1 - LAN-to-DMZ**
```
set firewall name LAN-to-DMZ default-action-drop
set firewall name LAN-to-DMZ enable-default-log
set firewall name LAN-to-DMZ rule 10 action accept
set firewall name LAN-to-DMZ rule 10 description "allow LAN access to nginx01"
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.5
set firewall name LAN-to-DMZ rule 10 destination port 80
set firewall name LAN-to-DMZ rule 10 protocol tcp
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 description "allow mgmt access to nginx01"
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.5
set firewall name LAN-to-DMZ rule 20 destination port 22
set firewall name LAN-to-DMZ rule 20 protocol tcp
set firewall name LAN-to-DMZ rule 20 source address 172.16.200.11
set firewall name LAN-to-DMZ rule 30 action accept
set firewall name LAN-to-DMZ rule 30 description "allow ping from nginx to log01"
set firewall name LAN-to-DMZ rule 30 destination address 172.16.50.5
set firewall name LAN-to-DMZ rule 30 protocol icmp
set firewall name LAN-to-DMZ rule 30 source address 172.16.200.10
```

**Step 0.2 - IP and hostname changes**

`/etc/netplan/00-installer-config/yaml`

![image](https://user-images.githubusercontent.com/70721251/156936876-5bcfb560-31c8-4c14-94e8-929c435c2f4b.png)

`sudo netplan apply`

Now, go to `/etc/cloud/cloud.cfg` and change `preserve_hostname` to `true`

Change `/etc/hosts` as well to reflect the new hostname

![image](https://user-images.githubusercontent.com/70721251/156937020-502aa7e7-82a6-429e-a0fe-58c920b2c521.png)

`sudo hostnamectl set-hostname nginx01-miranda`

Make sure to create a named admin user

```
sudo adduser miranda-adm
sudo usermod -aG sudo miranda-adm
sudo usermod -aG adm miranda-adm
```

**Step 1 - Installing Nginx**
```
sudo apt update
sudo apt install nginx -Y
```

**Step 2 – Adjusting the Firewall**

We only need traffic on port 80, so HTTP will be fine for this. 
```
sudo ufw app list
sudo ufw allow 'Nginx HTTP'
sudo ufw status
```

At this point, the firewall will most likely not be up and running. Enable this and check.

```
sudo ufw enable
sudo ufw status
```

**Step 3 – Checking your Web Server**
```
sudo systemctl status nginx
sudo vi /var/www/html/index.html
sudo systemctl restart nginx
```

Your server should be active and running. 

![image](https://user-images.githubusercontent.com/70721251/156937163-e4de7b29-c65e-45b5-8d96-005cb31a0a66.png)

Make sure this is being logged by sending user, auth, and authpriv log auth to log01/graylog

![image](https://user-images.githubusercontent.com/70721251/156937821-bc0e9e15-a460-4681-ae0d-513d692e4d90.png)

`sudo systemctl restart syslog` if needed

## Ubuntu DHCP Server
You can also practice this on jump, just move it to LAN, change the IP to something else and see if you can get wks01 to use dhcp services for IP, Netmask, Gateway and DNS settings.  Make sure to reset wks01 to static.  Research how to configure the DHCP server to log to local syslog and then adjust your local rsyslog configuration to send DHCP lease information to graylog on UDP/1514.

Change the network adapter to LAN.

Begin by changing the IP address. This is done in the `/etc/netplan/00-installer-config.yaml` file

![image](https://user-images.githubusercontent.com/70721251/157550757-ff70f904-90a6-4f32-a47e-6472a2f3da0f.png)

Apply this with `sudo netplan apply`

Change the hostname of the machine:

![image](https://user-images.githubusercontent.com/70721251/157550931-2fb69821-9148-4e02-a3a2-f4a31c33852d.png)

Change preserve_hostname to true in the cloud.cfg file

![image](https://user-images.githubusercontent.com/70721251/157551012-b7912373-65fa-42f5-b15e-9429b4049c95.png)

```
sudo hostnamectl set-hostname dhcp01-miranda
```

Make a named sudo user
```
sudo adduser miranda-adm
sudo usermod -aG sudo miranda-adm
sudo usermod -aG adm miranda-adm
```

**Install DHCP**

```
sudo apt install isc-dhcp-server -y
```
edit `/etc/dhcp/dhcpd.conf`

![image](https://user-images.githubusercontent.com/70721251/157577688-2f3e07c4-5274-4e88-b57a-2615639c6ddd.png)

edit `/etc/default/isc-dhcp-server`

![image](https://user-images.githubusercontent.com/70721251/157551691-b6ac950a-bc13-41be-9192-b29178675dc8.png)

After dhcp is setup, test with wks01. Wks01's configuration looked like this before dhcp

![image](https://user-images.githubusercontent.com/70721251/157551983-d0c9137e-446a-4849-88e9-2322d07d7ece.png)

After switching the properties to automatically obtaining the ip address and dns server, run the following commands in cmd line:
```
ipconfig /release
ipconfig /renew
ipconfig /all
```
![image](https://user-images.githubusercontent.com/70721251/157552441-6e77aaf4-8919-4dd5-8eae-cfa0e6541641.png)

Now, you just have to log this. In `/etc/dhcp/dhcp.conf`, add the following line:

![image](https://user-images.githubusercontent.com/70721251/157543560-f7c87c79-f13e-430e-9a6b-c44dedfde718.png)

In /etc/rsyslog.d/sec350.conf:
![image](https://user-images.githubusercontent.com/70721251/157552835-03e9f3ac-fa8e-4ee5-bb9c-c0263dc60f1e.png)

```
sudo systemctl restart syslog
```

Run your `ipconfig` commands again for a new lease

This should now show up in graylog. If not, check your ip configuration and mess with it
![image](https://user-images.githubusercontent.com/70721251/157550415-de33ab32-a769-44d3-8b7e-bcb1f2a3baf9.png)

## Traveler is a Windows System
You should research how to create a keypair using powershell or putty and make sure you can adjust jumps authorized_keys file to use your new windows public key.

**Step 1 - check if ssh is installed**

In command prompt run the `ssh` command. You should get the following reply:

![image](https://user-images.githubusercontent.com/70721251/156610544-eb51af2b-f4c0-489c-922c-1e4853718aef.png)

From the Windows 10 Fall 2018 update, Windows 10 now comes with a built-in ssh client. This means you should be all set to start.

**Step 2 - Create the SSH Key pair**

In command prompt, run the `ssh-keygen -b 4096` command.

When prompted for the file where you would like to save the key, press enter so it stays in the default location. Keep default values, and add a passphrase if you so choose. 

The keys are stored in this location by default:

```
C:\Users\WINUSER/.ssh/id_rsa.pub
```

**Step 3 - Copy your public key to your clipboard**

This can be done using notepad!

```
notepad C:\Users\WINUSER/.ssh/id_rsa.pub
```

Now, Ctrl+A and Ctrl+C this public key. 

Open up a PuTTy session with the box you want to passwordless ssh into and paste this into the authorized_keys file. (The directory is /home/miranda/.ssh/)

:wq to save. 

You should now be able to ssh into jump from mgmt!

![image](https://user-images.githubusercontent.com/70721251/156613509-3c67fcb8-14c7-41dd-a264-220c91ede934.png)

## Clearing the firewall configuration
You should rehearse vyos commands by clearing your current configuration.  The following commands will do that.  Note, this configuration will likely have the vyos/vyos password combination because that is what it ships with.  The following video walks you through a rebuild of the week 5 fw1 configuration.

```
configure
load /opt/vyatta/etc/config.boot.default
commit
Save
```

```
to save and load a backup config file
Save backup_1
Load /config/backup_1
```

