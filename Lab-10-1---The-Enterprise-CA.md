# The Enterprise CA

* 💡Dealing with CA's is not an uncommon activity for Networking, Cyber Security and System Administration professionals.  You've been given a new Rocky Linux system called ca. Your job is to install a certificate authority on this system so that certificates can be signed and issued to nginx and https services can be migrated to tls.

## ca
* on ca-sec350 box
* * change network adapter 1 to mgmt
```
# This system goes on MGMT with the IP address of 172.16.200.12/28
nmtui
* select edit a connection
* select ens192
* change ipv4 setting from automatic to manual
* click show
* Address = 172.16.200.12/28
* Gateway and DNS = 172.16.200.2

# This system should be called ca-yourname, Set hostname:
hostnamectl set-hostname ca-sarah

# Create a sudo user
adduser sarah
passwd sarah
usermod -aG wheel sarah
```
link to get rid of $ where user and hostname should be https://askubuntu.com/questions/388440/why-is-there-no-name-showing-at-the-command-line

* go to mgmt 
* to put ca on in DNS, create a and ptr records
```
* Go to server manager, go to the DNS section, right click on MGMT01-SARAH, select DNS manager, To add A records, select sarah.local on Forward Lookup Zones,  right. click, select new A record, select add accompanying PTR record
* * ca: Name: ca-sarah, IP Addr: 172.16.200.12
```

* You should only be able to access this system from mgmt01 using ssh, this will require host firewall changes on ca (not fw-mgmt) to include rich firewall rules that restrict by source address and destination port/protocol.
* ca firewall rules
* on the ca box
```
* Firewalld
systemctl enable --now firewalld
systemctl start firewalld
systemctl status firewalld
systemctl stop firewalld
systemctl restart firewalld
firewall-cmd --reload
firewall-cmd --list-all
firewall-cmd --zone=public --remove-service=ssh
firewall-cmd --list-all
systemctl restart firewalld

* Rich rule
firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="172.16.200.11/28" service name="ssh" accept'
firewall-cmd --reload
```

## Deliverable 1.  Provide a screenshot of ca's host based firewall configuration.
* on ca-sec350 box
```
firewall-cmd --list-all
```

# linux certificate authority
https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-centos-8
* on ca-sec350 box
```
#Step 1 — Install Easy-RSA
sudo dnf install epel-release
sudo dnf install easy-rsa
#Step 2 — Preparing a Public Key Infrastructure Directory
mkdir ~/easy-rsa
ln -s /usr/share/easy-rsa/3/* ~/easy-rsa/
chmod 700 /home/sarah/easy-rsa
cd ~/easy-rsa
./easyrsa init-pki
#Step 3 — Creating a Certificate Authority
sudo dnf install nano
cd ~/easy-rsa
nano vars
    ~/easy-rsa/vars
    set_var EASYRSA_REQ_COUNTRY "US"
    set_var EASYRSA_REQ_PROVINCE "Vermont"
    set_var EASYRSA_REQ_CITY "Burlington"
    set_var EASYRSA_REQ_ORG "Champlain College"
    set_var EASYRSA_REQ_EMAIL "admin@sec350.net"
    set_var EASYRSA_REQ_OU "SEC350"
^x,y
./easyrsa build-ca
Step 4 — Distributing your Certificate Authority’s Public Certificate
cat /easy-rsa/pki/ca.crt (i had to cd easy-rsa, cd pki, cat ca.crt) 

* go to nginx01
nano /tmp/ca.crt
* go to ca box
scp ca.crt sarah@172.16.50.5:/tmp/ca.crt
(if this doesn't work, ssh into ca from mgmt01 copy the ca.cert from ca to the nano file on nginx)

* on nginx
sudo cp /tmp/ca.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates
```

## nginx
* https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-centos-8
* create a key and certificate signing request on nginx
* transfer the csr from nginx to ca
* sign the nginx certificate
* return the signed certificate to nginx
* configure nginx for ssl
* on mgmt, make sure your ca's public certificate is trusted.
* make sure that nginx's "Common name" matches the the name in DNS
* * on nginx
```
## Creating and Signing a Practice Certificate Request
sudo openssl genrsa -out nginx.key
sudo openssl req -new -key nginx.key -out nginx.req
    COUNTRY    "US"
    PROVINCE   "Vermont"
    CITY       "Burlington"
    ORG        "Champlain College"
    OU         "SEC350"
    COMMON NAME"nginx01-sarah"
    EMAIL      "admin@sec350.net"
openssl req -in nginx.req -noout -subject
scp nginx.req sarah@172.16.200.12:/tmp/nginx.req
   (if this doesn't work, go to mgmt01, ssh/putty into nginx from mgmt01, 
   ```cat nginx.req```, copy the nginx.req cert from nginx, ssh/putty to the ca 
   box, ```nano /tmp/ca.crt```, paste cert on ca, x,y)
* go back to ca box
#Signing a CSR
cd ~/easy-rsa
./easyrsa import-req /home/sarah/nginx.req nginx
./easyrsa sign-req server nginx
scp pki/issued/nginx.crt sarah@172.16.50.5:
(if this doesn't work, go to mgmt01, open powershell, ssh into ca from mgmt01,
```
cd easy-rsa/pki/issued
cat nginx.crt
-copy the nginx.crt from ca
-paste it in notepad, copy from notepad
-putty into nginx (172.16.50.5)
sudo vi nginx.crt 
-paste crt
esc, :wq
``` 
   
```
## Configuring nginx to use ssl/tls
```
sudo mkdir /etc/nginx/ssl
sudo cp /nginx.key /etc/nginx/ssl
sudo cp /nginx.crt /etc/nginx/ssl
sudo nano /etc/nginx/sites-available/default
#Uncomment the lines that say
    -listen 443 ssl default_server;
    -listen [::]:443 ssl default_server;
#Under that add the following two lines
    ssl_certificate /etc/nginx/ssl/nginx.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx.key;
^x,y
sudo systemctl start nginx
sudo systemctl status nginx
sudo systemctl reload nginx
```
## Add CA cert to Trusted Root Authorities on Windows
### Step 1 - getting the crt on mgmt
* on mgmt
```
-putty into ca box
ca /easy-rsa/pki
ls
cat ca.crt
-copy the contents and paste it into a notepad file, save the file as ca.crt
right click on the ca.crt, select local,,,, place all certificates in the following store, browse, trusted root certification authoritues, next, certification store selected by user
```

Deliverable 2.  Provide a screenshot that shows a chrome browser on mgmt01 accessing nginx over https.  The lock logo should appear (it won't be green) and the certificate should be "ok"
* Go to mgmt01, open chrome, type ```https://nginx01-sarah``` into search bar