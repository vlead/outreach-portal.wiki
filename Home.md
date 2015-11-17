*Welcome to the Outreach Portal API wiki !* 


** REST APIs
- All API access is over HTTP and data is sent and received as JSON. 
- To use the API layer, your application will make an HTTP request and parse the response. 
- The response format is JSON.
- Your methods will be the standard HTTP methods like GET, PUT and POST.

- Appropriate *HTTP verbs* for each action are listed below:
|--------+----------------------------------------------|
| *Verb* | *Description*                                |
|--------+----------------------------------------------|
| GET    | Used for retrieving resources.               |
|--------+----------------------------------------------|
| PUT    | Used for replacing resources or collections. |
|--------+----------------------------------------------|
| POST   | Used for creating resources.                 |
|--------+----------------------------------------------|


*** Resources
Following is the list of current REST APIs provided by outreach portal:
#+BEGIN_SRC 
- /roles [GET, POST]
- /roles/<int:id> [GET, PUT, DELETE]
- /roles/<int:id>?fields=field1,field2 [GET]
- /roles?query_param1=val1&query_param2=val2&..query_paramn=valn [GET]
- /users [GET, POST]
- /users/<int:id> [GET, PUT, DELETE]
- /users/<int:id>?fields=field1,field2 [GET]
- /users?query_param1=val1&query_param2=val2&..query_paramn=valn [GET]
- /workshop_documents [GET, POST]
- /workshop_documents/<int:id> [GET, PUT, DELETE]
- /workshop_documents/<int:id>?fields=field1,field2 [GET]
- /workshop_documents?query_param1=val1&query_param2=val2&..query_paramn=valn [GET]
#+END_SRC

**** /roles
- Parameters
|--------+---------------------------------------------------------|
| *Name* | *Description*                                           |
|--------+---------------------------------------------------------|
| *id*   | Indicates the unique id of the role. *Example Value:* 2 |
|--------+---------------------------------------------------------|
| *name* | Specifies the name of role. *Example Value:*  Admin     |
|--------+---------------------------------------------------------|

- *GET* 
 + Example Request
  #+BEGIN_SRC
  /roles
  #+END_SRC

 + Example Result
  #+BEGIN_SRC
 [{"id": 1, "name": "admin"}, {"id": 2, "name": "OC"}, {"id": 3, "name": "NC"}]
  #+END_SRC

- *POST* 
 + Example Request
  #+BEGIN_SRC
 json =  {
    "name" : "Admin"
}
  #+END_SRC

 + Example Result

  #+BEGIN_SRC
{
  "id": 1, 
  "name": "Admin"
}
 #+END_SRC

**** /roles/<int:id>
- Parameters

|--------+---------------------------------------------------------|
| *Name* | *Description*                                           |
|--------+---------------------------------------------------------|
| *id*   | Indicates the unique id of the role. *Example Value:* 2 |
|--------+---------------------------------------------------------|
| *name* | Specifies the name of role. *Example Value:*  Admin     |
|--------+---------------------------------------------------------|

- *GET* - 
 + Example Request
  #+BEGIN_EXAMPLE
   /roles/1 
   #+END_EXAMPLE

 + Example Result
  #+BEGIN_SRC
 {
  "id": 1, 
  "name": "Admin"
 }
  #+END_SRC

- *PUT*
 + Example Request
   #+BEGIN_SRC
     name = {"name":"Outreach Coordinator"}
   #+END_SRC

 + Example Result
   #+BEGIN_SRC
 {
  "id": 1, 
  "name": "Outreach Coordinator"
 }
    #+END_SRC
- *DELETE*
 + Example Result
   #+BEGIN_SRC
{
  "id": "4", 
  "status": "success"
}
    #+END_SRC

**** /roles/<int:id>?fields=field1,field2 

- Parameters
|--------+--------------------------------------------|
| *Name* | *Description*                              |
|--------+--------------------------------------------|
| *name* | Returns the name of the role               |
|--------+--------------------------------------------|
| *id*   | Indicates a unique id assigned to the role |
|--------+--------------------------------------------|

- *GET* -
 + Example Request
   #+BEGIN_SRC
   /roles/2?fields=name,id
   #+END_SRC
 
 + Example Result
   #+BEGIN_SRC
{
  "id": 2, 
  "name": "OC"
}
   #+END_SRC

**** /roles?query_param1=val1&query_param2=val2&..query_paramn=valn
- Parameters
|--------+--------------------------------------------|
| *Name* | *Description*                              |
|--------+--------------------------------------------|
| *name* | Returns the name of the role               |
|--------+--------------------------------------------|
| *id*   | Indicates a unique id assigned to the role |
|--------+--------------------------------------------|

- *GET* -
 + Example Request
   #+BEGIN_SRC
   /roles?name=OC
   #+END_SRC
 
 + Example Result
   #+BEGIN_SRC
[{"id": 2, "name": "OC"}]
   #+END_SRC

**** /users
- Parameters
|---------+-----------------------------------------------------------------|
| *Name*  | *Description*                                                   |
|---------+-----------------------------------------------------------------|
| *id*    | Indicates the unique id of the user. *Example Value:* 2         |
|---------+-----------------------------------------------------------------|
| *name*  | Specifies the name of user. *Example Value:*  John              |
|---------+-----------------------------------------------------------------|
| *email* | Specifies the email of user. *Example Value:*  John@gmail.com   |
|---------+-----------------------------------------------------------------|
| *role*  | Indicates the role of the user. *Example Value:*  Admin, OC, NC |
|---------+-----------------------------------------------------------------|
- *GET* 
 + Example Request
  #+BEGIN_SRC
  /users
  #+END_SRC

 + Example Result
  #+BEGIN_SRC
 [{"name": "John", "last_active": "2015-11-17T09:31:29", "created":
 "2015-11-17T09:31:29", "email": "john@gmil.com", "role": {"id": 1, "name":
 "Admin"}, "id": 1}]
  #+END_SRC

- *POST* 
 + Example Request
  #+BEGIN_SRC
 json =  {
 "name" : "John",
 "email" : "john@gmail.com",
 "role" : { "id" : 1 }  
  }
  #+END_SRC
 + Example Result
  #+BEGIN_SRC
{
  "created": "2015-11-17T09:31:29", 
  "email": "john@gmil.com", 
  "id": 1, 
  "last_active": "2015-11-17T09:31:29", 
  "name": "John", 
  "role": {
    "id": 1, 
    "name": "Admin"
  }
}
 #+END_SRC
**** /users/<int:id>
- Parameters
|---------+-----------------------------------------------------------------|
| *Name*  | *Description*                                                   |
|---------+-----------------------------------------------------------------|
| *id*    | Indicates the unique id of the user. *Example Value:* 2         |
|---------+-----------------------------------------------------------------|
| *name*  | Specifies the name of user. *Example Value:*  John              |
|---------+-----------------------------------------------------------------|
| *email* | Specifies the email of user. *Example Value:*  John@gmail.com   |
|---------+-----------------------------------------------------------------|
| *role*  | Indicates the role of the user. *Example Value:*  Admin, OC, NC |
|---------+-----------------------------------------------------------------|

- *GET* - 
 + Example Request
  #+BEGIN_EXAMPLE
   /users/1 
   #+END_EXAMPLE

 + Example Result
  #+BEGIN_SRC
{
  "created": "2015-11-17T09:31:29", 
  "email": "john@gmil.com", 
  "id": 1, 
  "last_active": "2015-11-17T09:31:29", 
  "name": "John", 
  "role": {
    "id": 1, 
    "name": "Admin"
  }
}
  #+END_SRC

- *PUT*
 + Example Request
   #+BEGIN_SRC
     name = {"name":"jane"}
   #+END_SRC

 + Example Result
   #+BEGIN_SRC

  "created": "2015-11-17T09:31:29", 
  "email": "john@gmil.com", 
  "id": 1, 
  "last_active": "2015-11-17T09:31:29", 
  "name": "Jane", 
  "role": {
    "id": 1, 
    "name": "Admin"
  }
}
    #+END_SRC
- *DELETE*
 + Example Result
   #+BEGIN_SRC
{
  "id": "1", 
  "status": "success"
}
    #+END_SRC
**** /users/<int:id>?fields=field1,field2
- Parameters
|---------+-----------------------------------------------------------------|
| *Name*  | *Description*                                                   |
|---------+-----------------------------------------------------------------|
| *id*    | Indicates the unique id of the user. *Example Value:* 2         |
|---------+-----------------------------------------------------------------|
| *name*  | Specifies the name of user. *Example Value:*  John              |
|---------+-----------------------------------------------------------------|
| *email* | Specifies the email of user. *Example Value:*  John@gmail.com   |
|---------+-----------------------------------------------------------------|
| *role*  | Indicates the role of the user. *Example Value:*  Admin, OC, NC |
|---------+-----------------------------------------------------------------|
- *GET* -
 + Example Request
   #+BEGIN_SRC
   /users/4?fields=name,email
   #+END_SRC
 
 + Example Result
   #+BEGIN_SRC
{
  "created": "2015-11-17T09:41:20", 
  "email": "john@gmail.com", 
  "id": 4, 
  "last_active": "2015-11-17T09:41:20", 
  "name": "John", 
  "role": {
    "id": 1, 
    "name": "Admin"
  }
}
   #+END_SRC

**** /users?query_param1=val1&query_param2=val2&..query_paramn=valn
- Parameters
|---------+-----------------------------------------------------------------|
| *Name*  | *Description*                                                   |
|---------+-----------------------------------------------------------------|
| *id*    | Indicates the unique id of the user. *Example Value:* 2         |
|---------+-----------------------------------------------------------------|
| *name*  | Specifies the name of user. *Example Value:*  John              |
|---------+-----------------------------------------------------------------|
| *email* | Specifies the email of user. *Example Value:*  John@gmail.com   |
|---------+-----------------------------------------------------------------|
| *role*  | Indicates the role of the user. *Example Value:*  Admin, OC, NC |
|---------+-----------------------------------------------------------------|
- *GET* -
 + Example Request
   #+BEGIN_SRC
   /roles?name=John&email=john@gmail.com
   #+END_SRC
 
 + Example Result
   #+BEGIN_SRC
[{"name": "John", "last_active": "2015-11-17T09:41:20", "created":
"2015-11-17T09:41:20", "email": "john@gmail.com", "role": {"id": 1, "name":
"Admin"}, "id": 1}]
   #+END_SRC
**** /workshop_documents
- Parameters
|--------+------------------------------------------------------------------------------------------------------------|
| *Name* | *Description*                                                                                              |
|--------+------------------------------------------------------------------------------------------------------------|
| *id*   | Indicates the unique id of the workshop_document. *Example Value:* 2                                       |
|--------+------------------------------------------------------------------------------------------------------------|
| *name* | Specifies the name of workshop_document. *Example Value:*  Attendance Sheet, Feedback Form, College Report |
|--------+------------------------------------------------------------------------------------------------------------|
| *path* | Specifies the path of workshop_document. *Example Value:* /outreach-portal/workshop-docs/admin             |
|--------+------------------------------------------------------------------------------------------------------------|
- *GET* 
 + Example Request
  #+BEGIN_SRC
  /workshop_documents
  #+END_SRC

 + Example Result
  #+BEGIN_SRC
[{"path": "/outreach-portal/workshop-docs/admin", "id": 1, "name": "Attendance
Sheet"}, {"path": "/outreach-portal/workshop-docs/admin", "id": 2, "name":
"Feedback Form"}, {"path": "/outreach-portal/workshop-docs/admin", "id": 3,
"name": "College Report"}]
  #+END_SRC

- *POST* 
 + Example Request
  #+BEGIN_SRC
 json =  {
  "name" : "Attendance Sheet",
  "path" : "/outreach-portal/workshop-docs/admin"
}
  #+END_SRC

 + Example Result

  #+BEGIN_SRC
{
  "id": 1, 
  "name": "Attendance Sheet", 
  "path": "/outreach-portal/workshop-docs/admin"
}
 #+END_SRC
   
**** /workshop_documents/<int:id>
- Parameters
|--------+------------------------------------------------------------------------------------------------------------|
| *Name* | *Description*                                                                                              |
|--------+------------------------------------------------------------------------------------------------------------|
| *id*   | Indicates the unique id of the workshop_document. *Example Value:* 2                                       |
|--------+------------------------------------------------------------------------------------------------------------|
| *name* | Specifies the name of workshop_document. *Example Value:*  Attendance Sheet, Feedback Form, College Report |
|--------+------------------------------------------------------------------------------------------------------------|
| *path* | Specifies the path of workshop_document. *Example Value:* /outreach-portal/workshop-docs/admin             |
|--------+------------------------------------------------------------------------------------------------------------|


- *GET* - 
 + Example Request
  #+BEGIN_EXAMPLE
   /workshop_documents/1 
   #+END_EXAMPLE

 + Example Result
  #+BEGIN_SRC
 {
  "id": 1, 
  "name": "Attendance Sheet", 
  "path": "/outreach-portal/workshop-docs/admin"
 }
  #+END_SRC

- *PUT*
 + Example Request
   #+BEGIN_SRC
     name = {"name":"Feedback Form"}
   #+END_SRC

 + Example Result
   #+BEGIN_SRC
 {
  "id": 1, 
  "name": "Feedback Form", 
  "path": "/outreach-portal/workshop-docs/admin"
 }

    #+END_SRC
- *DELETE*
 + Example Result
   #+BEGIN_SRC
{
  "id": "1", 
  "status": "success"
}
    #+END_SRC

**** /workshop_documents/<int:id>?fields=field1,field2 

- Parameters
|--------+------------------------------------------------------------------------------------------------------------|
| *Name* | *Description*                                                                                              |
|--------+------------------------------------------------------------------------------------------------------------|
| *id*   | Indicates the unique id of the workshop_document. *Example Value:* 2                                       |
|--------+------------------------------------------------------------------------------------------------------------|
| *name* | Specifies the name of workshop_document. *Example Value:*  Attendance Sheet, Feedback Form, College Report |
|--------+------------------------------------------------------------------------------------------------------------|
| *path* | Specifies the path of workshop_document. *Example Value:* /outreach-portal/workshop-docs/admin             |
|--------+------------------------------------------------------------------------------------------------------------|

- *GET* -
 + Example Request
   #+BEGIN_SRC
   /workshop_documents/2?fields=name,path
   #+END_SRC
 
 + Example Result
   #+BEGIN_SRC
{
  "id": 2, 
  "name": "Feedback Form", 
  "path": "/outreach-portal/workshop-docs/admin"
}
   #+END_SRC

