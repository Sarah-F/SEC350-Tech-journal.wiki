# Lab 2.1 - Syslog Organization on log01 -- new page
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
#ssh-copy-id sarah@10.0.17.17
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
#Uncomment 4 lines: 2 under Provides UDP syslog reception and 2 under UDP syslog reception
cd /etc/rsyslog.d/
wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
cat 03-sec350.conf
```

*Restart rsyslog and test
* still on log01

```
systemctl restart rsyslog
cd /var/log
mkdir remote-syslog
cd
cd /etc/rsyslog.d/
ls -lR --color /var/log/remote-syslog/
cat /var/log/remote-syslog/web01-sarah/2022.01.22.SEC350.log
```

#can't cat, troubleshooting

```
sudo getenforce
sudo setenforce 0
sudo service rsyslog restart
pwd
cd /var/log/remote-syslog
```