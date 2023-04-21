|Endpoint|Input|Output|Token?|Description|
| --- | --- | --- | --- | --- |
|`POST /api/user`|e *string*: email address <br>n *string*: username <br>p *string*: password| / | NO | Create a new user |
|`POST /api/login`|e *string*: email address <br>p *string*: password|ckeck *boolean*: login succes<br>token *string*: session token<br>ttl *number*: token ttl in days| NO | login an existing user |
|`GET /api/me`| / |email *string* <br>name *string* <br> tag *
| YES | Get a user's infos |
|`PUT /api/me`||| YES ||
|`GET /api/user_projects`|||||
||||||
||||||
||||||
||||||
||||||
||||||