# Web App Summary

Due to the complexity of our project, we were unable to implement all the desired features requested by our team and the client. Nevertheless, we successfully completed the different phases of the project.

From the beginning, we dedicated time to understand the client's needs and expectations. We conducted a detailed analysis and planning to ensure the success of each stage of the application development.

The final product reflects the vision we developed together, with an emphasis on stability and quality.

Unfortunately, due to technical constraints, tight deadlines, or other factors, certain specific features could not be integrated into the final application.

However, we are delighted to note that the client is satisfied with the application as a whole. The missing features have not compromised the overall usefulness of the application or its ability to meet your main requirements.

# Project Strengths

## Global 

## Dourov Maxime
Well, saying that my contribution to the paperwork of this project is small would be an understatement. However, I believe that I played a major role in the validation of the works of others and the interoperability of their respective contributions. I should also mention that I am at the origin of the convoluted system resulting in the page displaying timelines, as well as the data structures used for API-frontend communications. 

## Moers Simon
I have made significant contributions to the frontend of the application, both in terms of design and the overall vision, as well as in utilizing Angular effectively.
In addition to my contributions on the technical front, I believe I have played a role in helping the team organize and meet project deadlines.

## Cruquenaire Achille
Most of my contributions are related to the backend of the application, those include setting up the database and Rails project, as well as most of the API endpoints.
In addition, I helped the other team members with the backend by teaching them the basics of Ruby and Rails as well as giving them some good resources about those and helping them setting up the database and project as they encountered some issues with that in the beginning.

## Gendebien Jonas

# Collaboration Summary
The collaboration within our group has been excellent because each member had a defined role and responsibility within the project while also having a good understanding of all project facets.

By clearly defining and assigning tasks, we were able to ensure that everyone knew their specific areas of focus while still maintaining a holistic understanding of the project as a whole. This allowed for efficient coordination and effective collaboration among team members.

Regarding the tools we used, while they were generally beneficial, we found that Clockify and Trello ended up consuming a significant amount of time that we did not anticipate necessary considering the size of the project and the group. Although these tools were initially helpful for time tracking and task management, their usage became cumbersome and added unnecessary complexity to our workflow.

Similarly, the administrative nature of the GitHub wiki proved to be time-consuming for our team. While it does provide a useful platform for documentation, it required a considerable investment of time and effort to maintain and navigate through the administrative processes. This detracted from the time we could have spent on more productive tasks.

In hindsight, we could have explored alternative tools or adjusted our usage of these tools to better align with the project's scale and our team's needs.

## Group organization summary
The collaboration within our group has been excellent because each member had a defined role and responsibility within the project while also having a good understanding of all project facets.

Since we often see each other at school, we have been able to keep each other informed about the project's progress and what needed to be done.

## Review of using Git
Git has been very useful to us. In general, we work locally on the task or implementation that needs to be done and then push it to the corresponding branch.

## Task manager usage report
Trello was still useful, although we believe that for this project, using Discord or a dedicated channel for organization would have been sufficient.

# Time Spent on the Project

| Task Type | Dourov Maxime | Moers Simon | Cruquenaire Achille | Gendebien Jonas |
| --- | --- | --- | --- | --- |
| Learning | no idea, so much |    1-20h    |         ~10h          |        5h       |
| User Stories   | 5-7h |    10-15h   |         5h          |        5h       |
| implementation | 500+ who knows |    +-80h    |         ~100h          |        5h       |
| Wiki           | 5-8h |more than 15h|         ~10h          |        5h       |
| **Total**      |   **700+ lost count**    | **120h**    |      **130h**       |     **130h**    |
|                |               |             |                     |                 |
| Commits        | ![](https://cdn.discordapp.com/attachments/1081507557023170620/1114630802236506122/image.png) | ![image](https://github.com/mux99/TimeWeaver/assets/92318644/cb0f1689-6c83-493a-886b-923f584f4294)|         31          |                 |


# Overall Achievement Summary

## Feature History
the order of implementation was backwards for most of the project. the reason being, that we had to learn the inner workings of a new framework. It was then decided to implement things in the logical order a user might navigate the website. this enabled us the familiarize ourselves with Angular before attempting the most difficult pages (project or timeline).

here are the different additions in chronological order. since we had more focus on the long term goal, we will be separating them by week.  
*note: this list is based on the commits and might not reflect the time a feature was completely finished, the items will also be followed by snarky comments contextualizing the changes*

---
- mock-up of a landing page
- logo ideas + name
---
- mostly administrative decisions
---
- mock-up of timeline page *not at all working*
- added sign-in and sign-up pages
- enabled nav (via user icon)
---
- signing up now working
---
- mock-up of project page
- *here starts the branch merging chaos*
---
- navigation of timeline (scroll and zoom) now working *what a nightmare, glad it's over*
---
- A LOT of bug-fixing
- events now visible on the timeline *you can't create one tho -_-'*
---
- creation of the 'edit' button
- improvements on the timeline zoom performances
- visual revamp of the project page *it basically defined our vision of design going forward*
---
- projects can now be edited via the edit button
- added persistence of session via the session token *yes! finally the website was usable. being logged of each time you do anything is a pain*
---
- lots apparently *I can only blame myself for my crap naming of some commits*
- projects can now be exported to single json
- projects can now be deleted
- projects can now be set to public
- timelines are now displayed in the project page *I have no clue if we were able to add new timelines a this point*
---
- new and improved animations
- major rework of css strategy for basic ui elements *in short buttons and inputs were now styled at the app level and not the component, making it easy to add them anywhere*
- mock-up of profile page
---
- users can now select theme in their profile page
- projects can now be searched in the landing page
- more small fixes
---
- projects can now be imported from json
- quality of life updates
- event creation now possible *soon enough -_-*
- event edition *only seems logic*
- more nav options *to go from timeline to project etc*
- added unit test *apparently no clue if it worked*
- new popup to edit timeline option *finally a way to set the start and end date of the timeline. what, wait it doesn't work??
- perdiods are now displayed on the timeline, sort of *still cant add one tho. why do a have this deja-vu feeling*
---
- failed attempt at a nice system for API call parameters *always fun to revert 8h of work*
- quality of life *basically implementation of logical behavior of the UI*
---
- proper API handling of periods and events
- a lot of fixing and rework of previous features
---
- more fixes *they seem to never end*

 


## Design History
### Visuals
the UX/UI was well established from the start. Still we had a major refactor of the css enabling easier implementation of new UI elements, by standardizing their styles. UX wise, the changes were gradual and slow, they were made as we tested the app.

### Data Structures
regarding the database only minor changes were made, like the addition of tokens or the change of images to links. The more major changes appended in the various JSONs on the project. a first draft was made at the start but we weren't really sure it was right. they were changes multiple times to arrive a the version used today. 

## Residual bugs / technical debt
see bug tracker: [here](https://trello.com/b/1DLdRmif/us-client)