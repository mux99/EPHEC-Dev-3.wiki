# Architecture
## Project architecture diagram
![](https://cdn.discordapp.com/attachments/1072259094079090728/1083340451710517258/image.png)
the angular front end has three types of interactions with the rails backend:
- the page itself that is send to the user from the back end
- the API request to the user side of the database, for those authentication is required.
- the API request for the public infos (public projects and so on)
- the rails back end stores all infos in the DB (see diagram below)

a client action in going as follows:
1. when some actions are performed on the front end ex: edit end save a project description
2. the front end send a http querry of type POST, GET, PUT or DELETE to the back end
3. the back end will querry the database depending on the request received
4. the database is updated if needed.

some querry need some additional prossesing like joining multiple things in one json and inversely modifying the database from partial new information. 

# Backend
`Ruby on Rails`

we chose ruby ​​on rails as a frameork for the backend because it seems the most optimized for rapid development and is an asset for building a scalable application. In addition, Rails has a large community of active developers which means that a lot of resources are available.
The last reason being that the other backend frameworks did not suit us.  
* Firstly, Django. Our backend is going to work like an API, which is a role Rails fulfills perfectly because of its built in multi-threading, caching, security, generators and plugins, unlike Django, which is not designed for that at all and hard to setup as such.
* Another framework we consider is ExpressJS which is more or less designed for APIs but its minimalist nature makes it very slow to set up, unlike Rails which has generators that speed up the development a lot. Rails also has built in security as well as other security related libraries like bcrypt, which makes it easier and faster to secure.  
* Flask was also an option but it's also very minimal like ExpressJS, so we discarded it for similar reasons.  
* The last main option we had was Spring Boot. It is much faster and scalable than Rails and also safer due to Java being a statically typed language. However, it has a lot more libraries included out of the box, making it a lot heavier than Rails. And also doesn't have tools for database migration or backwards compatibility with previous Spring versions, both of which are handled by Rails out of the box.

## RAILS structure
![image](https://user-images.githubusercontent.com/44191284/225600247-3c717ba9-2a4c-4c37-bf14-cb6aa0ae664b.png)  
we use the default structure of rails.
with the following gems:
- rack-cors: handles request from multiple origins
- bcrypt: handles the password encryption
- pg: handles the comunication with postgre

# Database
`PostgreSQL`
For the database, we chose PostgreSQL because it is free, open source and has a lot more features than other relational databases. Features like being able to store JSON and generating UUIDs are essential for us. On top of that it's very extensible which may be useful in the future if all the features PostgreSQL offers aren't enough.

![](https://media.discordapp.net/attachments/1081507557023170620/1085874347547295895/image.png?width=1270&height=904)
- user:
   each user can have multiple projects (via user-project table). and is defined by: [a username, a unique tag, account creation date, password hash, password salt, email, and a boolean to know if the user is premium]
- project:
   a project can belong to multiple users and can have multiple timelines (via project-timeline- table) and images. it is defined by: [ a name, a description, a json (see json section), an owner]
- timeline:
   a timeline can only belong to one project and is defined by: [ a name, a description, a json (see json), a starting date and an end date (year)]
- images:
   images can only be accesed by the project owning it. it is defined by: [ the binary of the image, the project owning it, a boolean true if the image serve as cover for the project] one image per project can be set as cover. 