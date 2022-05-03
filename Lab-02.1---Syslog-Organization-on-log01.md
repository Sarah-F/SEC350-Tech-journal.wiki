# Lab 2.1 - Syslog Organization on log01
## vyos prep
* Change your vyos default password, do this BEFORE turning on SSH!
  * Go to fw01 vm and type the following

```
configure
set system login user vyos authentication plaintext-password password
commit
save
exit
```

* Enable SSH on the SEC350 WAN Interface of vyos. (my ssh was already enabled)

```
configure
set service ssh
commit
save
exit
```

* Create an SSH Keypair on rw01
  * https://phoenixnap.com/kb/generate-setup-ssh-key-ubuntu
  * Go to rw01 vm and type the following
    * Step 1- Generate the SSH Key Pair

```
mkdir –p $HOME/.ssh
chmod 0700 $HOME/.ssh
ssh-keygen
/home/sarah/.ssh/id_rsa 
#(passphrase=password)
```

Step 2- Copy Public Key to the Ubuntu Server

```
#ip a
#ssh-copy-id sarah@10.0.17.117
```

Step 3- Log in to the Remote Server
To log in to a remote server, input the command: 

```
ssh sarah@172.16.50.3
exit 
```

Step 4- Disable Password Authentication

```
sudo nano /etc/ssh/sshd_config
```

Search the file and find the PasswordAuthentication option.
Edit the file and change the value to no.

```
sudo systemctl restart ssh
```

on fw01 

```
set service ssh listen-address 10.0.17.117
commit
```

on rw01, to copy public key on vyos/fw01
use vyos user

```
ssh vyos@10.0.17.117
exit
cd .ssh
scp id_rsa.pub vyos@10.0.17.117:/config/auth
```

* Add a named administrative user that can login from fw01 via SSH Key
  *On fw01 

```
configure
set system login user sarah authentication plaintext-password password
commit
save
```

## log01: Log Organization
* Custom rsyslog drop in file
Open log01

```
sudo -i
nano /etc/rsyslog.conf
#Uncomment 4 lines: 2 under Provides UDP syslog reception and 2 under Provides TCP syslog reception
cd /etc/rsyslog.d/
wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
cat 03-sec350.conf
```

*Restart rsyslog and test
on log01
```
systemctl restart rsyslog
```

on web01
```
logger -t SEC350 Testing web01->log01 cystom rsyslog configuration
```

on log01 (change 2022.01.28 to whatever date you did the logger)
```
ls -lR --color /var/log/remote-syslog/
cat /var/log/remote-syslog/web01-sarah/2022.01.28.SEC350.log
```

Deliverable 2.  Provide a screenshot that shows steps 3 and 4 from above.

##web01: Logging Authorization Events
go to web01
```
sudo nano /etc/rsyslog.d/sec350.conf
#add the following code...
authpriv.* @172.16.50.5
^X
Y
```

* rw01->ssh->web01
go to rw01
```
ssh sarah@172.16.50.3
exit
ssh sarah@172.16.50.3
#put the wrong password
```
Deliverable 3.  Take a screenshot showing the failed login from your rw01 linux system.

on web01
```
sudo systemctl restart rsyslog
```
on log01
```
systemctl restart rsyslog
cd
cd /var/log/remote-syslog/web01-sarah
cat /var/log/remote-syslog/web01-sarah/#sshd*.log
#asterisks replace dates/ the 200.01.28 part
```

## fw01: Logging Authorization Events
on vyos, go back to fw01
```
configure
set system syslog host 172.16.50.5 facility authpriv level info
commit
save
exit
exit
```
log back into fw01 but make a mistake during logging in
then On log01, install the "tree package" using yum.
on log01
```
cd
yum install tree -y
tree /var/log/remote-syslog/
```