# API Full Testing Version 1 (v1)

This document shows a live example of the API usage. 

### Requirement
***

* **"The Hover"** instance running the API in port 8081

* Using backup backup_hover_v3_27_Jun_2014.backup

* Using configuration: api_test_v1.hconfig


1. **Profiles**   
  1. **[Creating a profile](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#creating-a-profile)**
  2.   **[Fetching a profile](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#fetching-a-profile)**
  3.   **[Updating a profile](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#updating-a-profile)**

2. **User**
  1.   **[Creating a user (basic)](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#creating-a-user-basic)**
  2.   **[Creating a user (with login)](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#creating-a-user-with-login)**
  3.   **[Fetching user information (we use the login info user)](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#fetching-user-information-we-use-the-login-info-user)**
  4.   **[Updating user information](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#updating-user-information)**
  5.   **[Searching a user](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#searching-a-user)**
  6.   **[Checking user availability (email, username)](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#checking-user-availability-email-username)**
  7.  **[Checking color user and fetching branch info](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#checking-color-user-and-fetching-branch-info)**

3. **Login**
  1.  **[Login user (john.doe@mail.com)](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#login-user-johndoemailcom)**

4. **Merge**
  1.  **[Merging users](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#merging-users)**
  2.  **[Fetching merged users](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#fetching-merged-user)**

5. **NFC**
  1.  **[Assigning nfc to a user](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#assigning-nfc-to-a-user)**
  2.  **[Fetching nfc cards assigned to a user](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#fetching-nfc-cards-assigned-to-a-user)**
  3.  **[Updating nfc information](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#updating-nfc-information)**
  4.  **[Searching using nfc](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#searching-using-nfc)**

6. **Notifications**
  1.  **[Creating a user notification](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#creating-a-user-notification)**
  2.  **[Fetching all user notifications](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#fetching-all-user-notifications)**
  3.  **[Fetching specific user notification info](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#fetching-specific-user-notification-information)**
  4.  **[Updating notification read: true or false](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#updating-notification-read-true-or-false)**

7. **Tags**
  1.  **[Setting tags to user](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#setting-tags-to-user)**
  2.  **[Fetching user tags](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#fetching-user-tags)**
  3.  **[Updating tags (add)](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#updating-tags-add)**

8. **File**
  1.  **[Uploading file](https://github.com/TheHover/thehover_docto/wiki/8.-"The-Hover"-Fast-Track#uploading-file)**
  2.  **[Downloading file](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#downloading-file)**
  3.  **[Deleting an uploaded file](https://github.com/TheHover/thehover_docto/wiki/8.-%22The-Hover%22-Fast-Track#deleting-an-uploaded-file)**



### Creating a profile 
***

* Resource: /v1/profiles

* Method: POST 

* Request Body:

```json
{
  "user_id": "3fe1e8eaa8cd490e951c8e7edcdc8628",
  "name":"MY TEST PROFILE" 
}
```
* Response:

```json
201 Created
Loading time: 12 ms

{
  "profile_id": "7f85a576d2b044d28deae430387b8489",
  "tree_id": "MASTER"
}
```

### Fetching a Profile
***

* Resource: /v1/profiles

* Method: GET

* Request Body: None

* Query String:

```
?user_id=3fe1e8eaa8cd490e951c8e7edcdc8628
```

* Response:

```json
200 OK 
Loading time: 43 ms

[{ 
   "profile_id":"7f85a576d2b044d28deae430387b8489",
   "name":"MY TEST PROFILE"
 }]
```


### Updating a profile
***

* Resource: /v1/profiles

* Method: PUT

* Request Body:

```json
{
  "profile_id":"7f85a576d2b044d28deae430387b8489",
  "name":"MY TEST UPDATED PROFILE"
}
```

* Response:

```json
200 OK 
Loading time: 11 ms
Response does not contain any data
```


### Creating a user (basic)
***

* Resource: /v1/user

* Method: POST

* Request Body:

```json
{
  "branch_id": "7603eece9b654a9db6816f6f49d9e600",
  "gender": "FEMALE",
  "coloruser": "black",
  "name": "John",
  "birthday": "1992-11-11",
  "phase": "phase1",
  "user_id": "3fe1e8eaa8cd490e951c8e7edcdc8628",
  "profile_id": "7f85a576d2b044d28deae430387b8489",
  "lastname": "Doe",
  "language": "es",
  "lastname2": "Doe"
}
```

* Response:

```json
201 Created 
Loading time: 73 ms
         
{
  "user_id": "813846cef8884705b06f496520e1cbd5",
  "i_services": "i_service_unresolved",
  "i_nfc": "i_nfc_unresolved"
}
```

### Creating a user (with login)
***

* Resource: /v1/user

* Method: POST

* Request Body:

```json
{
  "branch_id": "7603eece9b654a9db6816f6f49d9e600",
  "gender": "FEMALE",
  "coloruser": "black",
  "name": "John",
  "birthday": "1992-11-11",
  "phase": "phase1",
  "user_id": "3fe1e8eaa8cd490e951c8e7edcdc8628",
  "profile_id": "7f85a576d2b044d28deae430387b8489",
  "lastname": "Doe",
  "language": "es",
  "lastname2": "Doe",
  "password": "123abc",
  "username": "john.doe",
  "email":"john.doe@mail.com"
}
```

* Response:

```json
201 Created 
Loading time: 73 ms
         
{
  "user_id": "813846cef8884705b06f496520e1cbd5",
  "i_services": "i_service_unresolved",
  "i_nfc": "i_nfc_unresolved"
}
```

### Fetching user information (we use the login info user)
***

* Resource: /v1/user

* Method: GET

* Request Body: None

* Query String:

```
  ?branch_id=7603eece9b654a9db6816f6f49d9e600&user_id=95c134db9bd140ea99676f761fa8de7b&phase=all
```
 
* Response:

```json
200 OK
Loading time: 126 ms
         
{
  "user": {
    "branch_id": "f7db174ac1004c0bab70f9b059fea93e"
  },
  "profile": {
    "profile_id": "7f85a576d2b044d28deae430387b8489",
    "name": "MY TEST UPDATED PROFILE"
  },
  "name": "John",
  "lastname": "Doe",
  "lastname2": "Doe",
  "birthday": "1992-11-11",
  "gender": "FEMALE",
  "profile_id": "7f85a576d2b044d28deae430387b8489",
  "type_profile": "MY TEST UPDATED PROFILE",
  "phase": "phase1",
  "creation_date": "09-07-2014 16:07:44",
  "language": "es",
  "fmd": false,
  "email": "john.doe@mail.com",
  "username": "john.doe"
}
```


### Updating user information
***

* Resource: /v1/user

* Method: PUT

* Request Body: 

```json
{
  "branch_id": "7603eece9b654a9db6816f6f49d9e600",
  "name": "John 2",
  "lastname": "Doe 2",
  "user_id":"95c134db9bd140ea99676f761fa8de7b"
}
```

* Response:

```json
200 OK
Loading time: 51 ms
Response does not contain any data.
```


### Searching a user
***

* Resource: /v1/user/search

* Method: GET

* Request Body: None

* Query String:

```
?phase=phase1|phase2|phase3|phase4&pagination=20&branch_id=7603eece9b654a9db6816f6f49d9e600&merge=main&name=John 2
```
       
* Response:

```json
200 OK
Loading time: 387 ms
         
{
  "total_results": 1,
  "pages": 1,
  "users": [{
              "merge": "main",
              "phase": "phase1",
              "type_profile": "MY TEST UPDATED PROFILE",
              "profile_id": "7f85a576d2b044d28deae430387b8489",
              "birthday": "1992-11-11",
              "lastname2": "Doe",
              "lastname": "Doe 2",
              "name": "John 2",
              "user_id": "95c134db9bd140ea99676f761fa8de7b"
            }]
}
```


### Checking user availability (email, username)
***

* Resource: /v1/user/availability

* Method: GET

* Request Body: None

* Query String:

```
?identity=john.doe or ?identity=john.doe@email.com 
```

* Response:

```json
200 OK
Loading time: 10 ms
Response does not contain any data.
```


### Checking color user and fetching branch info 
***

* Resource: /v1/user/is_color

* Method: GET

* Request Body: None

* Query String:

```
?email=john.doe@mail.com&color=black
```
         
* Response:

```json
200 OK
Loading time: 11 ms

{
  "branch_id": "f7db174ac1004c0bab70f9b059fea93e"
}
```
         

### Login user (john.doe@mail.com)
***

* Resource: /v1/user/login

* Method: GET

* Request Body: None

* Query String:

```
?password=123abc&user=john.doe@mail.com
```
      
* Response:

```json
{
  "user_id": "95c134db9bd140ea99676f761fa8de7b",
  "name": "John",
  "lastname": "Doe",
  "lastname2": "Doe",
  "branches": {
                "color": "black",
                "parent": {
                            "name": "HOVER HOVERENGINE ENGINE",
                            "user_id": "3fe1e8eaa8cd490e951c8e7edcdc8628",
                            "branch_id": "7603eece9b654a9db6816f6f49d9e600",
                            "coloruser": "black"
                          },
                "tree_id": "",
                "branch_id": "f7db174ac1004c0bab70f9b059fea93e",
                "behaviour_id": "d28824e0f7ec438c9a586a92bfaf9f7e",
                "profile": {
                            "id": "7f85a576d2b044d28deae430387b8489",          
                            "tree_id": "MASTER",
                            "name": "MY TEST UPDATED PROFILE",
                            "based_on": {
                                          "id": "478f42e132dd4eb08179ec7e998192c8",
                                          "name": ""
                                        }
                           }
              },
              "language": "es"
}
```


### Merging users
***

* Resource: /v1/user/merge

* Method: POST

* Request Body: 

```json
{
  "branch_id": "f7db174ac1004c0bab70f9b059fea93e",
  "main_user_id": "95c134db9bd140ea99676f761fa8de7b",
  "users_id": ["813846cef8884705b06f496520e1cbd5"]
}
```

* Response:

```json
201 Created 
Loading time: 218 ms
Response does not contain any data.
```


### Fetching merged user
***

* Resource: /v1/user/merge

* Method: GET

* Request Body: None

* Query String:

```
?user_id=95c134db9bd140ea99676f761fa8de7b
```

* Response:

```json
200 OK
Loading time: 14 ms
         
[{
    "user_id": "813846cef8884705b06f496520e1cbd5",
    "name": "John Doe Doe",
    "merge": "merge",
    "age": 21
 }]
```


### Assigning nfc to a user
***

* Resource: /v1/user/nfc_card

* Method: POST

* Request Body: 

```json
{
   "delivery_date": "2013-12-01",
   "renewal": "2014-12-02",
   "status": true,
   "cost": "200",
   "user_id": "95c134db9bd140ea99676f761fa8de7b",
   "nfc_id": "MyNFCId-001",
   "validity": "Yearly"
}
```
         
* Response:

```json
201 Created 
Loading time: 18 ms
Response does not contain any data.
```


### Fetching nfc cards assigned to a user
***

* Resource: /v1/user/nfc_card

* Method: GET

* Request Body: None

* Query String:

```
?user_id=95c134db9bd140ea99676f761fa8de7b
```
         
* Response:

```json
200 OK
Loading time: 16 ms

[{
   "nfc_id": "TXlORkNJZC0wMDE=",
   "delivery_date": "2013-12-01",
   "renewal": "2014-12-02",
   "status": true,
   "cost": "200",
   "validity": "Yearly"
 }]
```


### Updating nfc information
***

* Resource: /v1/user/nfc_card

* Method: PUT

* Request Body: 

```json
{
   "status": true,
   "cost": "1000 usd",
   "user_id": "95c134db9bd140ea99676f761fa8de7b",
   "nfc_id": "MyNFCId-001",
   "validity": "Weekly"
}
```
         
* Response:

```json
200 OK
Loading time: 11 ms
Response does not contain any data.
```


### Searching using NFC
***

* Resource: /v1/search/nfc

* Method: GET

* Request Body: None

* Query String:

```
?nfc_id=MyNFCId-001
```
         
* Response:

```json
200 OK
Loading time: 22 ms
         
{
  "total_results": 1,
  "pages": 1,
  "users": [{
              "merge": "main",
              "phase": "phase1",
              "type_profile": "MY TEST UPDATED PROFILE",
              "profile_id": "7f85a576d2b044d28deae430387b8489",
              "birthday": "1992-11-11",
              "lastname2": "Doe",
              "lastname": "Doe 2",
              "name": "John 2",
              "user_id": "95c134db9bd140ea99676f761fa8de7b"
            }]
}
```


### Creating a user notification
***

* Resource: /v1/user/notifications

* Method: POST

* Request Body: 

```json
{
   "title": "My New Notification",
   "message": "This is a test message via notifications",
   "branch_id": "f7db174ac1004c0bab70f9b059fea93e"
}
```
         
* Response:

```json
201 Created 
Loading time: 13 ms
Response does not contain any data.
```


### Fetching all user notifications
***

* Resource: /v1/user/notifications

* Method: GET

* Request Body: None

* Query String:

```
?branch_id=f7db174ac1004c0bab70f9b059fea93e
```
      
* Response:

```json
200 OK
Loading time: 16

[{
    "title": "My New Notification",
    "read": false,
    "notification_id": "6bd3097a17c4441c8cbf0dcc4e9fc3dc",
    "time": "18:40:30",
    "date": "2014-07-09"
 }]
```


### Fetching specific user notification information
***

* Resource: /v1/user/notifications

* Method: GET

* Request Body: None

* Query String:

```
?branch_id=f7db174ac1004c0bab70f9b059fea93e&notification_id=6bd3097a17c4441c8cbf0dcc4e9fc3dc
```
      
* Response:

```json
200 OK
Loading time: 11 ms

{
  "title": "My New Notification",
  "message": "This is a test message via notifications",
  "read": false,
  "notification_id": "6bd3097a17c4441c8cbf0dcc4e9fc3dc",
  "time": "18:40:30",
  "date": "2014-07-09"
}
```


### Updating notification read: true or false
***

* Resource: /v1/user/notifications

* Method: PUT

* Request Body: 

```json
{
   "notification_id": "6bd3097a17c4441c8cbf0dcc4e9fc3dc",
   "read": true
}
```
         
* Response:

```json
200 OK
Loading time: 25 ms
Response does not contain any data.
```


### Setting tags to user
***

* Resource: /v1/user/tags

* Method: POST

* Request Body: 

```json
{
  "user_id": "95c134db9bd140ea99676f761fa8de7b",
  "tags": ["my first user", "no name", "pendant" ]
}
```
         
* Response:

```json
201 Created 
Loading time: 58 ms
Response does not contain any data.
```


### Fetching user tags
***

* Resource: /v1/user/tags

* Method: GET

* Request Body: None

* Query String:

```
?user_id=95c134db9bd140ea99676f761fa8de7b
```
         
* Response:

```json
200 OK
Loading time: 43 ms
         
{
   "tags": ["pendant", "no name", "my first user"]
}
```


### Updating tags (add)
***

* Resource: /v1/user/tags

* Method: PUT

* Request Body: 

```json
{
   "user_id": "95c134db9bd140ea99676f761fa8de7b",
   "tags": ["new tag 01"]
}
```

* Response:

```json
200 OK 
Loading time: 5 ms
Responses does not contain any data.
```


### Uploading file
***

* Resource: /v1/user/file

* Method: POST

* Request Body:

```
multipart/form-data (file)
```

* Response:

```json
201 Created
Loading time: 19 ms

{
  "file_id": "46b763e433324f69a62b991e591e2d5a"
}
```


### Downloading file
***

* Resource: /v1/user/file

* Method: GET

* Request Body: None

* Query String:

```
?file_id=46b763e433324f69a62b991e591e2d5a
```
         
* Response:

```json
200 OK 
Loading time: 10 ms
Raw response (file)
```

### Deleting an uploaded file
***

* Resource: /v1/user/file

* Method: DELETE

* Request Body: 

```json
{
  "file_id": "05cf8523417742478e9723c45fe64de7"
}
```
        
* Response:

```json
200 OK
Loading time: 57 ms
Response does not contain any data.
```