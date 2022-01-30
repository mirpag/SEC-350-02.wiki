# SYSLOG

## Configuring rsyslog services on log10
First, allow UDP and TCP 514 for syslog traffic permanently

```
sudo firewall-cmd --add-port=514/udp --permanent
sudo firewall-cmd --add-port=514/tcp --permanent
sudo firewall-cmd --reload
```

Now, edit the /etc/rsyslog.conf file to receive syslog messages over ports 514 tcp and udp. Uncomment the following lines and restart the service

![image](https://user-images.githubusercontent.com/70721251/151054390-f962beac-bced-4a0e-9e6d-d937120d025a.png)

Check to see if rsyslog is listening appropriately to these ports

![image](https://user-images.githubusercontent.com/70721251/151055666-3ba52c45-0e36-41fa-ab28-9302826dcdaa.png)

## Configuring rsyslog client on web01
Create the following file: /etc/rsyslog.d/sec350.conf and restart rsyslog on web01
![image](https://user-images.githubusercontent.com/70721251/151056020-6e8e64d3-c3e5-46c3-b69a-079af151de64.png)

```
💡 the line in sec350.conf means:
user=syslog facility
notice=syslog priority
@=UDP, @@ means TCP, so we are only going to send UDP
172.16.50.5=Remote Syslog Server
```

##  Test rsyslog messaging from web01 to log01
On log01, tail -f the /var/log/messages file

On web01, use the local logger utility to send a syslog message

![image](https://user-images.githubusercontent.com/70721251/151056327-e49fd6f4-cc5c-440d-80c1-c997493e48db.png)

![image](https://user-images.githubusercontent.com/70721251/151056462-3844a48f-ff41-4c0c-b918-c4fdac8835f9.png)

# Week 2 
### Address how to log authpriv messages
💡Having all of our remote logs stuffed into log01's  /var/log/messages or /var/log/secure is not helpful. Remote logs should be segregated and ideally stored on reliable and redundant storage in a manner that supports dealing with discrete event types. We are going to store logs in a directory hierarchy in order to provide this organization.

### Augment your rsyslog documentation to cover the new drop in file configuration
![image](https://user-images.githubusercontent.com/70721251/151718332-216f96ce-ec0c-4936-becf-caefd84d6861.png)

on log01

```
wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
1) systemctl restart rsyslog
3) ls -lR --color /var/log/remote-syslog/
4) cat /var/log/remote-syslog/web01-miranda/2022.02.30.SEC350.log
```

on web01
`2) logger -t SEC350 Testing web01->log01 custom rsyslog configuration`

###  Changes to the web01 client to forward authentication events
Edit /etc/rsyslog.d/sec350.conf

```
user_notice @172.16.50.5
authpriv.* @172.16.50.5
```

Restart rsyslog
`systemctl restart rsyslog`