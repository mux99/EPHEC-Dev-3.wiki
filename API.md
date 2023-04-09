# Users endpoints

### `POST /api/login`
Authenticate a user, returns a JSON object with a property `check` that equals true and a session key if the authentication was successful, the property `check` with the value false if the authentication wasn't successful.  
Takes 2 parameters, both required:  
- e *string*: email address of the account
- p *string*: password  

Example response:
```
HTTP/1.0 200 OK
Content-Type: application/json
{
    "check": true,
    "username": "example",
    "tag": "0666",
    "token": "2f820645ceada44c4a34480dd2cacf97"
}
```

### `POST /api/user`
Creates a new user. Return a session key if the user was created successfully, an error message if not.  
Takes 3 parameters, all required:
- e *string*: email address
- n *string*: username
- p *string*: password  

Example response:
```
HTTP/1.0 200 OK
Content-Type: application/json
{
    "token": "0bec3834524450aff11002a1023b3f2c",
    "username": "example",
    "tag": "6969"
}
```

### `PUT /api/me`
Updates current user's name or password. Returns an error if the user does not exist.  
Takes 3 parameters, all optional:
- e *string*: email address
- n *string*: new username
- op *string*: old password, required if updating the password
- p *string*: new password

### `DELETE /api/me`
Deletes the current user.  
Takes one parameter:  
- e *string*: email address, required

### `GET /api/user_projects`
Get all the projects of a user  
Takes one parameter:
- e *string*: email address, required  

Example response:
```
HTTP/1.0 200 OK
Content-Type: application/json
{
    "projects": ["85d8316a-931d-48b4-8a93-fda8245c4009",
         ....     
    ]
}
```



# Projects endpoints
### `GET /api/projects`
Returns all the public projects, each key corresponds to the id of the project with some of its data as value.

Example response:
```
HTTP/1.0 200 OK
Content-Type: application/json
{
  "85d8316a-931d-48b4-8a93-fda8245c4009": {
      "name": "example",
      "description": "example project",
      "owner": "billy",
      "tag": "0000",
      "img": "https://mario.wiki.gallery/images/thumb/c/ca/Attacky_Sack.png/200px-Attacky_Sack.png"
   },
   ...
}
```

### `GET /api/projects/:id`
Returns a project from a given uuid. Id can be retrieved from the `/api/user_projects` endpoint.  

Example response:
```
HTTP/1.0 200 OK
Content-Type: application/json
{
    "name": "Morrowind",
    "description": "Timelines of Morrowind's main storyline",
    "text": "long text descibing project",
    "image": "url of image",
    "timelines: [{
        "title":,
        "desc":,
        "periods": [{
            "name":,
            "color":,
            "pos":
        },...]
    },...],
    "events": [{
        "title":,
        "description":,
        "image":
    },...]
}
```

### `POST /api/projects`
Creates a new project.  
Takes 4 parameters:
- o *string*: email address of the owner
- n *string*: project name
- d *string*: project description
- v *bool*: visibility of the project, optional, default: false (= private)

## `PUT /api/projects/:uuid`
Updates a project from a uuid.  
Takes 3 parameters, all optional:
- n *string*: name of the project
- d *string*: description of the project
- v *bool*: visibility of the project (false for private, true for public)

### `PUT /api/projects/:uuid/user`
Adds a user to a project.  
Takes one parameter:
- e *string*: email address of the user to add

### `DELETE /api/projects/:uuid/user`
Removes a user from a project.  
Takes one parameter:
- e *string*: email address of the user to remove

# Timelines endpoints
### `POST /api/timelines`
Creates a new timeline.  
Takes 5 parameters:
- p *uuid*: uuid of the project
- n *string*: name of the timeline
- d *string*: description of the timeline
- s *int*: starting year of the timeline
- e *int*: ending year of the timeline

### `PUT /api/timelines/:id`
Updates a timeline from a given uuid.  
Takes 5 parameters, all optional:
- n *string*: name of the timeline
- d *string*: description of the timeline
- s *int*: starting year of the timeline
- e *int*: ending year of the timeline
- j *JSON*: JSON containing all the data about the timeline

### `DELETE /api/timelines/:id`
Deletes a timeline from a given uuid.