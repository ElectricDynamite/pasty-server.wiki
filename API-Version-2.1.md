# REST API Version 2.1
State: **stable, current**  
The current stable API version that you should use within your applications.

## Changes from version 2.0
The following changes were made since version 2.0:

### New API endpoints
 * `/v2.1/devices/android` Supports GET and POST, GETs a list of registered Android devices or POSTs a new one
 * `/v2.1/devices/android/:regID` Supports GET and DELETE, GETs information about or DELETEs an Android device for [GCM](https://developer.android.com/google/gcm/index.html)
 * `/v2.1/server/user/available` Supports GET, checks availability of a username

### RestError responses
API 2.1 respondes with RestErrors as defined by the [Restify API](http://restify.com/docs/server-api/#errors)
This means, that the error reporting format has changed from version 2.0. All positive answers are completely the same as version 2.0 with the exception of /clipboard/list.json, which always expects .json as format.

### GZIP support
The answers are now GZIP compressed if supported by the client

## General
Besides a call to create a user, which is protected by an API key, all calls must be authenticated. This can happen in one of three ways:

1.) HTTP Basic Auth Headers. This is the currently preferred method until I have decided which way the authentication should go. It is important to invest in using SSL since HTTP Basic Auth headers do NOT provide encryption!

2.) Calling `GET /v2.1/user/token` with HTTP Basic Auth Headers set. This will return a token that can be used instead of the credentials. You will then need to set `X-Pasty-Token` as HTTP header instead of HTTP Basic Auth. **But this method is deprecated and will be replaced by OAUTH2 in upcoming versions.**

3.) There is also a legacy method of setting `X-Pasty-User` and `X-Pasty-Password`. **But this method is deprecated. You should not use it. It will vanish soon.**


### General Response Format
In addition to setting the appropriate HTTP Status Code, so usually 2xx when everything worked fine, or 4xx or 5xx in case of errors, the API server will generally reply with a JSON object containing the following fields:  
***
**Field-Key:** code  
**Optional:** No for positive responses  
**Content:** HTTP Status Code, 2xx indicating that everything went as expected.  
**Content-Type:** Integer  
**Description:** This field will be in every normal response from Pasty server, indicating the general state of your request. Usually 200 or 201 if everything went as expected. Errors do not contains this field anymore, which renders it moot in general, probably resulting in its removal in API version 3. You should prefer to work with the actual StatusCode from the HTTP headers.
***
**Field-Key:** payload  
**Optional:** Yes  
**Content:** A JSON object containing the actual payload, if you requested data from the server.  
**Content-Type:** Object  
**Description:** Any response can contain a payload object, that will contain the actual data you requested from the server. See "Payload Response" for details.
***

### Payload Response
A Payload Response is, when the Pasty server sends data to the client, usually because the client requested data from the server. This means, that Payload Responses are the expected results, when requesting via `HTTP GET`. The Payload Response is a JSON object.

Which fields or objects can be part of an Payload Response is different for each request and hence documented in the request section.

### Error Response
An Error Response happens when something about the request did not work, whether this error took place on server side or client side. Please note that not all errors that can occur will lead to an Error Response. For example a server crash or a network problem will most likely result in a time-out.

Error Reponses use the HTTP Status Code to roughly define the kind of error.
For example 401 indicates that authentication was not successful, 500 would indicate a problem on the server, 400 a problem in your request (like wrong parameters). This is just a broad general HTTP Status Error-Code. More specific error codes can be found in the `code`.

The following fields are part of the Error Response, which is a JSON object:  
***
**Field-Key:** code  
**Optional:** No  
**Content:** RestError code as per [restify definition](http://restify.com/docs/server-api/#errors).  
**Content-Type:** String  
**Description:** Name of the error that occured. This gives the option of overloading HTTP Status Codes.
***
**Field-Key:** message  
**Optional:** Yes  
**Content:** If availabe, a default error message for the error that occured. Currently in english only.  
**Content-Type:** String  
**Description:** Provides a default error message. You are encouraged to overwrite this message with a localized version.
***

# API Endpoints

## Clipboard
The Clipboard consists of a collection of Items. It can be accessed using HTTP GET on  

**URI**: `/v2.1/clipboard/list.json`  
**Method**: `GET`  
**Parameters:** None  
**Sample output:**
```js
{
  "code": 200,
  "payload": {
    "items": [
      {"item": "sdsfd", "_id": "4fa4ee1b7cdd42230e000003"},
      {"item": "asdasd", "_id": "4fa4ee197cdd42230e000002"},
      {"item": "1", "_id": "4f927e924bf6e71b170001f0"},
      {"item": "2", "_id": "4f927e914bf6e71b170001ed"},
      {"item": "3", "_id": "4f927e914bf6e71b170001ec"},
      {"item": "4", "_id": "4f927e914bf6e71b170001ea"}
    ]  
  }
}
```
**Possible Error Codes:**  
...  

## Items
Items can be accessed as a subcategory of the Clipboard.

### Get an Item
**URI:** `/v2.1/clipboard/item/{id}`  
**Method**: `GET`  
**Parameters:** {id} being the Object Id of the Item (Obtained by getting the Clipboard)  
**Sample output:**  
```js
{
  "code": 200,
  "payload": {
    "item": "http://www.reddit.com/",
    "_id": "4f927e914bf6e71b170001ea"
   }
}
```
**Possible Error Codes:**  
...  

### Creating a new Item
**URI** `/v2.1/clipboard/item/`   
**Method**: `POST`  
**Parameters:** You need to supply the Item content using a HTTP body with JSON: `{ "item": "thestringtoadd" }`. Make sure you send an `Content-Type: application/json` header, to make sure the body does not get interpreted the wrong way.  
**Sample output:** Will send you the Object Id of the newly created item.  
```js
{
  "code": 201,
  "payload": {
    "_id": "4f927e914bf6e71b170001ea" }
}
```
**Possible Error Codes:**  
...  

### Deleting an Item
**URI:** `/v2.1/clipboard/item/{id}`     
**Method**: `DELETE`  
**Parameters:** {id} being the Object Id of the Item (Obtained by getting the Clipboard)  
**Sample output:** `{ "code": 200 }`  
**Possible Error Codes:**  
...  

## Users
Creating users is currently only allowed for certain clients, to enforce acceptance of ToS and Privacy Policy. Once I figured out how to solve this problem, it __might__ become public.  
However, updating and deleting users is allowed under the limitations and conditions below.

__All writing user related actions need to be authenticated using the HTTP Basic method. A token will not be enough here.__

### Requesting a Token to replace the users credentials
**URI:** `/v2.1/user/token`     
**Method**: `GET`  
**Parameters:** Necessarily username and password via HTTP Basic Auth  
**Sample output:** Gives you the token, the user name and user id, and a timestamp in unix seconds when the token will expire.  
```js
{
  "code": 200,
  "payload":
  {
     "token":"b229454a89ab6366cee93ad9838d8412bf54aa057de48c2cfb8be88c8051ae3160e8f802db2530d865e5f3972dad754db423ea3892458b32513f73564026f800",
     "user": "test",
     "uid": "4f8dasgc2305893a0e000001",
     "expires": 13362540171
  }
}
```
**Possible Error Codes:**  
...  

### Checking validity of a User Token
**URI:** `/v2.1/user/token/validity`     
**Method**: `GET`  
**Parameters:** `X-Pasty-Token` HTTP Header  
**Sample output:** Will tell you if a token is valid (HTTP Status Code 200 and a payload) or not (HTTP Status Code 401).
```js
{
  "code": 200,
  "payload": {
    "expires": 13362540171
  }
}
```
**Possible Error Codes:**  
...

### Getting user information
**URI:** `/v2.1/user/{id}`     
**Method**: `GET`  
**Parameters:** {id} being the users id. If {id} is ommitted, the authenticated users information will be delivered.  
**Sample output:**  
```js
{
  "code": 200,
  "payload": {
    "user": "username",
    "uid": "4f8dasgc2305893a0e000001"
  }
}
```
**Possible Error Codes:**  
...  

### Creating a new user
**URI:** `/v2.1/user/`     
**Method**: `POST`  
**Parameters:** API Key that allows to add users. Currently not public. Calling this will hopefully always result in a 401 error.   
If you have one, you need to send username and password as JSON HTTP body:  
`{ "user": "yourusername", "password": "yourpassword" }`  
Make sure you send an `Content-Type: application/json` header, to make sure the body does not get interpreted the wrong way.  
**Sample output:**  
```js
{
  "code":"UnauthorizedError",
  "message":"API key is invalid"
}
```
**Possible Error Codes:**  
...  

### Updating a user password
**URI:** `/v2.1/user/{id}`  
**Method**: `PUT`  
**Parameters:**    
* {id} being the users id.
* Send the new password as JSON HTTP body:  
`{ "newPassword": "yournewpassword" }`  
Make sure you send an `Content-Type: application/json` header, to make sure the body does not get interpreted the wrong way.  

**Sample output:** `{ "code": 200 }`  
**Possible Error Codes:**  
...  

### Deleting a user
**URI:** `/v2.1/user/{id}`  
**Method**: `DELETE`  
**Parameters:** {id} being the users id.  
**Sample output:** `{ "code": 200 }`  
**Possible Error Codes:**  
...  

## Devices
This sections covers all queries regarding devices the user registered with Pasty.  
Right now this only covers Android devices which are registered for [GCM](https://developer.android.com/google/gcm/index.html) in order to use the clipboard push functionality.

### Registering a new device
**URI:** `/v2.1/devices/android`  
**Method**: `POST`  
**Parameters:** {regId} being the regId the Android device received using the device's local GCM instance (See GCM documentation). Make sure you send an `Content-Type: application/json` header, to make sure the body does not get interpreted the wrong way.  
**Sample output:**  
```js
{
  "code": 201
}
```
**Possible Error Codes:**  
...  

### Listing all registered Android devices
**URI:** `/v2.1/devices/android`  
**Method**: `GET`  
**Parameters:** none  
**Sample output:** A payload response containing a "devices" array with all registered devices.   
```js
{
  "code": 200,
  "payload":
  {
    "devices":
    [
      {
        "regId": "APA91bH6kaJ-Dv6Iz4Rcj4otL-QVBOCQ01exO3uwJxGX_9GtMlkmArOq0SAPWDrghwpWLtoi1UVCraPe6Eg97hQmeVou4cfs1ac1BjKHotAoKWvXOqz1A6SgPAOgCerwqDwIrYPLnDZSaA9Wk6HVehrwXWR_ApX-lg",
        "owner": "4f6f512cf12293be37000001",
        "_id": "5133829692dae17970000001"
       },
       {
         "regId": "APA91bHAV_IgqIcHfg1MjfLX5T_brhTfgYKBYGYObUcMetb5cSRG24plAeVCsckz3FM_C-Ja2pNKHRHrnXGnNSexOWCh1A7N9BDIApFPEIAI0YgAmYBrlqK3ZEV5xiweZ2dDqWzXY5AGJXvyiDBi37CL84u9h1q6NQ",
         "owner": "4f6f512cf12293be37000001",
         "_id": "5136536492dae17970000006"
       }
    ]
  }
}
```
**Possible Error Codes:**  
... 
 
### Get information for a registered device
**URI:** `/v2.1/devices/android/{regId}`  
**Method**: `GET`  
**Parameters:** {regId} being the regId the registered Android device you want information about (See GCM documentation).  
**Sample output:** A payload response containing a "device" object with the device's information.   
```js
{
  "code": 200,
  "payload":
  {
    "device":
    {
      "regId": "APA91bH6kaJ-Dv6Iz4Rcj4otL-QVBOCQ01exO3uwJxGX_9GtMlkmArOq0SAPWDrghwpWLtoi1UVCraPe6Eg97hQmeVou4cfs1ac1BjKHotAoKWvXOqz1A6SgPAOgCerwqDwIrYPLnDZSaA9Wk6HVehrwXWR_ApX-lg",
      "owner": "4f6f512cf12293be37000001",
      "_id": "5133829692dae17970000001"
    }
  }
}
```
**Possible Error Codes:**  
...  

### Unregistering a device
**URI:** `/v2.1/devices/android/{regId}`  
**Method**: `DELETE`  
**Parameters:** {regId} being the regId the registered Android device you want to unregister(See GCM documentation).  
**Sample output:**  
```js
{
  "code": 200
}
```
**Possible Error Codes:**  
...  

## Server
This sections covers general queries regarding the server and its environment, not existing users, clipboards or items.

### Version
**URL:** `/v2.1/server/version`  
**Method**: `GET`  
**Parameters:** none  
**Sample output:**  
```js
{ 
  code: 200,
  payload: {
    code: 13090701,
    name: '0.4.0-master'
  }
}
```
**Possible Error Codes:**  
* Unexpected errors (Open Issue!)  

### Username availability
**URI:** `/v2.1/server/user/available`  
**Method**: `GET`    
**Parameters:** {username}, being the username to check for availability  
**Sample output:** Returns a payload response with the username and available true or false 
```js
{ 
  code: 200,
  payload: {
    username: "theusernameyouchecked",
    available: true
  }
}
```
**Possible Error Codes:**  
...