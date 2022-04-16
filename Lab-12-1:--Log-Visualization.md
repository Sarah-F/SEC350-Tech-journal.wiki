# Lab 12-1:  Log Visualization
## Authentication Index and Stream
* Create an Authentication Index
* Create an Authentication Stream that uses the Authentication index set similar to the screenshot below.
```
* go to https://172.16.200.10:9000
* click the three lines in the top right hand corner
* click system
* click indicies
* click the x to get out of the drop down menu
* create new index, change the following settings
-Title:  authentication
-Descripition: linux and vyos authentication events
-Index prefix: auth
-save
* click the three lines in the top right hand corner
* click streams
* click the x to get out of the drop down menu
* click create stream, change/add the following settings
--Title: authentication stream
--Description: linux and vyos authentication events
--Index Set: authentification
--click box that says 'remove mathches from 'All messages' stream' (add blue check mark)
-save
-scroll down to the newly created authentication, click manage rules, click add stream rule, change/add the following settings
--Field: tag
--Type: match regular expression
--Value: zeek_*
-save
-click start stream
```

Deliverable 1.  Create and then find an event you want to redirect to your new index.  Provide a screenshot similar to the one below that shows an invalid ssh login to nginx using a non existent user and the associated event as received by graylog.
* on mgmt
```
* Putty into nginx
* login using user 'baduser'
* in mgmt, open chrome
* go to https://172.16.200.10:9000
* in the search bar next to the green magnifying glass type in baduser to narrow search results
* take a screenshot of the logs and the failed ssh/putty
```
* Create an authentication stream rule that captures failed ssh authentication events from vyos and linux systems.  You can begin by using the ID from the event you found and the "Test against Stream" Button like so.
* on mgmt
```
* continuing on from where you left off at deliverable 2
* click on the first log that says 'failed password for invalid user'
* in the line with the envelope, click the 'Test Against Streams" dropdown menu, select authentication stream

```

