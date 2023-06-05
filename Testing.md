# Overview of Tests

For our tests, we have only done integration tests as there is hardly anything that can be unit tested and we didn't have time to make e2e tests. For the testing framework, we used Rails built-in test helper and assertions.

## Unit tests: Review

N/A

## Integration tests: Review

### Methodology

The tests are organized as followed: endpoints for each http verb are grouped into one test, and there is firstly one or more test with valid parameters then a few tests with invalid parameters. What is tested: HTTP status code, return value format when applicable and record modification when applicable.
The choice for input value isn't very important as the behavior of the code doesn't change much depending on the value. The only differences are the results when inputting valid or invalid values. The behavior when the value is invalid does change depending on the endpoint however:  
* `GET`: only fails when the requested resource doesn't exist, in which case it will raise an `ActiveRecord::RecordNotFound` exception
* `POST`: failure depends on the endpoints, it can either be a 409 error code (if the resource created already exist), 401 code (bad password) or `ActiveRecord::RecordNotFound` exception
* `PUT`: `ActiveRecord::RecordNotFound` exception
* `DELETE`: `ActiveRecord::RecordNotFound` exception

### I/O Tables
In order to have correct data to work with, some dummy valid records are created for the tests, those will be referred to as:
* dummy_project
* dummy_user
* dummy_member
* dummy_token
* dummy_timeline  

#### User endpoints
[Code](https://github.com/mux99/TimeWeaver/blob/main/BACKEND/test/controllers/users_controller_test.rb)
|Route tested|Input Value(s)|Expected output(s)|Received Output OK?|
|---|---|---|---|
|GET /api/me | header containing dummy_token | 200 status and user's info | <- |
| | header containing an invalid token | 401 status | <- |
|GET /api/user_projects | header containing dummy_token | 200 status <br> list of a user's projects | <- |
| | header containing an invalid token | 401 status | <- |
|POST /api/users | an email that isn't in the DB, username and password| 201 status | <- |
| | dummy_user's email, username and password | 409 status | <- |
|POST /api/login| dummy_user's email and password | 200 status | <- |
| | an email that doesn't exist in the DB and password | 404 status | <- |
| | dummy_user's email and the wrong password | 401 status | <- |
|DELETE /api/login | header containing dummy_token | 204 status <br> no token linked to that user | <- |
| | header containing an invalid token | 401 status | <- |
|DELETE /api/me | header containing dummy_token | 204 status <br> user deleted | PG::ForeignKeyViolation |
| | header containing an invalid token | 401 status | <- |

#### Project endpoints
[Code](https://github.com/mux99/TimeWeaver/blob/main/BACKEND/test/controllers/projects_controller_test.rb)
|Route tested|Input Value(s)|Expected output(s)|Received Output OK?|
|---|---|---|---|
|GET /api/projects/:id | id of dummy_project | 200 status <br> project's info | <- |
| | invalid id | ActiveRecord::RecordNotFound exception | <- |
|GET /api/projects/:id/users | id of dummy_project | 200 status <br> list of the members of a project | <- |
|| invalid id | ActiveRecord::RecordNotFound exception | <- |
|GET /api/projects_dl/:id | id of dummy_project | 200 status <br> project's info | <- |
|| invalid id | ActiveRecord::RecordNotFound | <- |
|POST /api/projects | header containing dummy_token | 201 status <br> id of the new project | <- |
| | header containing an invalid token | 401 status | <- |
|PUT /api/projects/:id | id of dummy_project <br> n: "new_name" | 204 status <br> project.name == "new_name" | <- |
| | d: "wow a new description!" | 204 status <br>project.description == "wow a new description!" | <- |
| | v: false | 204 status <br>project.visibility == false | <- |
| | e: "stuff@stuff.com" | 204 status <br> user linked to "stuff@stuff.com" is a member of the project | <- |
|DELETE /api/projects/:id | id of dummy_project | 204 status <br> project no longer exists | <- |
| | invalid id | ActiveRecord::RecordNotFound | <- |
|DELETE /api/projects/:id/user | id of dummy_project and id of dummy_member | 204 <br> dummy_member is no longer a member of the project | <- |
| | dummy_project id and invalid user id | ActiveRecord::RecordNotFound | <- |
|| user id and invalid project id | ActiveRecord::RecordNotFound | <- |
|| dummy_project id and project owner's id | 403 status | <- |

#### Timeline tests
[Code](https://github.com/mux99/TimeWeaver/blob/main/BACKEND/test/controllers/timelines_controller_test.rb)
|Route tested|Input Value(s)|Expected output(s)|Received Output OK?|
|---|---|---|---|
|GET /api/projects/:id/timelines/:tid | id of dummy_project and dummy_timeline | 200 status <br> dummy_timeline's info | <- |
|| invalid project id | ActiveRecord::RecordNotFound | <- |
|| dummy_project id and invalid timeline id | ActiveRecord::RecordNotFound | <- |
|POST /api/projects/:id/timelines | id of dummy_project | 201 status <br> id of the newly created timeline | <- |
|| invalid id | ActiveRecord::RecordNotFound | <- |
|PUT /api/timelines/:id | n: "new name" | 204 status <br> timeline.name == "new name" | <- |
|| d: "new desc" | 204 status <br> timeline.description == "new desc" | <- |
|| s: "2005/02/03" e: "2009/01/02" | 204 status <br> timeline.start == "2005/02/03" <br> timeline.end == "2009/01/02" | <- |
|| invalid id | ActiveRecord::RecordNotFound | <- |
|DELETE /api/timelines/:id | id of dummy_timeline | 204 status <br> dummy_timeline doesn't exist <br> reference to dummy_timeline in ProjectsTimeline doesn't exist | <- |
|| invalid id | ActiveRecord::RecordNotFound | <- |



## End-to-end tests: Review

N/A