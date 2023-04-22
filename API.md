If an input is marked `/` it means nothing is needed. if an output is marked `/` it means you only get the response code
in the token column, `~` mean that the action can only be performed without token on public projects 

## User specific endpoints
|Endpoint|Input|Output|Token?|Description|
| --- | --- | --- | --- | --- |
|`POST /api/user`|**e** *string*: email address <br>**n** *string*: username <br>**p** *string*: password| / | NO | Create a new user |
|`POST /api/login`|**e** *string*: email address <br>**p** *string*: password|**ckeck** *boolean*: login succes<br>**token** *string*: session token<br>**ttl** *number*: token ttl in days| NO | login an existing user |
|`GET /api/me`| / |**email** *string* <br>**name** *string* <br>**tag** *number* <br>**created** *string*| YES | Get a user's info |
|`PUT /api/me`|**e** *string*: email address <br>**n** *string*: new username <br>**op** *string*: old password, required if updating the password <br>**p** *string*: new password | / | YES | Edit a user's info |
|`DELETE /api/me`|**e** *string*: email address <br>**p** *string*: password| / | YES | Remove a user completely |
|`GET /api/user_projects`| / | **projects** *json*: [see below] | YES | Get a users personal projects |

## Project specific endpoints
|Endpoint|Input|Output|Token?|Description|
| --- | --- | --- | --- | --- |
|`GET /api/projects`| / | **projects** *json*: [see below] | NO | Get list of public projects |
|`POST /api/projects`| / | / | YES | Create a new project |
|`GET /api/projects/:id`| / | **project** *json* [see below] | ~ | Get all info on a project|
|`DELETE /api/projects/:id`|**e** *string*: email address <br>**p** *string*: password| / | YES | Delete a project |
|`PUT /api/projects/:id`|**n** *string*: name of the project <br>**d** *string*: description of the project <br>**v** *boolean*: visibility of the project <br>**j** *json*: partial json of the changes| / | YES | Update a project|
|`PUT /api/projects/:id/user`|**e** *string*: email address of the user to add| / | YES | Add contributor to project|
|`DELETE /api/projects/:id/user`|**e** *string*: email address of the user to remove| / | YES | Remove contributor form project|

## Timeline specific endpoints
|Endpoint|Input|Output|Token?|Description|
| --- | --- | --- | --- | --- |
|`POST /api/timelines`| / | / | YES | Create a new timeline |
|`GET /api/timelines/:id`| / | **timeline** *json*: [see below] | YES | Get all info on a timeline |
|`PUT /api/timelines/:id`| **n** *string*: name of the timeline <br>**d** *string*: description of the timeline <br>**s** *date*: starting year of the timeline <br>**e** *date*: ending year of the timeline <br>**j** *json*: partial json of changes | / | YES | update a timeline |
|`DELETE /api/timelines/:id`|**e** *string*: email address <br>**p** *string*: password| / | YES | delete a timeline |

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
    "text": "",
    "image": "http://1.bp.blogspot.com/-I23YW0PXfks/TtRAsKkGMCI/AAAAAAAABGs/nazM_vAPbtA/s320/Morrowind2010-03-1820-18-53-87.jpg",
    "timelines: [
        {
            "title": "first era",
            "description": "the interesting part",
            "periods": [
                {
                    "name": "random war",
                    "color": "#353539",
                    "offset": "10",
                    "length": "34"
                },...
            ]
        },...
    ],
    "events": [
        {
            "ID" : "85d8316a-931d-48b4-8a93-fda8245c4009",
            "timelines" : ["85d8316a-931d-48b4-8a93-fda8245c4009", ...],
            "title" : "some king's death",
            "description" : "yes he died on that day",
            "image" : "85d8316a-931d-48b4-8a93-fda8245c4009",
            "date": "1352/5/12"
        }
    ]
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
            "length": "34"
        },...
    ]
}
```