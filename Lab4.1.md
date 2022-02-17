# Lab 4.1 RIP to the Rescue
💡Creating a NAT source Rule worked very well for LAN and DMZ connectivity to the WAN.  We will find however that implementing another Layer of NAT will reduce our own visibility into our network traffic requiring us to monitor NAT rules applied to outbound MGMT traffic so that we know the true source of the traffic as opposed to the masqueraded IP address.  On networks we own (LAN,DMZ,MGMT), it's a good idea to route between these using a distance vector protocol like RIP or OSPF.

On fw01, remove the static route to the Management Network.  Enable RIP on eth2(LAN) and advertise the DMZ Network
```
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
```

On fw-mgmt, Enable RIP on eth0(LAN) and advertise the MGMT network
```
set protocols rip interface eth0
set protocols rip network '172.26.200.0/28'
```

## What does NAT look like from the outside? 
Create an ad-hoc webserver rw01 using python3

![image](https://user-images.githubusercontent.com/70721251/154379293-89d0d8c9-1bfe-405f-a712-21bb3cd5c9fd.png)

Navigate to rw01:8000 from wks01

![image](https://user-images.githubusercontent.com/70721251/154379339-52c7f54f-ea97-434b-9f44-5b5faf55f72c.png)

The terminal on rw01 should now look like this

![image](https://user-images.githubusercontent.com/70721251/154379453-d7480f4e-d7cd-4662-83e9-c90b81eab94e.png)

## What does RIP look like on the inside?
On web01, remove the default test page configuration, add a simple index.html file.  On mgmt01, issue a curl to web01 and observe the followed access log on web01.  

`curl http://172.16.50.3`

logs should look similar to this

![image](https://user-images.githubusercontent.com/70721251/154379665-9d61a11e-c0d4-4a0c-8bb2-aa589a3b7afa.png)

## Tweaking NAT on fw01
Although we've eliminated NAT on fw-mgmt, Management systems will get to the WAN via the LAN (which does indeed traverses NAT).  We need to add another rule to handle the NAT source address of 172.16.200.0/28, It should look like this.

![image](https://user-images.githubusercontent.com/70721251/154379821-620ccfb9-bfd4-493b-9762-628b74a797dd.png)

```
set nat source rule 20 description "NAT FROM MGMT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 172.16.200.0/28
set nat source rule 20 translation address masquerade
commit
save
```

![image](https://user-images.githubusercontent.com/70721251/154379845-ac9cec2b-e831-4cb9-9acf-b71cf44d6dbc.png)


