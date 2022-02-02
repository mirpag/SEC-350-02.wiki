# Lab 2.2 Graylog

These instructions were used to install graylog and its dependencies on log01:  [https://docs.graylog.org/docs/centos](https://docs.graylog.org/docs/centos)

## Setup
```
sudo yum install java-11-openjdk-headless.x86_64
sudo yum install epel-release
sudo yum install pwgen
```

## Mongodb
Add the repository file `/etc/yum.repos.d/mongodb-org.repo` with the following contents:
```
[mongodb-org-4.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc
```

Install the latest version of mongodb and then enable and start the service
```
sudo yum install mongodb-org
sudo systemctl daemon-reload
sudo systemctl enable mongod.service
sudo systemctl start mongod.service
sudo systemctl --type=service --state=active | grep mongod
```

## Elasticsearch
Install the Elastic GPG key

`rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch`

Add the repository file `/etc/yum.repos.d/elasticsearch.repo` with the following contents:
```
[elasticsearch-7.x]
name=Elasticsearch repository for 7.x packages
baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
```

Modify the Elasticsearch configuration file
```
sudo tee -a /etc/elasticsearch/elasticsearch.yml > /dev/null <<EOT
cluster.name: graylog
action.auto_create_index: false
EOT
```

Start Elasticsearch
```
sudo systemctl daemon-reload
sudo systemctl enable elasticsearch.service
sudo systemctl restart elasticsearch.service
sudo systemctl --type=service --state=active | grep elasticsearch
```

## Graylog
Install Graylog
```
sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm
sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins
```

## Edit the config file
Read the instructions within the configurations file and edit as needed, located at `/etc/graylog/server/server.conf`. Additionally add `password_secret` and `root_password_sha2` as these are mandatory and Graylog will not start without them.

To create your root_password_sha2 run the following command:
`echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1`

To create your password_secret use `pwgen`

Copy both of these passwords to the config file!!! It will not work without them.

In addition to this, set `http_bind_address` to IP of the machine you can connect to

## Configuring the web interface
Install apache
`sudo yum install httpd`

In the /var/www/index.html file, add the following configuration:
```
<VirtualHost *:80>
    ServerName graylog.example.org
    ProxyRequests Off
    <Proxy *>
        Order deny,allow
        Allow from all
    </Proxy>

    <Location />
        RequestHeader set X-Graylog-Server-URL "http://graylog.example.org/"
        ProxyPass http://127.0.0.1:9000/
        ProxyPassReverse http://127.0.0.1:9000/
    </Location>

</VirtualHost>
```

## Enable Graylog during os startup
```
sudo systemctl daemon-reload
sudo systemctl enable graylog-server.service
sudo systemctl start graylog-server.service
sudo systemctl --type=service --state=active | grep graylog
```

# Notes & Difficulties:
1. Use java-11-openjdk-headless
1. http_bind_address=172.16.50.5:9000 (we will change this when we relocate log01)
1. Don't forget to add a firewall rule for 9000/tcp
1. Remember to reload rsyslog and firewall-cmd!
