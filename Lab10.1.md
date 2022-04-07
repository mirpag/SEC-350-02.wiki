# The Enterprise CA

💡Dealing with CA's is not an uncommon activity for Networking, Cyber Security and System Administration professionals.  You've been given a new Rocky Linux system called ca.
Your job is to install a certificate authority on this system so that certificates can be signed and issued to nginx and https services can be migrated to tls.

ca
* This system goes on MGMT with the IP address of 172.16.200.12/28
* This system should be called ca-yourname
* put it in DNS
* You should only be able to access this system from mgmt01 using ssh, this will require host firewall changes on ca (not fw-mgmt) to include rich firewall rules that restrict by source address and destination port/protocol.

## ca firewall rules
For these firewall rules, we are going to utilize `firewalld` and "rich rules"

### Basic usage
Enable the firewall :
```
systemctl enable --now firewalld
```

The `--now` flag starts the service as soon as its enabled, and let's you skip the `systemctl start firewalld` step.

Check the status:
```
systemctl status firewalld
```

Stop the firewall:
```
systemctl stop firewalld
```

Hard restart:
```
systemctl restart firewalld
```

After every permanent change to your firewall, you'll need to reload it to see the changes. You can give the firewall configurations a "soft restart" with:
```
firewall-cmd --reload
```

See configs and settings all at once:
```
firewall-cmd --list-all
```

Removing a service:
```
firewall-cmd --zone=public --remove-service=ssh
```

### "Rich Rule"
We will need to remove ssh so we are only allowing that through our "rich rule"

Our "rich rule" is configured like the following:
```
firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="172.16.200.11/28" service name="ssh" accept'
```

This allows only mgmt to be able to ssh into the ca machine.

Once this is all done, make sure to rule `firewall-cmd --reload`

![image](https://user-images.githubusercontent.com/70721251/162096979-b62506f4-8090-4185-bb41-f7a3a42f2d27.png)

## Creating a linux certificate authority

### Step 1 - Installing Easy-RSA
```
sudo dnf install epel-release
sudo dnf install openvpn
sudo dnf install easy-rsa
```

### Step 2 — Preparing a Public Key Infrastructure Directory
```
sudo mkdir /etc/easy-rsa
sudo cp -air /usr/share/easy-rsa/3/* /etc/easy/rsa
sudo ./easyrsa init-pki
```

Step 4 - Build the CA
```
sudo ./easyrsa --req-c="US" --req-st="Vermont" --req-city="Burlington" --req-org="Champlain College" --req-email="admin@sec350.net" --req-ou="SEC350" build-ca
```

*Note: for the Common Name, put SEC350-miranda-CA*

## Generate the Certificate request on nginx
Now, we need to generate a certificate request on the nginx server. First we need to make sure nginx has outside connectivity to download the easy-rsa packages

### Step 1 - Update edge01
![image](https://user-images.githubusercontent.com/70721251/162097615-a1243d87-6361-47df-bab1-12420849fdfa.png)

### Step 2 - install easy-rsa
```
sudo apt install easy-rsa
```

### Step 3 - Directory setup and initialization 
sudo mkdir /etc/easy-rsa
sudo cp -air /usr/share/easy-rsa/* /etc/easy-rsa/
sudo ./easyrsa init-pki

### Step 4 - Generate certificate request
```
sudo ./easyrsa gen-req nginx01-miranda nopass
```

*Note: for the Common Name, put nginx01-miranda*

## Signing certificate requests
To sign the certificate from nginx, the csr needs to be moved to the certificate authority. Copy and paste via putty terminals to do so. 

The csr needs to be place under the `pki/reqs` directory.

To sign the request, use the following command:
```
sudo ./easyrsa sign-req server nginx01-miranda
```

Move this certificate back to the nginx server. It should be in the `pki/private directory`

## Configuring nginx to use ssl/tls
```
sudo mkdir /etc/nginx/ssl
sudo cp /etc/easy-rsa/pki/private/nginx01-miranda.key /etc/nginx/ssl
sudo cp /etc/easy-rsa/pki/private/nginx01-miranda.crt /etc/nginx/ssl
```

Edit `/etc/nginx/sites-available/default` to look like so:

![image](https://user-images.githubusercontent.com/70721251/162098408-80f54032-ed0f-4674-83b6-4e4c1121da09.png)

Restart to apply the changes
```
sudo systemctl restart nginx
```

## Add CA cert to Trusted Root Authorities on Windows
Now, we are able to go to nginx01-miranda via https, but our certificate isn't trusted by the computer. 

### Step 1 - getting the crt on mgmt
Copy the CA certificate from the ca-miranda connection in putty, and paste this in a document in mgmt. 

![image](https://user-images.githubusercontent.com/70721251/162098665-6a720fda-c541-4e46-ab14-f56e58ea0c91.png)

After pasting, select "Save as", save with a .crt extension, and save with the all files selection in the save as window. 

The certification icon should pop up. 

### Step 2- mmc.
Using the search bar in mgmt, search `mmc.` and run as an admin. 

Click the `file` tab, and Select `Add/Remove Snap-in`

In this pop-up, select "Certificates", Click "Add", and click "OK".

![image](https://user-images.githubusercontent.com/70721251/162098978-17cddbc4-6a1d-4af2-bcab-bd0dc7968dab.png)

A new window will pop up. Select "Computer Account", and keep the other settings as default. 

![image](https://user-images.githubusercontent.com/70721251/162099018-826a06f5-d02a-4342-ac1b-e4b8157cbe7e.png)

Now, open up the following folders
![image](https://user-images.githubusercontent.com/70721251/162099080-68a96009-3927-4e09-ab04-3d7d9c80b46e.png)

Right click on "Certificates", and click "Import". The Certificate import wizard will be brought up. 

Ensure that "local machine" is selected. Click "Next", and select your ca.crt file. 

Near the end, the wizard should look like this

![image](https://user-images.githubusercontent.com/70721251/162099230-ddbe52e4-9fe0-4145-8366-c637807171e6.png)

The certificate will now be with the other Trusted Root Authorities. Make sure to save this. 

Now, you should be able to browse to nginx01-miranda on mgmt. **If the certificate is OK, but the lock is not showing, clear your browser history**

![image](https://user-images.githubusercontent.com/70721251/162099382-afc80321-4720-421e-a857-55f9b54fd2f3.png)

## References
https://docs.rockylinux.org/guides/security/firewalld-beginners/
https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-centos-8