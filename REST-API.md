REST API
========

The Pasty server offers a REST API that will be stable for each release. As of writing (April 2012), no version has been released, hence this is only what *most likely* will become the API version 1.

General
-------
Besides a call to create a user, which is protected by an API key, all calls must be authenticated. This can happen in one of two way:

1.) Sending username & password via HTTP Headers:  
X-Pasty-User & X-Pasty-Password (Note: It is possible that this will change to HTTP Basic/Digest Auth somewhat in the future)

2.) Calling /v1/user/token with X-Pasty-User & X-Pasty-Password HTTP Headers set. This will return a token that can be used instead of the credentials.


Clipboard
---------
The Clipboard consists as a collection of Items. It can be accessed using HTTP GET on  
`GET /v1/clipboard/list`  
optionally you can specify a format using the file extension. Currently only JSON is supported:  
`GET /v1/clipboard/list.json`  
In time, at least XML will also be offered.

Items
-----
Items can be accessed as a subcategory of the Clipboard.

To get an Item:  
`GET /v1/clipboard/item/{id}`  
{id} being the Object Id of the Item (Obtained by getting the Clipboard)

To create a new Item:  
`POST /v1/clipboard/item/`  
You need to supply the Item content using a HTTP body with JSON:  
`{ "item": "thestringtoadd" }`  

To delete an Item:  
`DELETE /v1/clipboard/item/{id}`  
{id} being the Object Id of the Item (Obtained by getting the Clipboard)  

Users
-----

Creating users is currently only allowed for certain clients, to enforce acceptance of ToS and Privacy Policy. Once I figured out how to solve this problem, it __might__ become public. Updating and deleting users is allowed.

__All writing user related actions need to be authenticated using the username & password method. A token will not be enough here__

Requesting a Token to replace the users credentials:  
`GET /v1/user/token`  
This will also return some information about the user.  

To create a new user:  
`POST /v1/user/create/`  
sending username and password as JSON HTTP body:  
`{ "user": "yourusername", "password": "yourpassword" }`  

To get information about a user:  
`GET /v1/user/by-name/{name}`   
or   
`GET /v1/user/by-id/{id}`  
will return the user information:  
`{  
   "user": "yourusername",  
   "uid": "youruserid"  
}`  

To update a user (password only):  
`PUT /v1/user/{id}`  
{id} being the users id (returned when requesting a token). Send the new password as JSON HTTP body:  
`{ "newPassword": "yournewpassword" }`  

To delete a user:  
`DELETE /v1/user/{id}`  
{id} being the users id (returned when requesting a token).  
