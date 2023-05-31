# Frontend

## why angular
|Framework|advantages|disadvantages|
|---|---|---|
|Angular| scalability - detailed documentation - uses the MVVM pattern - often updated - Angular integrates seamlessly with other libraries|issues with migrations from older versions to newer ones - performance for big jobs|
|Vue.js|allows you to develop large works - speed and flexibility|smaller community than react and angular - lack of resources - may face unknown integration issues|
|ReactJs|flexible and very responsive - easier migration|react being a library involving a certain weight on the client side - long to master - lack of official documentation|



For our frontend, we chose to use Angular as our primary framework. There were two main reasons for this decision. Firstly, Angular is the most widely used frontend framework in the professional environment. This means that it has a large community of developers and provides us with reliable documentation and resources.

Although Vue.js was considered as an alternative, it has a smaller community than both React and Angular. This made Angular a more attractive option due to its larger support community and documentation.

Secondly, we needed to manage a significant amount of data on the client-side, and this required a framework that could handle scalability and performance. While React is a popular choice for building user interfaces, it involves a certain weight on the client-side, which can impact performance. As a result, we opted for Angular as it provides better performance for big jobs and can handle scalability effectively.

Additionally, Angular is often updated, which means that it is likely to have fewer bugs and security issues. However, we are aware that there can be issues with migrating from older versions of Angular to newer ones, which could cause problems for our project in the future. But we have considered this and believe that we can manage the migration process effectively, so this should not pose a problem for us.

In summary, we chose Angular as our frontend framework due to its reliability, documentation, large community of developers, and its ability to handle scalability and performance effectively. We are confident that we made the right decision for our project and look forward to seeing the results.

## ANGULAR structure
in one module:
all pages are as components ending in "page"
they each have their own folder. inside of witch is located the components use by that page (each in their sub folder)
components used by multiple pages are stored outside of the pages folders (like useractions)

user actions is always present (sometimes hidden) it handles all query related to user account.

![image](https://cdn.discordapp.com/attachments/1081507557023170620/1085880899779952711/image.png)

style.scss contains all colors and variables of the website. each **page** component has a script launch on load for removing other pages (it is the page loading system)

## Design update screenshots
![image](https://github.com/mux99/TimeWeaver/assets/92318644/366e8f7e-e1c9-4cba-aa57-098c7fbf75f0)
![image](https://github.com/mux99/TimeWeaver/assets/92318644/b5c6f4ff-0233-4db1-a736-4f65a213f466)
![image](https://github.com/mux99/TimeWeaver/assets/92318644/e65076e6-9abc-4b6a-a3fa-b1b76b17b9b7)
![image](https://github.com/mux99/TimeWeaver/assets/92318644/3d94e25b-8692-4467-83cc-64e4b1c8ce09)
![image](https://github.com/mux99/TimeWeaver/assets/92318644/f6125502-0a73-4a33-8d4e-2fcf29c7a129)
![image](https://github.com/mux99/TimeWeaver/assets/92318644/c2121c00-1426-477d-80a1-7e8a6081b64d)
![image](https://github.com/mux99/TimeWeaver/assets/92318644/8087840b-4072-4310-926d-845c62362bba)
