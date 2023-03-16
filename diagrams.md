## Project architecture diagram
![](https://cdn.discordapp.com/attachments/1072259094079090728/1083340451710517258/image.png)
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