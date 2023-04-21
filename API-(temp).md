If an input is marked `/` it means nothing is needed. if an output is marked `/` it means you only get the response code

|Endpoint|Input|Output|Token?|Description|
| --- | --- | --- | --- | --- |
|`POST /api/user`|e *string*: email address <br>n *string*: username <br>p *string*: password| / | NO | Create a new user |
|`POST /api/login`|e *string*: email address <br>p *string*: password|ckeck *boolean*: login succes<br>token *string*: session token<br>ttl *number*: token ttl in days| NO | login an existing user |
|`GET /api/me`| / |email *string* <br>name *string* <br> tag *number* <br> created *string*| YES | Get a user's info |
|`PUT /api/me`|e string: email address <br>n string: new username <br>op string: old password, required if updating the password <br>p string: new password
| / | YES | Edit a user's info |
|`GET /api/user_projects`|||||
||||||
||||||
||||||
||||||
||||||
||||||