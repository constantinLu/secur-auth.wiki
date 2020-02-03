Architecture of the microservices

Link for architectural diagrams: https://drive.google.com/drive/folders/1nW68Qp9Z3f8zf2HA7keP1Kz5MFiKn652

# Secur Authorization

### Auth endpoints

This sevice will expose the following endpoints:
* POST: http://secur-auth/api/v1/login
* GET: http://secur-auth/api/v1/logout
* GET: http://secur-auth/api/v1/users
* POST: http://secur-auth/api/v1/users
* GET: http://secur-auth/api/v1/users/{userId}

### Json Web Token
The token will contain the following:

* username
* issued at
* expiry date
* authorities
* roles

# Secur Profile

# Secur Skills Data
