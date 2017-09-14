## Authorization

Users and User groups can be given specific permission that determine what they can or cannot do. This includes:

- Reading/Creating/Updating data
- Performing actions on entities

This part is concerned with whether the user/guest who did the request is allowed to do that request or not.

Consider the following scenarios

- Guest can create an object (say a comment on a post), **but cannot** see it immediately
- Guest can create an object (say a comment on a post), **and can** see it immediately
- Users can create object which only particular user groups can see, **and cannot** be edited by user
- Users can create object which only particular user groups can see, **and can** be edited by user
- Some entities are not at all visible to some user groups, or guests.

Every incoming request to Goms either has a user associated with it (if the auth token was present and valid) or is treated as a guest request. In both cases, permission checks are applied. 

Every request or action tries to read/modify/execute is checked for permissions. 

- For POST (creating a new object/relation) and PUT(Updating an object or relation) requests on items, the write permission is checked. 
- For Post on actions (executing an action), the execute permission is checked. The objects which this actions touched are also then checked
- For Get requests on items and actions, the read permission is checked.


The permission field is just like any other field in your entity and is added by goms. It typically contains a number like 644/755/000/222. 

- First digit for owners of the object
- Second digit for users in the groups which that object belongs to (multiple groups)
- Third digit for everyone else

```
1 = Execute Only
2 = Write Only
3 = Write + Execute
4 = Read Only
5 = Read + Execute
6 = Read + Write
7 = Read + Write + Execute
```
