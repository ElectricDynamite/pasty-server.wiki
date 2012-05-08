# REST API Version 2
State: **planning, next**  
API version 2. Currently only design ideas and possibilities. Do **not** Design your application based on this. This is not privded by pasty-server

## General
Besides a call to create a user, which is protected by an API key, all calls must be authenticated. This can happen in one of two ways:

1.) HTTP Digest Auth Headers

2.) Calling /v1/user/token with HTTP Digest Auth Headers set. This will return a token that can be used instead of the credentials. You will then need to set `X-Pasty-Token` as HTTP header instead of HTTP Digest Auth.

### General Response Format
The API server will generally reply a JSON object with the following fields:  

**Field-Key:** status  
**Optional:** No  
**Content:** HTTP Status Code, 200 indicating that everything went as expected.  
**Content-Type:** Integer  
**Description:** This field will be in every normal response from Pasty server, indicating the general state of your request. Usually 200 if everything went as expected. Everything else indicates usually an error. For example 401 would indicate that authentication was not successful, 500 would indicate a problem on the server, 400 a problem in your request (like wrong parameters)

**Field-Key:** error  
**Optional:** Yes  
**Content:** A JSON object containing information about the error that occured.  
**Content-Type:** Object  
**Description:** If an error occurs, the Pasty server will add an Object called "error" to the response. This Object will contain informations regardings the error that occured. For details see the "Error Response" section.

**Field-Key:** payload  
**Optional:** Yes  
**Content:** A JSON object containing the actual payload, if you requested data from the server.  
**Content-Type:** Object  
**Description:** Any response can containt a payload object, that will contain the actual data you requested from the server. See "Payload Response" for details.


