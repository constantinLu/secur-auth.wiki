Architecture of the microservices

# secur-auth

Link for architectural diagrams: https://drive.google.com/drive/folders/1nW68Qp9Z3f8zf2HA7keP1Kz5MFiKn652

### Auth endpoints

This sevice will expose the following endpoints:
* POST: http://secur-auth/login
* GET: http://secur-auth/logout
* GET: http://secur-auth/management/users
* POST: http://secur-auth/management/register-user
* GET: http://secur-auth/users/{userId}

### Json Web Token
The token will contain the following:

* username
* issued at
* expiry date
* authorities
* roles

# secur-profile

# secur-skills-data
