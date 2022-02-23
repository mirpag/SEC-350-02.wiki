# Lab 5.2 - Windows Logging 

## Windows Time
🕐 Time is often an issue when a system uses Kerberos for authentication.  Time skew can prevent login and results in hard to debug errors.  For this reason, before you install ADDS/DNS, always, always make sure your server has an accurate source of time.  The server itself becomes the source of time domain joined systems.  The following illustrates the administrative commands necessary to make this happen.  For you motivated individuals, you can find the powershell equivalent.

![image](https://user-images.githubusercontent.com/70721251/155374372-f2370280-f3e0-4bdd-bb35-01ec3388f474.png)

## yourname.local

## LAN-to-MGMT firewall rules
```
set firewall name LAN-TO-MGMT rule 30 action accept
set firewall name LAN-TO-MGMT rule 30 description "Allow 172.16.150 -172.16.150.100 connection to MGMT"
set firewall name LAN-TO-MGMT rule 30 destination address 172.16.200.11
set firewall name LAN-TO-MGMT rule 30 source address 172.16.150.50-172.16.150.100
```
Now, you can add wks01 to the miranda.local domain. Be sure to change the dns server to mgmt01's IP (172.16.200.11). The machine will need to restart

## DNS records for LAN, MGMT, and, DMZ
```
Add-DnsServerPrimaryZone -NetworkID "172.16.150.0/24" -ReplicationScope "Domain"
Add-DnsServerPrimaryZone -NetworkID "172.16.50.0/29" -ReplicationScope "Domain"
Add-DnsServerPrimaryZone -NetworkID "172.16.200.0/28" -ReplicationScope "Domain"
```

![image](https://user-images.githubusercontent.com/70721251/155375044-cda8c204-8843-43cd-ab00-743bad868a56.png)

## Add A records and PTR records
This can be done via the DNS manager GUI or via powershell. I opted to use the GUI.

miranda.local - Forward lookup zone

![image](https://user-images.githubusercontent.com/70721251/155401055-388d7fc3-1f2c-4b26-af99-1625427fe1ab.png)

150.16.172.in-addr.arp - Reverse lookup zone

![image](https://user-images.githubusercontent.com/70721251/155401155-aebc4e09-b992-487e-9552-42db5292990f.png)

200.16.172.in-addr.arp - Reverse lookup zone

![image](https://user-images.githubusercontent.com/70721251/155401335-a41ad878-e153-4c99-9d7b-d56d049266e0.png)

50.16.172.in-addr.arp - Reverse lookup zone

![image](https://user-images.githubusercontent.com/70721251/155401400-b0346a32-f10a-402b-927c-9b205bfb4959.png)

On powershell, commands will look similar to this:
```
Add-DnsServerResourceRecordA -Name "fw-mgmt" -ZoneName "miranda.local" -IPv4Address "172.16.200.2"
Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "0.200.16.172.in-addr.arpa" -PtrDomainName "fw-mgmt"
```

Following that, change the dns server to mgmt (172.16.200.11) using `nmtui` on log01

Check to see if all dns was setup correctly on wks01

![image](https://user-images.githubusercontent.com/70721251/155402031-bd0c1e3c-8b18-4846-ade4-31a4b1940fdc.png)

## Windows Event Logs -> Graylog
Browse to graylog on mgmt: `log01:9000`

### Beats input
The new input feed should look like this:

![image](https://user-images.githubusercontent.com/70721251/155394297-f3a558b9-3054-45cf-800a-68989d7dac78.png)

Make sure to allow 5044/tcp through log01's firewall:
```
firewall-cmd --add-port=5044/tcp -permanent
firewall-cmd --reload
firewall-cmd --list-all
```

### Sidecar
Click `Create or resuse a token for the graylog-sidecar user`

![image](https://user-images.githubusercontent.com/70721251/155402543-15f4c79e-64e9-4ca5-b6a2-e56e3a4112e0.png)

Create the windows token, and make sure to copy this to a safe place to use later.
 
![image](https://user-images.githubusercontent.com/70721251/155402696-5b163552-101a-4a01-92f5-c4d4e43978a8.png)

### Installing sidecar via powershell on mgmt
```
mkdir C:\SEC350
cd C:\SEC350
wget https://github.com/Graylog2/collector-sidecar/releases/download/1.1.0/graylog_sidecar_installer_1.1.0-1.exe -o sidecar.exe
.\sidecar.exe /S -SERVERURL=http://log01:9000/api -APITOKEN=yourapitoken
cd 'C:\Program Files\Graylog\sidecar
.\graylog-sidecar.exe -service install
.\graylog-sicecar.exe -service start
```

Once sidecar is running, it should look similar to this 

![image](https://user-images.githubusercontent.com/70721251/155403530-1d603342-334a-475c-aabc-03296389124c.png)

### Collector configurations
![image](https://user-images.githubusercontent.com/70721251/155403629-9901f930-8a23-4087-a3cc-9da56db7b687.png)

💡The following configuration will tell our sidecar on mgmt01 to send all security events to log01 over port 5044/tcp.  This in turn connects to our beat input.

```
Needed for Graylog <- this should be a comment
fields_under_root: true
fields.collector_node_id: ${sidecar.nodeName}
fields.gl2_source_collector: ${sidecar.nodeId}

output.logstash:
-hosts: ["log01:5044"]
path:
-data: C:\Program Files\Graylog\sidecar\cache\winlogbeat\data
-logs: C:\Program Files\Graylog\sidecar\logs
tags:
-windows
winlogbeat:
-event_logs:
-name: Security
```

Remember to click `Update`

Under the Admin tab, select the winlogbeat checkbox, then click `configure`, and apply the configuration

![image](https://user-images.githubusercontent.com/70721251/155404668-b3e6d482-b6cc-431d-a718-d0e93fd00822.png)

If you go back to the overview section, and click show messages, the windows logs from mgmt will be sent now

![image](https://user-images.githubusercontent.com/70721251/155400230-a79551f3-bccb-40b3-80a1-60f3d3aa14b2.png)

# Difficulties
1. When I was adding the forward and reverse lookup zones, I had to delete a few entries because I added them in wrong
1. Wks01 was not added to the domain right away, and this turned out to be a firewall rule issue, rather than a dns issue.