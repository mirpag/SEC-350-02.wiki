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

## Creating a linux certificate authority

### Step 1 - Installing Easy-RSA
```
sudo dnf install epel-release
sudo dnf install easy-rsa
```

### Step 2 — Preparing a Public Key Infrastructure Directory
```
mkdir ~/easy-rsa
ln -s /usr/share/easy-rsa/3/* ~/easy-rsa/
chmod 700 /home/miranda-adm/easy-rsa
cd ~/easy-rsa
./easyrsa init-pki
```

## References
https://docs.rockylinux.org/guides/security/firewalld-beginners/
https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-centos-8