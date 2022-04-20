# Lab 12.1 Log Visualization

> 💡Raw data in the form of indexed logs is not nearly as helpful as data that is processed, displayed and visualized with an objective of providing actionable information

## Authentication Index and Stream
### Create an authentication index
In Graylog, under Stream/Indices, create a new index. Add a title and a description, and save the index. 

![image](https://user-images.githubusercontent.com/70721251/164283713-5aca5030-c63b-4568-940d-6de683a0a958.png)

### Create and authentication stream
Now, create a stream that includes the authentication index you just created.

![image](https://user-images.githubusercontent.com/70721251/164283920-789f172f-7c9e-4fa7-b4fe-0a35c6f16454.png)

### Creating a stream ruleset
Now, generate an invalid ssh login with putty. Test this against the authentication stream. 

![image](https://user-images.githubusercontent.com/70721251/164284675-605390b5-c96f-44f9-a33e-3ccfe7ac2a51.png)

We are going to create a new stream rule in order to filter the results a bit. This rule will check that the `facility_num` is 4 and the `level` is 6. 

![image](https://user-images.githubusercontent.com/70721251/164284976-7d0824c3-71fa-4584-9d7f-bad97bacfd23.png)

Once we start the stream and try an invalid login on nginx (both an invalid user and a valid user with an incorrect login), our logs should look like this:

![image](https://user-images.githubusercontent.com/70721251/164285244-df05087c-0d7c-4c51-9d2b-e0e126a2b722.png)

The failed login for the local machine and an ssh connection will have different `facility_num` and `level` values. 

to allow us to obtain both types of logs through the authentication stream, we have to change the stream rule we created before. It will look like this:

![image](https://user-images.githubusercontent.com/70721251/164285863-11b75c8e-fe22-44a6-b7af-9a6ad48ef856.png)

Logs will look similar to this now:

![image](https://user-images.githubusercontent.com/70721251/164286076-c6a18301-48b4-4266-8070-efbf8a0c3165.png)

### Logging edge01 and fw-mgmt
Now, we need to log the authorization events on edge01 and fw-mgmt. To make this work, these changes were run on both machines:

```
set system syslog host 172.16.200.10
set system syslog host 172.16.200.10 facility auth level all
set system syslog host 172.16.200.10 facility authpriv level all
set system syslog host 172.16.200.10 facility kern level debug
set system syslog host 172.16.200.10 format octet-counted
set system syslog host 172.16.200.10 port 1514
```

edge01 already has some of these configurations, but fw-mgmt does not. Make sure the configuration looks the same for both. 

![image](https://user-images.githubusercontent.com/70721251/164286938-edee53e6-da02-4f72-8416-4791b4710762.png)

Once this is done, try invalid logins on both firewalls

![image](https://user-images.githubusercontent.com/70721251/164286780-0f42ef60-fc94-455f-a64b-2c8c4ac5ddf2.png)

Then, do the same for dhcp and jump. When I was working on this, I wasn't getting logs from dhcp. Rebooting the machine made it work. 

![image](https://user-images.githubusercontent.com/70721251/164287047-31df5637-9861-4606-8743-840cc09039c2.png)

## Adding an extractor with a grok pattern 
### Failed logins
A failed login was created. The ID from the log and the source index will be copied soon.

Navigate to System/Inputs, and scroll down to `syslog-udp`. Choose the option `Manage extractors`.

Under "Add extractor", select "Get started". Select "Message ID". The values from before were copied and pasted into their respective fields. Then, the message was loaded. 

Next to the `message` field, the `Grok Pattern` was selected from the drop down menu. 

Scroll down more, and then set the following for the pattern. 
```
 invalid user\s*%{USERNAME:sshd_invalid_user}? from %{IP:sshd_client_ip}
```

Set the condition to `Only attempt extraction if field matches regular expression`. Field contains string will be set to `Failed password for invalid user`. The extractor title will be set to `SSHD_INVAL_USER`

![image](https://user-images.githubusercontent.com/70721251/164289351-c8d87e0a-bf04-45d6-a015-063b9e89cc3c.png)

![image](https://user-images.githubusercontent.com/70721251/164289534-f128e35d-39e0-449d-a0e9-ce90d5f36998.png)

Now, the logs will look like so

![image](https://user-images.githubusercontent.com/70721251/164289668-f3dbe19e-e360-4308-b628-11b927734f7d.png)

### Successful logins
These changes had to be made to the stream rules

![image](https://user-images.githubusercontent.com/70721251/164289990-0269494c-0cd5-490c-a616-6b0ea42fe7dd.png)

After that, a successful login was made. 

![image](https://user-images.githubusercontent.com/70721251/164290487-13a0aa2f-e0bb-47f9-9cbd-e81f9c7a27de.png)

Then, ID and index were copied and put into a new `syslog-udp` extractor config. Like last time, in the `message` field, `grok pattern` was selected.

The pattern was set to this:
```
 invalid user\s*%{USERNAME:sshd_invalid_user}? from %{IP:sshd_client_ip}
```

The extractor will look like the following:

![image](https://user-images.githubusercontent.com/70721251/164290931-e8dcf8ea-a5fd-4c82-88a6-f3bca3895e26.png)

![image](https://user-images.githubusercontent.com/70721251/164290987-d56905c3-1290-4aff-9d3b-1e90f0d5e5c3.png)

After it is configured, the extractor will look like this:

![image](https://user-images.githubusercontent.com/70721251/164291495-229f600b-4d20-4e91-b821-b444516013a0.png)

Now, when a successful SSH login happens, the log will look like this:
![image](https://user-images.githubusercontent.com/70721251/164291768-fd1284fd-4295-4767-aca5-72d805abf647.png)
