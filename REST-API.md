# REST API

The Pasty server offers a REST API that will be stable for each release. API changes will be implemented with a new URL-prefix. This means, that once an API version is marked stable, it won't change. However, the API version may be removed from production, when it is obsolete. There will always be enough time to migrate an app to newer API versions, before an old API version vanishes. 

## API Server

**Host:** api.pastyapp.org  
**SSL-Port:** 4444  
**NON-SSL-Port:** 8080  
(Note: This is likely to change with API version 2.)  
*You are* **always** *encouraged to use SSL. However the certificate used is signed with an intermediate ca cert, that not all clients will accept.*  
If you are hesitant about updating your app when this changes, please wait for API version 2, which will be released soon.

***

## Version 1
State: **stable, current**  
API version 1. Current stable version, however, full of flaws and with a bad design. Version 2 will follow very quickly.

### General
Besides a call to create a user, which is protected by an API key, all calls must be authenticated. This can happen in one of two ways:

1.) Sending username & password via HTTP Headers:  
`X-Pasty-User`  
`X-Pasty-Password`  
(Note: This is likely to change to HTTP Basic/Digest Auth with API version 2)

2.) Calling /v1/user/token with `X-Pasty-User` & `X-Pasty-Password` HTTP Headers set. This will return a token that can be used instead of the credentials. You will then need to set `X-Pasty-Token` as HTTP header instead of `X-Pasty-User` and `X-Pasty-Password`.


### Clipboard
The Clipboard consists of a collection of Items. It can be accessed using HTTP GET on  
`GET /v1/clipboard/list`  
optionally you can specify a format using the file extension. Currently only JSON is supported:  
`GET /v1/clipboard/list.json`  
In time, at least XML will also be offered.

Sample output:  
```
{
  "success":true,
  "items":[
     {"item":"sdsfd","_id":"4fa4ee1b7cdd42230e000003"},
     {"item":"asdasd","_id":"4fa4ee197cdd42230e000002"},
     {"item":"1","_id":"4f927e924bf6e71b170001f0"},
     {"item":"2","_id":"4f927e914bf6e71b170001ed"},
     {"item":"3","_id":"4f927e914bf6e71b170001ec"},
     {"item":"4","_id":"4f927e914bf6e71b170001ea"}
  ]
}
```

###Items
Items can be accessed as a subcategory of the Clipboard.

**To get an Item:**  
`GET /v1/clipboard/item/{id}`  
{id} being the Object Id of the Item (Obtained by getting the Clipboard)

Sample output:  
```
{
  "success":true,
  "item":
     {"item":"ä","_id":"4f927e914bf6e71b170001ea"}
}
```

**To create a new Item:**  
`POST /v1/clipboard/item/`  
You need to supply the Item content using a HTTP body with JSON:  
`{ "item": "thestringtoadd" }`  

Sample output:  
`{"success":true}`

**To delete an Item:**  
`DELETE /v1/clipboard/item/{id}`  
{id} being the Object Id of the Item (Obtained by getting the Clipboard)  

Sample output:  
`{"success":true}`

### Users
Creating users is currently only allowed for certain clients, to enforce acceptance of ToS and Privacy Policy. Once I figured out how to solve this problem, it __might__ become public.  
However, updating and deleting users is allowed under the limitations and conditions below.

__All writing user related actions need to be authenticated using the username & password method. A token will not be enough here.__

**Requesting a Token to replace the users credentials:**  
`GET /v1/user/token`  
This will also return some information about the user.  

Sample output:  
```
{
  "success":true,
  "tokeninfo":
  {
     "token":"b229454a89ab6366cee93ad9838d8412bf54aa057de48c2cfb8be88c8051ae3160e8f802db2530d865e5f3972dad754db423ea3892458b32513f73564026f800",
     "user":"test",
     "uid":"4f8dasgc2305893a0e000001",
     "expires":1336254017135
  }
}
```

**To create a new user:**  
`POST /v1/user/create/`  
sending username and password as JSON HTTP body:  
`{ "user": "yourusername", "password": "yourpassword" }`  

Sample output:  
```
{
  "success":false,
  "error":
  {
    "code":401,
    "message":"API key is invalid"
   }
}
```

**To update a user (password only):**  
`PUT /v1/user/{id}`  
{id} being the users id (returned when requesting a token). Send the new password as JSON HTTP body:  
`{ "newPassword": "yournewpassword" }`  

Sample output:  
`{"success":true}`

**To delete a user:**  
`DELETE /v1/user/{id}`  
{id} being the users id (returned when requesting a token).  

Sample output:  
`{"success":true}`

## Version 2
State: **planning, next**  
API version 2. Currently only design ideas and possibilities. Do **not** Design your application based on this. This is not privded by pasty-server

### General
Besides a call to create a user, which is protected by an API key, all calls must be authenticated. This can happen in one of two ways:

1.) HTTP Digest Auth Headers

2.) Calling /v1/user/token with HTTP Digest Auth Headers set. This will return a token that can be used instead of the credentials. You will then need to set `X-Pasty-Token` as HTTP header instead of HTTP Digest Auth.

**General Response Format**  
The API server will generally reply a JSON object with the following fields:  

*Field-Key:* status  
*Optional:* No  
*Content:* HTTP Status Code, 200 indicating that everything went as expected.  
*Content-Type:* Integer  
*Description:* This field will be in every normal response from Pasty server, indicating the general state of your request. Usually 200 if everything went as expected. Everything else indicates usually an error. For example 401 would indicate that authentication was not successful, 500 would indicate a problem on the server, 400 a problem in your request (like wrong parameters)

*Field-Key:* error  
*Optional:* Yes  
*Content:* A JSON object containing information about the error that occured.  
*Content-Type:* Object  
*Description:* If an error occurs, the Pasty server will add an Object called "error" to the response. This Object will contain informations regardings the error that occured. For details see the "Error Response" section.

*Field-Key:* payload  
*Optional:* Yes  
*Content:* A JSON object containing the actual payload, if you requested data from the server.  
*Content-Type:* Object  
*Description:* Any response can containt a payload object, that will contain the actual data you requested from the server. See "Payload Response" for details.


