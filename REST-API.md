# REST API

The Pasty server offers a REST API that will be stable for each release. API changes will be implemented with a new URL-prefix. This means, that once an API version is marked stable, it won't change. However, the API version may be removed from production, when it is obsolete. There will always be enough time to migrate an app to newer API versions, before an old API version vanishes. 

## API Server

**Host:** api.pastyapp.org  
**HTTPS-Port:** 443  
**HTTP-Port:** 80  
*You are* **always** *encouraged to use SSL. However the certificate used is signed with an intermediate ca cert, that not all clients will accept.*  

## API Version 2.1
State: experimental, internal
API version 2.1. Adds enhanced functionality to API version 2. Since it breaks with the rules of v2 it is internal use only. However these changes will most likely result in v3.

## API Version 2
State: stable, current
API version 2. The current API version that you should use.


See [API Version 2 Documentation](API-Version-2)

***
## API Version 1
State: stable, obsolete
API version 1. Initial version, however, full of flaws and with a bad design. Most likely to vanish from production in time.

See [API Version 1 Documentation](API-Version-1)

