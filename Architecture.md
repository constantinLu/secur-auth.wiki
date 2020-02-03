Architecture of the microservices

# secur-auth

### Auth endpoints

This sevice will expose the following endpoints:
* POST: http://secur-auth/login
* GET: http://secur-auth/logout
* GET: http://secur-auth/management/users

### Json Web Token
The token will contain the following:

* username
* issued at
* expiry date
* authorities
* roles

# secur-profile

# secur-skills-data
