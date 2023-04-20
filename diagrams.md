## Project architecture diagram
![](https://cdn.discordapp.com/attachments/1072259094079090728/1083340451710517258/image.png)
the angular front end has three types of interactions with the rails backend:
- the page itself that is send to the user from the back end
- the API request to the user side of the database, for those authentication is required.
- the API request for the public infos (public projects and so on)
- the rails back end stores all infos in the DB (see diagram below)

a client action in going as follows:
-1. when some actions are performed on the front end ex: edit end save a project description
-2. the front end send a http querry of type POST, GET, PUT or DELETE to the back end
-3. the back end will querry the database depending on the request received
-4. the database is updated if needed.

some querry need some additional prossesing like joining multiple things in one json and inversely modifying the database from partial new information. 

## Database diagram
![](https://media.discordapp.net/attachments/1081507557023170620/1085874347547295895/image.png?width=1270&height=904)
- user:
   each user can have multiple projects (via user-project table). and is defined by: [a username, a unique tag, account creation date, password hash, password salt, email, and a boolean to know if the user is premium]
- project:
   a project can belong to multiple users and can have multiple timelines (via project-timeline- table) and images. it is defined by: [ a name, a description, a json (see json section), an owner]
- timeline:
   a timeline can only belong to one project and is defined by: [ a name, a description, a json (see json), a starting date and an end date (year)]
- images:
   images can only be accesed by the project owning it. it is defined by: [ the binary of the image, the project owning it, a boolean true if the image serve as cover for the project] one image per project can be set as cover. 


## ANGULAR structure
in one module:
all pages are as components ending in "page"
they each have their own folder. inside of witch is located the components use by that page (each in their sub folder)
components used by multiple pages are stored outside of the pages folders (like useractions)

user actions is always present (sometimes hidden) it handles all query related to user account.

![image](https://cdn.discordapp.com/attachments/1081507557023170620/1085880899779952711/image.png)

style.scss contains all colors and variables of the website. each **page** component has a script launch on load for removing other pages (it is the page loading system)

## RAILS structure
![image](https://user-images.githubusercontent.com/44191284/225600247-3c717ba9-2a4c-4c37-bf14-cb6aa0ae664b.png)  
we use the default structure of rails.
with the following gems:
- rack-cors: handles request from multiple origins
- bcrypt: handles the password encryption
- pg: handles the comunication with postgre