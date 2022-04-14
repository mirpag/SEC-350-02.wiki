# Zeek 
> 💡Your company wants to be able to monitor the network traffic that goes into the DMZ and detect threats. Therefore, they assigned you the task of installing and configuring Zeek to be used for network monitoring and threat hunting.

## Initial setup 
* Complete the network configuration for your new Ubuntu system that will be used for zeek, so that it has:
    * Connection to the DMZ using the IP Address 172.16.50.3
    * Connection to the MGMT using the IP Address 172.16.200.13.  You will need to add a new interface in vSphere.

![image](https://user-images.githubusercontent.com/70721251/162226654-68bd4212-35eb-4a02-9e57-ba77095f291e.png)

![image](https://user-images.githubusercontent.com/70721251/163255538-e5abce59-c247-43b3-856d-9907f2e55aaf.png)

* Change your system's host name, call it zeek-yourname
    * `sudo hostname zeek-miranda`
* Make sure that your zeek system is able to reach the Internet, this would involve a DMZ-to-WAN rule for zeek that is wide open, you can disable it later.

![image](https://user-images.githubusercontent.com/70721251/162227288-ea61659e-ad0c-46bd-923b-569378514330.png)

* Add a named administrative user and change your champuser password as always.
    * `sudo adduser miranda`
    * `sudo usermod -aG sudo miranda`
    * `sudo usermod -aG adm miranda`
* Create a DNS entry pointing to zeek's mgmt ip address

## NTP
Install the NTP package
```
sudo apt install ntp
```

Check to see if ntp is enabled on boot with this command:

![image](https://user-images.githubusercontent.com/70721251/162226180-099b8af4-8dd0-4cca-95df-0afc9c3f389b.png)

If it is not enabled, use the following command
```
sudo systemctl enable ntpd
```

Verify that ntp is working correctly using the command
```
ntpq -p
```


![image](https://user-images.githubusercontent.com/70721251/163413041-148a335b-6a3b-4fb5-ba76-f80c212f1889.png)

![image](https://user-images.githubusercontent.com/70721251/163435616-5eb30430-a039-45cb-aac0-efc12417f026.png)
