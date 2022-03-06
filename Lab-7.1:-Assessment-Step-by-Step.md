# on jump box
```
wget https://github.com/Sarah-F/SEC350-Tech-journal/wiki/jumpSetup.bash
sudo chmod +x jumpSetup.bash
```
* Create a named admin user
```
sudo adduser sarah-adm
sudo usermod -aG sudo sarah-adm
sudo usermod -aG adm sarah-adm
```

