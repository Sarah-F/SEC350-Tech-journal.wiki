why does my ubuntu command line only show a $ and not my hostname


link to get rid of $ where user and hostname should be https://askubuntu.com/questions/388440/why-is-there-no-name-showing-at-the-command-line
```
getent passwd username
chsh -s /bin/bash
```