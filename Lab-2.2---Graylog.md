# Lab 2.2 - Graylog
On log01

install graylog 
https://docs.graylog.org/docs/centos 
```
sudo yum install java-11-openjdk-headless.x86_64
sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm
sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins
nano /etc/graylog/server/server.conf
#find the line that says password_secret = 
#add a password (password) at the end of the line)
echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1
sudo firewall-cmd --zone=public --add-port=9000/tcp --permanent
sudo firewall-cmd --reload
http_bind_address=172.16.50.5:9000
sudo systemctl daemon-reload
sudo systemctl enable graylog-server.service
sudo systemctl start graylog-server.service
sudo systemctl --type=service --state=active | grep graylog

```

go to rw01
open chrome
enter 172.168.50.5:9000/gettingstarted