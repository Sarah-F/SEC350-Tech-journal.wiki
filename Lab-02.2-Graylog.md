# Lab 2.2 - Graylog
On log01

## Installation 
https://docs.graylog.org/docs/centos 

### Install Java
```
sudo yum install java-11-openjdk-headless.x86_64
```

### Install Mongodb (you can do all this on rw01, ssh into log01, and open instructions on chrome and copy paste)
```
sudo nano /etc/yum.repos.d/mongodb-org.repo
# in shell type
[mongodb-org-4.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc
^X
Y
sudo yum install mongodb-org
sudo systemctl daemon-reload
sudo systemctl enable mongod.service
sudo systemctl start mongod.service
sudo systemctl --type=service --state=active | grep mongod
```

### Install Elasticsearch
```
sudo rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
sudo nano /etc/yum.repos.d/elasticsearch.repo
# in shell type
[elasticsearch-7.x]
name=Elasticsearch repository for 7.x packages
baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
^X
Y
sudo yum install elasticsearch-oss
sudo nano /etc/elasticsearch/elasticsearch.yml
^X
Y
sudo tee -a /etc/elasticsearch/elasticsearch.yml > /dev/null <<EOT
cluster.name: graylog
action.auto_create_index: false
EOT
sudo systemctl daemon-reload
sudo systemctl enable elasticsearch.service
sudo systemctl restart elasticsearch.service
sudo systemctl --type=service --state=active | grep elasticsearch
```

### Install Graylog
```
sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm
sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins
nano /etc/graylog/server/server.conf
#go to the line that says http_bind_address=127.0.0.1:9000, under that type
http_bind_address=172.16.50.5:9000
^x
y
```
Go to rw01
```
pwgen -N 1 -s 96
#highlight, click edit and copy
ssh 172.16.50.5
nano /etc/graylog/server/server.conf
#find the line that says password secret and paste the password from the pwgen command
^x
echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1
#type in a password and it will give you a hashed version
nano /etc/graylog/server/server.conf
#find the line that says root_password_sha2 and put space after = sign and paste the password from the echo command
^x
```
go back to log01

```
sudo firewall-cmd --zone=public --add-port=9000/tcp --permanent
sudo firewall-cmd --reload
sudo systemctl daemon-reload
sudo systemctl enable graylog-server.service
sudo systemctl start graylog-server.service
sudo systemctl --type=service --state=active | grep graylog
```

### SELinux Info
```
sudo yum install policycoreutils-python
sudo setsebool -P httpd_can_network_connect 1
sudo semanage port -a -t http_port_t -p tcp 9000
sudo semanage port -a -t http_port_t -p tcp 9200
sudo semanage port -a -t mongod_port_t -p tcp 27017
```

### Open webpage on rw01
go to rw01
open chrome
enter 172.168.50.5:9000
login user=admin, pass=password


## Graylog as a Syslog Server
* Go to rw01
* On the 172.16.50.5 webpage
* Go to the menu on the top right hand corner, click system, click inputs or go to the webbrowser and type 172.16.50.5:9000/system/inputs
* Go to drop down menu for select inputs
* Select syslog-udp
* select launch input
* -- = stuff that remained the same
* Title: syslog-udp
* --Allow override date: true
* --bind address: 0.0.0.0
* --expand structured data: false
* --number worker threads: 2
* --override source: <empty>
* Port: 1541
* --recv buffer size: 262144
* Store full message: true
* save

go to log01
```
sudo firewall-cmd --zone=public --add-port=1514/udp --permanent
sudo firewall-cmd --reload
```

## Changing the Ports on the syslog clients to point to graylog
go to web01
```
sudo nano /etc/rsyslog.d/sec350.conf
#add :1514 to the end of both lines
^x
y
cat /etc/rsyslog.d/sec350.conf
```

go to web01
```
systemctl restart rsyslog
```

## Repeat initial logger test
go to rw01
try to ssh into web01, use the wrong password
```
ssh sarah@172.16.50.3
```

After failing to ssh, scroll to syslog-udp, click show received messages