API of HTTP requests between Client & Server
 
### USER (system) 
***
### EVENTS (system)
***
### INTEREST (system)
***
### APPS (system)
***
### WALLET (system)
***
### COMMENTS (app level)
***
### QA (app) 

```javascript
 qa_object = {
title:"what is ... ?", 
text:"question details", 
interest:"programming", 
creator:"user0", 
voters:["user1", "user2"], 
time:"timestamp", comments:[{},{}], id}
```

* **qa_create**                 | (text interest title)  >>> qaid|false
* **qa_get**                    | (qaid)  >>> qa_object
* **qa_edit**                   | (qaid text interest title )  >>> true|false
* **qa_upvote**                 | (qaid)  >>> true|false
* **qa_list**                   | (offset size interest)  >>> [qa_object, qa_object]

***
### VOTING (app) 
***
### TRIBES (app) 
***
### NEWS (app)
***
### PEOPLE (app) 
***
### HOWTO(app) 



