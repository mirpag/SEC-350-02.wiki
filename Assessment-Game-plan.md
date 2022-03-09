# Game plan
* change network adapters to the correct interfaces, turn on all machines

## traveler-miranda
* change network adapter to wan
* login with champuser
* do any setup when logging in
* set ip address:10.0.17.38/24, default gateway (the following image was the configuration on rw01, this might have to change depending on the ip address assigned during the assessemnt)

![image](https://user-images.githubusercontent.com/70721251/157553894-ae286205-d7d7-46e6-b493-0f68a75cb5ee.png)


* control panel -> network and internet -> network and sharing center -> ethernet0 status -> properties
* add local admin user: type `lusrmgr`
* change hostname in settings
* restart
* finish setting up `edge01`
* generate ssh keys
* login to github, upload the public keys

## edge01-miranda
* set the network adapters to the following:
![image](https://user-images.githubusercontent.com/70721251/157554585-52510148-6530-4fc6-87a7-e247daaa65da.png)

* follow commands from [this page](https://github.com/mirpag/SEC-350-02/wiki/fw01-Build-Demo), making sure mgmt and wks01 can ping out to google.com 
* Once you can ssh into edge from mgmt, copy and paste the commands to save time. The commands are already on mgmt. 

## dhcp01-miranda
* move to lan interface
* set ips with netplan
* sudo netplan apply
* make sure there is networking
* follow the steps from the [dhcp section](https://github.com/mirpag/SEC-350-02/wiki/Assessment-Prep/ubuntu-dhcp-server) in the assessment prep notes

## nginx01-miranda
* move to dmz interface
* set ips with netplan
* sudo netplan apply
* make sure there is networking
* git clone https://github.com/ecrawford-0/tech-journal
* cd tech-journal/SEC350/assessment/prep/dhcp/
* chmod +x dhcp-setup.sh
* reboot