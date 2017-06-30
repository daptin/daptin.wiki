## Authorization

This part is concerned with whether the user/guest who did the request is allowed to do that request or not.

Consider the following scenarios

- Guest can create an object (say a comment on a post), **but cannot** see it immediately
- Guest can create an object (say a comment on a post), **and can** see it immediately
- Users can create object which only particular user groups can see, **and cannot** be edited by user
- Users can create object which only particular user groups can see, **and can** be edited by user
- Some entities are not at all visible to some user groups, or guests.

Every incoming request to Goms either has a user associated with it (if the auth token was present and valid) or is treated as a guest request. In both cases, the request handling is the same. 

Every request or action tries to read/modify/execute is checked for permissions. 

- For POST (creating a new object/relation) and PUT(Updating an object or relation) requests on items, the write permission is checked. 
- For Post on actions (executing an action), the execute permission is checked. The objects which this actions touched are also then checked
- For Get requests on items and actions, the read permission is checked.


The permission field is just like any other field of your entity and is added by goms itself. It follows the Unix file permission model, You can use [https://chmodcommand.com/](This nice website) if you are not comfortable with number permissoins.
