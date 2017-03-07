Fast Track: The Hover Social Network
====================================
Welcome to the fast track for The Hover.

Intro
-----
This is a fast track focused on creating an app based on a social network using The Hover as backend core system. The fast track will cover:

* Design objects, entities and its relationships
* Write queries using THQL
* Write nested procedure operations for multi api calls
* Use special features to power up your app: geolocation, push notifications, metrics, etc
* Write schemas to customize your api endpoints

Social Network
--------------



Let's work
----------

### Working with users
***

The first piece of our system is feed with users (register) so we must select which one attributes we need based on the description above, the next are the attributes that the user registration should have:

* email: his email to login
* name: his name
* lastname: his lastname
* password: his password to login
* alias: an alias for the user
* zipcode: the zipcode of the user
* send notifications: if the user agree to send notifications

Then with the above attributes we can form the first request for registering the user, to do that we must check which one is the datatype of each attribute, finally form the request as json:

```json
{
  "email": "karen@example.com",
  "name": "Karen",
  "lastname": "O",
  "password": "password:D",
  "_alias": "iamkareno",
  "_zipcode": 89890,
  "_send_notifications": true
}
```

Explaining the above json is simple, the attributes without `_` means that The Hover core is mapping as a default, the attributes starting with `_` are "unknown" attributes, that means new attributes, but the interesting part is the data type of each attribute, for alias is string, for zipcode is number and for send_notifications is boolean, this will be very important when executing queries.

Now execute the next sentence to feed the users with the new one:

        API CALL POST USER

This call will answer with the id of the user recently created, then if you want retrive the info execute the next call:

        API CALL GET USER

Oh, wait!, now how our users can be updated?, dont worry just make a simple call:

        API CALL PUT USER

Done!, we are now sentences to work with users, let's start with the next step.



