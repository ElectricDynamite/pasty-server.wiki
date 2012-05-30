# REST API

The Pasty server offers a REST API that will be stable for each release. API changes will be implemented with a new URL-prefix. This means, that once an API version is marked stable, it won't change. However, the API version may be removed from production, when it is obsolete. There will always be enough time to migrate an app to newer API versions, before an old API version vanishes. 

## API Server

**Host:** api.pastyapp.org  
**SSL-Port:** 443  
**NON-SSL-Port:** 80  
*You are* **always** *encouraged to use SSL. However the certificate used is signed with an intermediate ca cert, that not all clients will accept.*  


***
## API Version 1
State: stable, current
API version 1. Current stable version, however, full of flaws and with a bad design. Version 2 will follow very quickly.

See [API Version 1 Documentation](API-Version-1)

## API Version 2
State: planning, next
API version 2. Currently only design ideas and possibilities. Do not Design your application based on this. This is not privded by pasty-server.


See [API Version 2 Documentation](API-Version-2)