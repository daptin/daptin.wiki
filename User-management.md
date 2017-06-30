## User management in Goms

Goms maintains its list of registered users and a list of Usergroups created by users. Each user can be associated with any number of these Usergroups.

## User registration and user login

Goms handles authentication using the Standard Http Authorization Header using a JWT as Oauth2 token. The token is issued and signed by Goms itself. The client maintains this token and presents in every request.

```curl -H "Authorization: Bearer <token>"```

This header can be absent or have an empty or invalid token, in which case the request will be treated as a guest request, and "Others rights" will be checked for permissions.

Guests also have some permissions, like performing some actions (Eg. "Sign up" was an action on User entity). You can set permissions for guests at all Type and Instance level.


You can create a public site or a private site, or mixed. We were using [auth0.com](auth0) earlier but felt it as an extra step during setup, can get that implementation if required (raise the issue). 

Authentication/Authorization is a first class component in goms.
