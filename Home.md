# Dev Web - Group [7] - TimeWeaver


## Group Members

|Name|Github Username|Personal US described|Personal US implemented|
|---|:---:|:---:|---|
|Moers Simon|thePFLy|[here](https://trello.com/c/RrSCqphm/31-search-for-global-projects)|[commit1](https://github.com/mux99/TimeWeaver/commit/4f8d91b95d92d39498830d0a43bd5daa47f29e8b)|[ commit2](https://github.com/mux99/TimeWeaver/commit/607f6f77b78876ef41d370236e0190404c8a9a2a)|
|Cruquenaire Achille|MIKObscura|[here](https://trello.com/c/dUBrtFpm/22-export-a-project-m)|[commit1](https://github.com/mux99/TimeWeaver/commit/c265fe5b94e1dbdda9e0ba2922d3bd2dd0d62761) [commit2](https://github.com/mux99/TimeWeaver/commit/e9289ff280404e5a313ae176ac92f2ff3c375ccb)|
|Gendebien Jonas|jgendebien|[here](https://trello.com/c/6i3wkjcG/21-save-project-timeline-to-pdf-xl)|--TBD--|
|Dourov Maxime|mux99|[here](https://trello.com/c/vwstuERu/7-customize-theme-m)|[commit1](https://github.com/mux99/TimeWeaver/commit/4ec79bc9b3e222e80aed0a831d71bdfd4bc773ff) [commit2](https://github.com/mux99/TimeWeaver/commit/987bc88d76a497f8b6e390ec2ed1f7c5ba9efbba)|

[Trello](https://trello.com/b/1DLdRmif/us-client)  
[Clockify](https://app.clockify.me/projects/63e0f196e057bd20326b5047/edit)

# Project Description
## Client
Our client is a hobbyist who does world-buiding and rôleplaying he recently finished his studies and want to spend more time on his writing projects and optimize his aproach. He currently use Word, Exel and plain old paper to compile infomation about his world. given the fact that it is not practical for events and dates, he wants an application that can help manage his events in timelines grouped by projects.

## Project
### What is the project
The client wants a tool to manage events timelines for creative works. The application cab create timelines, add events to them and define time periods. The timelines are fully customizable in term of appearance as well as the length of years, months and weeks. The timelines can be grouped in projects for organizational purpose. It is also possible to collaborate with other users on a same project.  

### target users
The target audience of our project is mainly people who do world-building and history teachers. The goal is to help them to manage timelines with a complete application and an ergonomic interface.

### competitors / alternatives
The client wants a replacement for other software like [Aeon Timelines](https://timeline.app/) which works well for making timelines but is very expensive (58€ for a year of updates then 22€ more for each update).

### Advantages compared to the competitor
First of all, TimeWeaver timelines are more customizable by example the number of days in a year.
Then, contrary to Aeon, TimeWeaver is free and you can subscribe to TimeWeaver in order to have more options. 
TimeWeaver is more user-friendly and ergonomics than alternatives.

# Chosen Technologies

### Technologies list
* Backend: `Ruby on Rails`
* Frontend: `Angular`
* Database: `PostgreSQL`

## Chosen Technologies justification
### Back-end
we chose ruby ​​on rails as a frameork for the backend because it seems the most optimized for rapid development and is an asset for building a scalable application. In addition, Rails has a large community of active developers which means that a lot of resources are available.
The last reason being that the other backend frameworks did not suit us.  
* Firstly, Django. Our backend is going to work like an API, which is a role Rails fulfills perfectly because of its built in multi-threading, caching, security, generators and plugins, unlike Django, which is not designed for that at all and hard to setup as such.
* Another framework we consider is ExpressJS which is more or less designed for APIs but its minimalist nature makes it very slow to set up, unlike Rails which has generators that speed up the development a lot. Rails also has built in security as well as other security related libraries like bcrypt, which makes it easier and faster to secure.  
* Flask was also an option but it's also very minimal like ExpressJS, so we discarded it for similar reasons.  
* The last main option we had was Spring Boot. It is much faster and scalable than Rails and also safer due to Java being a statically typed language. However, it has a lot more libraries included out of the box, making it a lot heavier than Rails. And also doesn't have tools for database migration or backwards compatibility with previous Spring versions, both of which are handled by Rails out of the box.

### Front-end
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

### Database
For the database, we chose PostgreSQL because it is free, open source and has a lot more features than other relational databases. Features like being able to store JSON and generating UUIDs are essential for us. On top of that it's very extensible which may be useful in the future if all the features PostgreSQL offers aren't enough.

# Application users
* `Visitor` : An average person browsing our site without being logged in.
* `Member`: A person who has already created an account and is logged in with it.
* `Project owner`: the person who created a project, differs only in limited ways
* `Premium user`: A user who has paid for the premium version of the application to have additional features.

# group organization
## group and client communication
Jonas is responsible for managing customer interactions through Discord discussions, and meetings are organized between the customer and the team. These meetings are scheduled after major developments in the application, as the client is not always available. Therefore, it's important to maximize the value of each interview.

## group tools for communication
Work sessions are not structured, the group is in almost constant communication to a discrod server wich allows all the members to stay informed of who is doing what and of the different elements that needs to be done. The discord server allows a fluid communication and an easy way to share files and resources. It also allows to organise semi-spontaneaous voice calls for matters that requires it. More formal meetings are oganised every thursdays between 8:30 am and 10:30 am. During those meetings the team reflects on the organisation of the group and the project as well as its progression. Notes of the meeting are kept in the discord server. The team holds a IRL group work session every thursday between 10:45 am and 12:45 am during those sessions the group starts putting in place the solution brought up during the weekly meeting.

## group attribution
The way we attribute the different tasks are quite fluid, we are a small team and this is mainly a didactic project so it's important that every member of the team is involved in most of the developpement steps. Nonetheless we still asigned some broad roles based on the skills and the personal preferences of the different members of the team. Maxim is the head of the project developepent team and also the head of the frontend developement. Achilles is the head of the backend developement. One of their roles is also to asign the tasks to Simon and Jonas. Simon is more focused on the frontend developement and Jonas ond the backend. But, once again, it's important for the team to involve as much member as possible on every step of the developement process to improve the learning opportunities.

## Dev tools
Regarding the tools used to develop the application, we use [Visual studio code ](https://code.visualstudio.com/). To manage the push/pull of the project some people in the group use Github desktop and others gitkraken.
As requested, to manage user stories, we use trello. And finally, different resource sites are employed by the members of the group.

## Git utilisation
Our group uses Git to manage the versions of our project. We use GitHub to host our repository and facilitate collaboration between team members. To ensure a consistent development process and avoid merge conflicts, we adopted the Git Flow workflow.

We have a small team, and the different functionalities of our application are not individualy significant enough to require their own brach. Therefore, we decided to structure our Git Workflow in four branches : `main`, `DEV`, `BACKEND` and `FRONTEND`

The FRONTEND branch, houses the latest version of the frontend work done on Angular. Meanwhile, the BACKEND branch contains the most recent version of the backend work carried out on Ruby on Rails, as its name implies.

The DEV branch serves as a merging ground for completed features, allowing developers to fix potential problems and to develop a stable version of the app before integreating it to the main branch.

In summary, our Git Flow workflow is minimal enough to allow us to work efficiently on our project without losing time merging together small functionalities. And it's still complete and precise enough to stay organise and ensuring the quality and stability of our code.

# Bibliography
* [Free collection of CSS3/HTML snippets](https://littlesnippets.net/)
* [SVG repo for icon's website](https://www.svgrepo.com/)
* [Init and help for Ruby on Rails](https://guides.rubyonrails.org/getting_started.html)
* [Angular wesbite](https://material.angular.io/)
* [Differents stackoverflow articles ](https://stackoverflow.com/)
* [Angular course ](https://www.udemy.com/course/angular-for-beginners-course/?ranMID=39197&ranEAID=JVFxdTr9V80&ranSiteID=JVFxdTr9V80-sO5qoz7.8XWsAPax_B93.w&LSNPUBID=JVFxdTr9V80&utm_source=aff-campaign&utm_medium=udemyads)