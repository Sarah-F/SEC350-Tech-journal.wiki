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

## Deliverable 1.  Create and then find an event you want to redirect to your new index.  Provide a screenshot similar to the one below that shows an invalid ssh login to nginx using a non existent user and the associated event as received by graylog.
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
* continuing on from where you left off at deliverable 1
* click on the first log that says 'failed password for invalid user'
* in the line with the envelope, click the 'Test Against Streams" dropdown menu, select authentication
-Change the following settings
--facilitty_num =4
--level =6
--Manage stream rules = a message must match all of the following rules
-I'm done
*Go back to main graylog page
```

## Deliverable 2.  Start the stream and repeat the ssh test on nginx:
* try an invalid user (1)
* try a valid user with an incorrect password (2)
* * Provide a screenshot showing a search of the stream events, your failed login attempt as a valid user and the failed login attempt as a valid user similar to the one below
* on mgmt
```
* Putty into nginx
* login using user 'baduser1'
* login using user 'sarah' but fail password
* in mgmt, open chrome
* go to https://172.16.200.10:9000
* Go back to main graylog page
* in the search bar next to the green magnifying glass type in failed password to narrow search results
```
* 💡Note that the errors for a valid and invalid user are slightly different.

## Deliverable 3.  Attempt to login locally via the nginx vmware console.  The associated log will not show up in the new data stream but it should show up in the default stream and index.  Figure out how to adjust your ruleset so that login failure events are shown for both local and remote logins.  Note the common fields in local and ssh events and adjust/simplify the ruleset accordingly. Provide a screenshot similar to the one below that shows the stream and the local login failure (1) and the ssh login failure(2).
```
* on ngix
* do a failed log in
* in mgmt, open chrome
* go to https://172.16.200.10:9000
* Go back to main graylog page
* click the three lines in the top right hand corner
* click streams
* scroll down, click on the authentication stream

```
