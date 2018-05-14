API of HTTP requests between Client & Server
 
### USER (system) 
***
### EVENTS (system)
***
### INTEREST (system)
***
### APPS (system) - all user apps on platform


```javascript
app_object = {
name_en:"some app", 
id:"appid", 
description:"app description", 
users:["user1", "user2"]
}
```

* **app_add** (internal call)    | (name_en description)  >>> true|false
* **app_get**                    | (id)  >>> app_object 
* **app_getall**                | ()  >>> [app_object1, app_object2 ...]
* **app_edit** (internal call)          | (name_en description id)  >>> true|false

***
### WALLET (system)
***
### COMMENTS (app level)


```javascript
comment_object = {
object_type:"type_of_object", // can be question|post|voting etc
object_id:"someid", // id_of_object_where_comment_atached_to
text:"comment text", 
creator:"comment_creatoruser_id", 
time:"timestamp", 
id:"comment_object_id", 
voters:["user1", "user2"]
}
```

* **comment_add**    | (text object_id object_type creator)  >>> comment_object_id // add one comment
* **comment_edit**                    | (comment_object_id text)  >>>  true|false // edit one comment
* **comment_get**                | (object_id object_type )  >>> [comment_object1 , comment_object2 ...] //get all comments to an object
* **comment_upvote**           | (comment_object_id)  >>> true|false


***
### QA (app) - question & answers app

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



