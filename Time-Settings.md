# Time Settings

## Linux
1. Edit the rsyslog.conf file and comment out the following line: `#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`
1. Restart rsyslog: systemctl restart rsyslog
1. Test to see if the change worked

```
logger -t test whattimeisit
sudo cat /var/log/messages | grep whattimeisit
```

The commands should look like this:

![image](https://user-images.githubusercontent.com/70721251/152377522-3e5b67a6-89e6-4a55-a894-a3c6749b10a7.png)