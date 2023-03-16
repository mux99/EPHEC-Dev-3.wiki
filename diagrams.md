## Project architecture diagram
![](https://cdn.discordapp.com/attachments/1072259094079090728/1083340451710517258/image.png)
Based on the architecture diagram, the text explains how client requests are processed, from the user's action to the effect of that action on the web page, passing through the different elements of the backend.

When a user performs an action on the web page, such as clicking on a button or submitting a form, the frontend sends an API request to the backend. The backend, built using the Ruby on Rails framework, processes the request and communicates with the database to retrieve or store data as needed. Once the data is processed, the backend sends the requested data back to the frontend in JSON format, which the Angular framework uses to update the web page with the new information.

By separating the frontend, backend, and database, this architecture allows for efficient and independent development and maintenance of each component. This allows for better scalability and easier updates and modifications to the project as needed.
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