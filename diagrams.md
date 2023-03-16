## Project architecture diagram
![](https://cdn.discordapp.com/attachments/1072259094079090728/1083340451710517258/image.png)
The architecture has three main components, the frontend, the backend, and the database.
The frontend component consists of a web browser that communicates with the backend via HTTP requests. The backend is composed of an application server that receives the HTTP requests from the frontend and communicates with the database to retrieve and store data. The backend is responsible for processing the HTTP requests and generating HTTP responses that are sent back to the frontend.

The database stores all the data required for the project. It is accessed by the backend to store or retrieve data. The frontend does not communicate directly with the database but only sends requests to the backend to perform these operations.

Overall, this architecture ensures that the frontend, backend, and database are all decoupled from each other, which makes the project easier to develop and maintain.
## Database diagram
![](https://cdn.discordapp.com/attachments/1072259094079090728/1083332716038201344/image.png)
## ANGULAR structure
may change in the future*

in one module:
all pages are as components ending in "page"
they each have their own folder. inside of witch is located the components use by that page (each in their sub folder)
components used by multiple pages are stored outside of the pages folders (like useractions)

user actions is always present (sometimes hidden) it handles all query related to user account.

![image](https://cdn.discordapp.com/attachments/1081507557023170620/1085629659401703544/image.png)

style.scss contains all color variables of the website