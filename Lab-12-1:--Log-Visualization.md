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