# Lab 3.1 Standardizing on Time
## RW01

To see how time is not consistently recorded across systems
On rw01
```
date
logger -t test whattimeisit
sudo cat /var/log/syslog | grep whattimeisit
```

To fix the time consistency problem...
```
sudo nano /etc/rsyslog.conf
#comment out the line the says $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
^x
y
```

Deliverable 1.  Provide a screenshot similar to the one below that shows increased fidelity as well as timezone/offset information on rw01.
```
sudo cat /var/log/syslog | grep whattimeisit
```

To check if vyos is doing shit properly
On fw01
```
date
logger -t test whattimeisit2
tail /var/log/messages | grep whattimeisit2
```

## Apply change to web01 and log01
Deliverable 2.  Provide a screenshot similar to the one below that shows increased fidelity as well as timezone/offset information for web01.
Go to web01
```
sudo nano /etc/rsyslog.conf
^x, y
sudo systemctl restart rsyslog
logger -t test whattimeisit2
sudo cat /var/log/messages | grep whattimeisit2
```

Deliverable 3.  Provide a screenshot similar to the one below that shows increased fidelity as well as timezone/offset information for log01.
On log01
```
sudo systemctl restart rsyslog
logger -t test whattimeisit
sudo cat /var/log/messages | grep whattimeisit
```

## Send to Graylog
On web01 ensure you've added your drop in file that sends user.notice files to graylog (1).  Create a user.notice entry by using logger, add the current OS time to the message as shown in 2.   Double check that the entry was written to the local logs with time zone information.
Go to web01
```
cat /etc/rsyslog.d/sec350.conf
echo $(date)
logger -t datecheck msg: $(date)
sudo cat /var/log/messages | grep datecheck
```

Deliverable 4.  Find the entry in graylog and provide a screenshot similar to the one below.  Note that graylog is smart enough to convert the new time format to UTC, you can quickly check this by adding 5 hours to the current EST time.  Google also works.
Go to rw01
```
type datecheck in the search box
select 15 minutes on the clock drop down
you can also type in utc now on chrome in rw01
```