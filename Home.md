# Dev Web - Groupe [7] - TimeWeaver


## Group Members

|Name|Github Username|Personal US described|Personal US implemented|
|---|:---:|:---:|---|
|Moers Simon|thePFLy|[here](https://github.com/mux99/TimeWeaver/wiki/Demands-analysis#moers-simon)|--TBD--|
|Cruquenaire Achille|MIKObscura|[here](https://github.com/mux99/TimeWeaver/wiki/Demands-analysis#cruquenaire-achille)|--TBD--|
|Gendebien Jonas|jgendebien|[here](https://github.com/mux99/TimeWeaver/wiki/Demands-analysis#gendebien-jonas)|--TBD--|
|Dourov Maxime|mux99|[here](https://github.com/mux99/TimeWeaver/wiki/Demands-analysis#gendebien-jonas)|--TBD--|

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
* Backend: Ruby on Rails
* Frontend: Angular
* Database: PostgreSQL

### Chosen Technologies justification
we chose ruby ​​on rails as a frameork for the backend because it seems the most optimized for rapid development and is an asset for building a scalable application. In addition, Rails has a large community of active developers which means that a lot of resources are available.
The last reason being that the other backend frameworks did not suit us. Node js was a possibility but it is based on Javascript witch is not designed for back-end work. It is also single-threaded, which can lead to performance issues under heavy load. Python suffers form the same issues despite being way more suited for the task.  
Moreover, our backend is going to work like an API, which is a role Rails fulfills perfectly because of its built in multi-threading, caching, security, generators and plugins, unlike Django for example, which is not designed for that at all.

For the frontend, angular was our choice for two reasons.
Firstly is that it is the most used in the professional environment and provides us with reliability and documentation.
Vue js was a possibility but has a smaller community than react and angular.
Secondly, react being a library involving a certain weight on the client side. This would be an issue since we need to manage a lot of data on the client side. It's why Angular was the best choice for us.

For the database, we chose PostgreSQL because it is free, open source and has a lot more features than other relational databases. Features like being able to store JSON and generating UUIDs are essential for us. On top of that it's very extensible which may be useful in the future if all the features PostgreSQL offers aren't enough.


# Project Websites

* [project website](https://url_to_fill)
* [Video presentation](https://url_to_fill)

# Tools links


* [Task manager](https://trello.com/w/espacedetravailuser36449186/home)
* [Time Manager](https://app.clockify.me/projects/63e0f196e057bd20326b5047/edit)
* [Trace file](https://url_to_fill)
* [API documentation](https://url_to_fill)