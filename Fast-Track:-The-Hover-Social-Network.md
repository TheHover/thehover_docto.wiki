Fast Track: **Hurakann** Social Network
====================================
Welcome to the fast track **Hurakann**.

Intro
-----
This is a fast track focused creating an app based on a social network using **Hurakann** as backend datastore core system. The fast track will cover:

* Design objects, entities and its relationships
* Write queries using HQL
* Write nested procedure operations for multi api calls
* Use special features to power up your app: geolocation, push notifications, metrics, etc
* Write schemas to customize your api endpoints

Social Network
--------------

**TODO: Add description**

Let's work
----------

### Working with users
***

The first piece of our system is feeding with users (register) so we must select which one attributes we need based on the description above, the next are the attributes that the user registration should have:

* email: his email to login
* name: his name
* lastname: his lastname
* password: his password to login
* alias: an alias for the user
* zipcode: the zipcode of the user
* send notifications: if the user agree to send notifications
* class: the classification for the object, in this case is a `user`

Then with the above attributes we can form the first request for registering the user, to do that we must check which one is the datatype of each attribute, finally form the request as json:

```json
{
  "email": "mrstorm@hurakann.com",
  "name": "Mr",
  "lastname": "Storm",
  "password": "wind",
  "_alias": "mrstorm",
  "_zipcode": 62230,
  "_send_notifications": true,
  "_class": "user"
}
```

Explaining the above json is simple, the attributes without `_` means that **Hurakann** core is mapping as a default, the attributes starting with `_` are "unknown" attributes, that means new attributes, but the interesting part is the datatype of each attribute, for alias is string, for zipcode is number and for send_notifications is boolean, this will be very important when executing queries.

Now execute the next sentence to feed the users with the new one:

        API CALL POST USER (x)

This call will answer with the id of the user recently created, then if you want retrive the info execute the next call:

        API CALL GET USER (x)

Oh, wait the user send notifications attribute should be false!, now how our users can be updated?, don't worry just make a simple call:

        API CALL PUT USER (x)

Done!, we know sentences to work with users, let's start with the next step.


### Working with posts
***

Well, the users are solved, but now, how to create a post and link to the user?, simple, use the same behaviour for posts, since posts are a new `object` into our social network, then create a post containing only the body, likes and the id of the user who creates the post:

* body: the body of the post
* likes: the likes received for the post
* owner_id: the user id who creates the post
* class: the classification for the object, in this case is a `post`

Now form the json to send the request for creating a post:

```
{
  "_body": "This is my first post",
  "_likes": 0,
  "_owner_id": "PASTE-HERE-THE-ID-OF-THE-USER"
  "_class": "post"
}
```

Great, now we have a structure for the posts, the likes are numeric, body is a single string and owner_id is the id of the user who creates the post, this is known when creating a user (Step 1). Sending the call:

        CALL POST POST (x)

The resulting id is the id for the recently created post, and now our post is linked to the user, so we can query for the posts of the user, nice!.

If we can get the post just send the call:

        CALL GET POST (x)

Let's say someone wants liking a user post, then just send an update for the post and increment the likes in 1, the next call can increment the likes into a post (for now we don't want to know who is liking):

        CALL PUT POST (x)

Done!, we are ready to write queries against our datastore.

### Querying
***

Now our app needs to show the posts of each user, let's say, a user login in our system and in some screen the user wants to know his posts, this will be executed using a single HQL sentence, since our objects are linked using the id of the user.

The HQL sentences returns the occurrences of each match for the query, then to know the posts of the user:

        WHERE owner_id:s=PASTE-HERE-THE-USER-ID AND class:s=post INCLUDE body,likes

Let's send the query over a single call:

        CALL GET SEARCH POST (x)

Let's examine the results, in the resulting json there are many items:

* pagination_id: contains the id that controls our search pagination
* total_results: the total results for the query, this is the total posts of the user
* pages: the number of pages of paginated results
* users: the array containing the matching posts

If we want paginate our results use the pagination_id and send the page to retrieve:

        CALL GET SEARCH POST PAGINATED (x)

Now we have a query working, we got the posts from the backend, do whatever you want with that
(print in a rows in a web or mobile app)

Done!, we have a working app with a search included, nice?, not at all, let's dig more features.

