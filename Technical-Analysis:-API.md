# API
## User specific endpoints
|Endpoint|Input|Output|Token?|Description|
| --- | --- | --- | --- | --- |
|`POST /api/users`|**e** *string*: email address <br>**n** *string*: username <br>**p** *string*: password| / | NO | Create a new user |
|`POST /api/login`|**e** *string*: email address <br>**p** *string*: password|**ckeck** *boolean*: login succes<br>**token** *string*: session token<br>**ttl** *number*: token ttl in days| NO | login an existing user |
|`DELETE /api/login`| **a** *boolean*: true to remove all active sessions | / | YES | Log out of current or all sessions |
|`GET /api/me`| / |**email** *string* <br>**name** *string* <br>**tag** *number* <br>**created** *string*| YES | Get a user's info |
|`PUT /api/me`|**e** *string*: email address <br>**n** *string*: new username <br>**op** *string*: old password, required if updating the password <br>**p** *string*: new password <br>**t** *json*: selected theme of user| / | YES | Edit a user's info |
|`DELETE /api/me`|**e** *string*: email address <br>**p** *string*: password| / | YES | Remove a user completely |
|`GET /api/user_projects`| / | **projects** *json*: [see below] | YES | Get a users personal projects |

## Project specific endpoints
|Endpoint|Input|Output|Token?|Description|
| --- | --- | --- | --- | --- |
|`GET /api/projects`| / | **projects** *json*: [see below] | NO | Get list of public projects |
|`POST /api/projects`| / | **id** *string*: the id of the project just created | YES | Create a new project |
|`GET /api/projects/:id`| / | **project** *json* [see below] | ~ | Get all info on a project|
|`DELETE /api/projects/:id`|**e** *string*: email address <br>**p** *string*: password| / | YES | Delete a project |
|`PUT /api/projects/:id`|**n** *string*: name of the project <br>**d** *string*: description of the project <br>**v** *boolean*: visibility of the project <br>**t** *string*: text of the project| / | YES | Update a project|
|`PUT /api/projects/:id/user`|**e** *string*: email address of the user to add| / | YES | Add contributor to project|
|`DELETE /api/projects/:id/user`|**e** *string*: email address of the user to remove| / | YES | Remove contributor form project|
|`GET /api/projects/:id/users`|**id** *uuid*: id of the project | **users** *json* | NO | Get a list of the members of a given project|
|`GET /api/projects_dl/:id`|**id** *uuid*: id of the project| **project** *json* | NO | Get the json of a project (download version)|

## Timeline specific endpoints
|Endpoint|Input|Output|Token?|Description|
| --- | --- | --- | --- | --- |
|`POST /api/projects/:id/timelines`| / | / | YES | Create a new timeline |
|`GET /api/projects/:id/timelines/:id`| / | **timeline** *json*: [see below] | YES | Get all info on a timeline |
|`PUT /api/timelines/:id`| **n** *string*: name of the timeline <br>**d** *string*: description of the timeline <br>**s** *date*: starting year of the timeline <br>**e** *date*: ending year of the timeline <br>**j** *json*: partial json of changes | / | YES | update a timeline |
|`DELETE /api/timelines/:id`|**e** *string*: email address <br>**p** *string*: password| / | YES | delete a timeline |

## Event specific endpoints
|Endpoint|Input|Output|Token?|Description|
| --- | --- | --- | --- | --- |
|`GET /api/projects/:pid/events/:eid`| **pid** *uuid*: id of the project <br>**eid** *uuid*: id of the event| **event** *json* | NO | Get all the info of an event |
|`POST /api/projects/:pid/timelines/:tid/events`| **pid** *uuid*: id of the project <br>**tid** *uuid*: id of the timeline | / | NO | Create a new event in a timeline |
|`PUT /api/projects/:pid/events/:eid` | **pid** *uuid*: id of the project <br> **eid** *uuid*: id of the event to modify <br> **title** *string*: title of the event (optional) <br> **description** *text*: description of the event (optional) <br> **date** *string*: date of the event (optional) | / | NO | Update an event |
|`DELETE /api/projects/:pid/events/:eid` | **pid** *uuid*: id of the project <br> **eid** *uuid*: id of the event| / | NO | Delete an event |

## Period specific endpoints
|Endpoint|Input|Output|Token?|Description|
| --- | --- | --- | --- | --- |
|`GET /api/timelines/:tid/periods/:id` | **tid** *uuid*: id of the timeline <br>**id** *uuid*: id of the period | **period** *json* | NO | Get all the info on a period |
|`POST /api/timelines/:tid/periods` | **tid** *uuid*: id of the timeline | / | NO | Create a new period in a timeline|
|`PUT /api/timelines/:tid/periods/:id` | **tid** *uuid*: id of the timeline <br>**id** *uuid*: id of the period <br>**n** *string*: title of the period (optional) <br>**d** *text*: description of the period (optional) <br> **s** *string*: start of the period (optional) <br>**e** *string*: end of the period (optional)<br> **c** *string*: color of the timeline in hex code| / | NO |Modify a period|
|`DELETE /api/timelines/:tid/periods/:id`| **tid** *uuid*: id of the timeline <br> **id** *uuid*: id of the period| / | NO | Delete a period|

### `GET /api/projects` & `GET /api/user_projects` json response
```
{
    "85d8316a-931d-48b4-8a93-fda8245c4009" : {
        "name" : "MLP",
        "description": "the fluffiest project",
        "owner": "flavershy",
        "tag": "1010",
        "img": "https://wallpaperset.com/w/full/3/0/7/531167.jpg"
    },
    ...
}
```
### `GET /api/projects/:id` json response
```
{
    "name": "Morrowind",
    "description": "The best region of tamriel",
    "owner": "flavershy",
    "tag": "1010",
    "visible": True,
    "image": "http://1.bp.blogspot.com/-I23YW0PXfks/TtRAsKkGMCI/AAAAAAAABGs/nazM_vAPbtA/s320/Morrowind2010-03-1820-18-53-87.jpg",
    "text": "this is an amazing and in depth text describing this project in detail",
    "events": [
        {
            "ID" : "85d8316a-931d-48b4-8a93-fda8245c4009",
            "timelines" : ["85d8316a-931d-48b4-8a93-fda8245c4009", ...],
            "title" : "some king's death",
            "description" : "yes he died on that day",
            "image" : "85d8316a-931d-48b4-8a93-fda8245c4009",
            "date": "1352/5/12"
        }, ...
    ],
    "timelines": ["85d8316a-931d-48b4-8a93-fda8245c4009", ...]
}
```
### `GET /api/timelines/:id` json response
```
{
    "name" : "Gumball",
    "description" : "because why not",
    "start" : "2011/5/3",
    "stop": "2019/2/31",
    "d_year": 265,
    "d_month: [31, 30, ...],
    "events" : [
        {
            "ID" : "85d8316a-931d-48b4-8a93-fda8245c4009",
            "title" : "penny's death",
            "description" : "she's not really dead anyway",
            "image" : "85d8316a-931d-48b4-8a93-fda8245c4009",
            "date": "2018/6/12"
        }
    ]
    "periods": [
        {
            "name": "random war",
            "color": "#353539",
            "offset": "10",
            "start": "2018/6/12",
            "end": "2018/6/12"
        },...
    ]
}
```